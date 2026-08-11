## 1. Interceptor란?
서버와 클라이언트 사이의 네트워크 통신 중간에 무언가를 처리하는 작업을 말한다.

예를 들면 로그인 이후 인증을 위해 헤더에 AccessToken을 넣어 보낼 때 Interceptor를 이용하면 매번 수동으로 넣어주지 않아도 된다.

## 2. 서버 토큰 인증
헤더에 AccessToken을 넣어 전송했을 때 해당 AccessToken이 만료되었거나 잘못된 경우 다음과 같이 응답이 온다.
```
401 | UNAUTHORIZED | 토큰 없음.만료
```
이 경우 RefreshToken을 통해 AccessToken을 다시 재발급하여 해당 AccessToken을 다시 헤더에 넣어 전송하여 데이터를 받아와야 한다.

이러한 작업을 Interceptor를 사용하면 401 에러가 넘어오면 자동으로 RefreshToken을 사용해 재발급 받고 새로운 AccessToken으로 다시 서버 요청할 수 있게 된다.

## 3. 자동 로그인 설정

### AccessToken 헤더 설정
우선 자동 로그인 설정 이전에 AccessToken을 헤더에 넣는 작업부터 해야했다.
``` dart
class AuthInterceptor extends Interceptor
```
위와 같은 Class를 생성한 뒤 onRequest를 override하여 이곳에 토큰을 넣어주었다.

