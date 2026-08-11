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
<img width="80%" alt="pkce_diagram" src="https://github.com/user-attachments/assets/52a4a52a-1d0d-465c-86d1-9cafe0458125" />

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

## 소셜 로그인의 SDK에서는 어떻게 PKCE를 처리할까?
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




