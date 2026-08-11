## 1. OAuth2.0 이란?   
웹 또는 앱을 사용하다보면 소셜 로그인으로 대체하여 서비스에 가입하는 경우를 많이 보았다.   
이처럼 내가 사용하는 소셜 계정을 통해 간편하게 타서비스에 가입 및 로그인하여 서비스를 이용하게 해주는 것이 OAuth2.0 프로토콜이다.

## 2. PKCE(Proof Key for Code Exchange, RFC 7636)
PKCE는 client secret 을 가질 수 없는 네이티브 앱이 Authorization Code Grant 를 안전하게 쓰기 위한 확장이다.

### 무엇의 위협으로부터 안전하게 사용하는 걸까?
인가 서버는 인가 코드를 리다이렉트 URI 로 돌려주고, 보통 네이티브 앱의 리다이렉트 URI 는 보통 커스텀 스킴이다. 
```
kakao{NATIVE_APP_KEY}://oauth?code=…
```
문제는 OS가 커스텀 스킴의 소유권을 검증하지 않는다는 것

즉, 해당 스킴을 악성 앱이 가로채면 가로 챈 스킴 내의 인가 코드를 통해 토큰을 발급 받을 수 있다.

이러한 위험을 방지하기 위해 나온 것이 PKCE이다.

### 방법
<img width="100%" alt="pkce_diagram" src="https://github.com/user-attachments/assets/52a4a52a-1d0d-465c-86d1-9cafe0458125" />

```
1) 인가 요청 직전
   code_verifier  = 43~128자 난수 (요청마다 새로 생성)
   code_challenge = BASE64URL( SHA-256( code_verifier ) )

2) 인가 요청  →  ?code_challenge=<해시>&code_challenge_method=S256
                 (해시만 나가므로 가로채도 원본을 역산할 수 없다)

3) 콜백 수신  ←  ?code=<인가 코드>          ← 여기가 가로채기 지점

4) 토큰 교환  →  { code: <인가 코드>, code_verifier: <원본> }

5) 인가 서버가 원본을 다시 해시해 1)의 challenge 와 대조
   불일치 → 교환 거부
```
악성 앱에서 가로챈 스킴에선 인가 코드는 얻을 수 있지만 code_verifier를 모르기 때문에 해당 인가 코드로 토큰을 획득할 수 없게 된다.

## 3. 소셜 로그인의 SDK에서는 어떻게 PKCE를 처리할까?   

### Kakao
``` dart
Future<OAuthToken> loginWithKakaoTalk({
    List<String>? channelPublicIds,
    List<String>? serviceTerms,
    String? nonce,
  }) async {
    var codeVerifier = AuthCodeClient.codeVerifier();

    String? stateToken;
    String? redirectUrl;
    if (kIsWeb) {
      stateToken = generateRandomString(20);
      redirectUrl = await AuthCodeClient.instance.platformRedirectUri();
    }

    final authCode = await AuthCodeClient.instance.authorizeWithTalk(
      redirectUri: redirectUrl ?? KakaoSdk.redirectUri,
      channelPublicId: channelPublicIds,
      serviceTerms: serviceTerms,
      codeVerifier: codeVerifier,
      nonce: nonce,
      stateToken: stateToken,
      webPopupLogin: true,
    );

    final token = await AuthApi.instance.issueAccessToken(
        redirectUri: redirectUrl,
        authCode: authCode,
        codeVerifier: codeVerifier);
    await TokenManagerProvider.instance.manager.setToken(token);
    return token;
  }
```
카카오의 경우 내부 SDK의 위와 같은 함수에서 PKCE를 적용하여 authCode와 토큰을 받아오는 것을 볼 수 있다.

## Apple
Apple 로그인의 경우 리다이렉트 URL을 사용하지 않기 때문에 PKCE가 필요가 없다.
대신 리플레이 방지용 nonce를 사용한다.

### 리플레이
과거에 발급 받은 데이터를 재사용하는 것. 
애플이 발급하는 id_token은 애플의 개인키로 서명된 JWT라서 내용을 바꾸면 서명이 깨지기 때문에 한 글자도 바꾸지 못한다. 

공격자는 다음과 같은 방법으로 탈취
- 어떤 경로로든(로그, 크래시 리포트, 중간자 공격, 악성 SDK, 유출된 DB 등) 진짜 사용자의 유효한 id_token을 입수
- 그 토큰을 자기 기기에서 로그인 요청에 실어 그대로 재제출
- 검증하는 쪽(도윤님 앱 구조에서는 Firebase)이 보기에 서명 유효 ✓, 발급자 애플 ✓, 만료 전 ✓ — 전부 통과


### nonce로 어떻게 문제를 방지하는가?
1. 앱이 로그인 시작 직전 1회용 난수 nonce를 생성한다
2. 애플에는 nonce의 SHA-256 해시를 보내고, 애플은 그 해시를 id_token 안에 서명된 채로 넣어 돌려준다
3. 앱은 Firebase에 id_token과 함께 원본 nonce를 넘기고, Firebase가 원본을 해시해 토큰 속 값과 대조한다

공격자가 이전의 id_token을 탈취해도 원본 nonce를 모르기 때문에 대조에 실패하고 거부된다.