``` dart
/// 인증 API(`/api/auth/*`: 로그인·회원가입·refresh·소셜 로그인) 판별.
bool _isAuthPath(String path) => path.contains('/api/auth/');

@override
void onRequest(
  RequestOptions options,
  RequestInterceptorHandler handler,
) async {
  if (!_isAuthPath(options.path)) {
    final token = await _storage.read(key: StorageKey.accessToken);
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
  }
  handler.next(options);
}
```

### 401 Error
헤더에 토큰을 넣고 서버에 전송 했을 때, 만료 된 토큰인 경우 401 에러 코드가 넘어오기 때문에 onError 내에서 자동 로그인 처리 로직을 추가

#### 1. 401 에러가 아닌 경우, 이미 재시도 이력이 있는 경우, auth 관련 통신인 경우에는 예외를 그대로 전파
``` dart
@override
void onError(DioException err, ErrorInterceptorHandler handler) async {
  final isUnauthorized = err.response?.statusCode == 401;
  final alreadyRetried = err.requestOptions.extra[_retriedKey] == true;
  final isAuthPath = _isAuthPath(err.requestOptions.path);

  // 401 이 아니거나, 이미 재시도했거나, 인증 API(재귀 방지)면 그대로 전파.
  if (!isUnauthorized || alreadyRetried || isAuthPath) {
    handler.next(err);
    return;
  }
  ...
```

#### 2. 이외는 모두 401 예외로 복구 작업에 돌입한다.
``` dart
  try {
    final newToken = await _recoverSession();
    if (newToken == null) {
      await _onSessionExpired();
      handler.next(err);
      return;
    }

    final options = err.requestOptions;
    options.headers['Authorization'] = 'Bearer $newToken';
    options.extra[_retriedKey] = true;

    final response = await _retryDio.fetch<dynamic>(options);
    handler.resolve(response);
  } on DioException catch (e) {
    // 재시도가 다시 실패 → 그 에러를 전파.
    handler.next(e);
  } catch (_) {
    // 복구 중 일시 오류(네트워크 등) → 강제 로그아웃 없이 원래 에러 전파.
    handler.next(err);
  }
}
```

위의 복구 작업은 총 2단계를 거친다.
1. RefreshToken 으로 재발급
``` dart
try {
  final response = await _authRemoteDataSource.refreshAccessToken(
    refreshToken,
  );
  await _authRemoteDataSource.saveAccessToken(response.accessToken);
  return response.accessToken;
} on DioException catch (e) {
  if (e.response?.statusCode == 401) return null;
  rethrow;
}
```
갖고 있는 refreshToken으로 새로운 accessToken을 발급 받는다.

2. RefreshToken 이 만료되었을 때
RefreshToken이 만료되었을 경우에는 소셜 SDK를 통해 다시 로그인하거나, 로그인 되어있다면 토큰을 다시 받아 이를 서버에 넘겨 AccessToken과 RefreshToken을 다시 발급 받을 수 있다.

RefreshToken이 만료될 때마다 다시 로그인한다면 자동 로그인과는 거리가 멀기 때문에 우선 소셜 SDK에서 로그인 여부를 확인한 뒤, 로그인 되어 있다면 토큰을 가져와 서버에 넘기는 작업을 수행하고, 로그인 되어 있지 않다면 로그인 페이지로 이동해 사용자가 다시 로그인 할 수 있게 처리하였다.

``` dart
Future<String?> _runRecover() async {
  // 1. RefreshToken 으로 재발급.
  final reissued = await _reissueAccessToken();
  if (reissued != null) return reissued;

  // 2. 소셜 무중단 재인증. (마지막 로그인 소셜 정보가 있어야 분기 가능)
  final social = await _authRemoteDataSource.getSocialLoginType();
  if (social == null) return null;

  final socialToken = await _silentSocialToken(social);
  if (socialToken == null) return null;

  try {
    final login = await this.login(socialToken, social);
    // 정상 세션이 아니면(신규가입 필요/토큰 없음) 복구 실패로 처리.
    if (login.isNewUser || login.accessToken == null || login.refreshToken == null) {
      return null;
    }

    await _authRemoteDataSource.saveAccessToken(login.accessToken);
    await _authRemoteDataSource.saveRefreshToken(login.refreshToken);
    await _authRemoteDataSource.saveSocialLoginType(social);
    return login.accessToken;
  } on UnauthorizedException {
    // 소셜 토큰도 서버에서 거부 → 재로그인 필요.
    return null;
  }
  // NetworkException 등 일시 오류는 전파(강제 로그아웃하지 않음).
}
```

## 4. Race Condition
네트워크 호출에 따른 Interceptor 작업이기 때문에 동시에 여러 네트워크가 호출 되는 경우 동시에 여러 작업이 수행되면서 상태 값이 이상하게 바뀔 수 있다.

### 401 Error가 동시에 도착하는 경우
``` dart
/// 동시에 여러 곳에서 복구를 요청해도 한 번만 수행하기 위한 단일 비행 잠금.
Completer<String?>? _recovering;

@override
Future<String?> recoverSession() {
  final recovering = _recovering;
  if (recovering != null) return recovering.future;

  final completer = Completer<String?>();
  _recovering = completer;

  _runRecover()
      .then(completer.complete)
      .catchError(completer.completeError)
      .whenComplete(() => _recovering = null);

  return completer.future;
}
```
진행 중인 복구가 있으면 같은 Future 를 그대로 돌려준다. 그래서 복구는 한 번만 실행되고, 대기하던 요청들은 동일한 결과(새 토큰 / null / 예외)를 함께 받아 각자 재시도한다.
| 반환 | 의미 | 호출부 동작 |
| --- | --- | --- |
| `String` (새 AccessToken) | 복구 성공 | 원요청 재시도 / 로그인 상태 유지 |
| `null` | **복구 불가 확정** (만료) | 강제 로그아웃 → 로그인 화면 |
| 예외 throw | 일시 오류 (네트워크·5xx) | 아무것도 안 함, 로그인 상태 유지 |

### 강제 로그아웃
만약 RefreshToken과 소셜 토큰으로도 복구가 안된 경우 로그인 페이지로 이동해야 한다. 이때, 동시에 여러 강제 로그아웃이 발생하는 경우 로그인 페이지로의 이동이 수차례 이루어질 수 있다.

``` dart
Future<void> handleSessionExpired({
  required FlutterSecureStorage storage,
  required void Function() markLoggedOut,
  required void Function() goToLogin,
}) async {
  final hasToken = await storage.read(key: StorageKey.accessToken) != null;
  if (!hasToken) return;

  await storage.delete(key: StorageKey.accessToken);
  await storage.delete(key: StorageKey.refreshToken);
  await storage.delete(key: StorageKey.socialLoginType);

  markLoggedOut();
  goToLogin();
}
```
토큰이 이미 비어 있으면 즉시 반환하여 동시 401 이 각각 로그아웃을 호출해도 화면 이동은 한 번만 일어나게 한다.
