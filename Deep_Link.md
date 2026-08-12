## Deep Link
딥링크는 사용자를 특정 앱으로 이동시켜 원하는 화면을 보여주거나, 사용자 액션을 유도하는 기능이다.

예를 들어, 카카오톡 메시지 알림을 클릭하면 채팅방으로 이동하는 것도 넓은 의미의 딥링크에 속하고, 

외부에서 광고를 클릭하면 해당 페이지 또는 앱의 특정 화면으로 이동하는 것을 딥링크라고 한다.

## Deep Link 유형
딥링크는 어떻게 구성되어있고, 어떻게 특정 화면까지 이동할 수 있을까?

### 1. 커스텀 스킴
```
{SCHEME}://{HOST}/{PATH1}/{PATH2}?{PARAM1}=1&{PARAM2}=2
```
커스텀 스킴은 위와 같은 구성으로 이루어져 있다.
- SCHEME: 스킴은 이동하고 싶은 앱
- HOST: 이동하고 싶은 화면 종류. 예를 들어 계정과 관련되어 있다면 auth가 될 것이고, 모임과 관련되어 있다면 group
- PATH: 경로. 화면 종류의 경로로 예를 들어 auth/login, group/detail 이런식으로 구성
- PARAM: 해당 화면 이동 시 필요한 데이터

그러나 커스텀 스킴에는 서로 다른 앱에서 같은 스킴을 사용할 수 있다는 문제가 있다.

그래서 Android의 경우에는 같은 스킴을 가진 앱이 여러 개 있다면 어떤 앱을 열지 선택할 수 있지만, IOS에는 이러한 기능이 없기 때문에 어떤 앱이 열릴지 모르는 문제가 있다.

### 3. App Link & Universal Link
이러한 문제를 해결하기 위해 Android는 App Link를 Ios는 Universal Link를 출시하였다.
App Link와 Universal Link는 커스텀 스킴과는 다르게 웹 주소를 딥링크로 사용한다.

#### App Link
App Link는 딥링크를 https://ddara.app/ 이런식으로 웹 주소 형식을 갖고 있다.

다만 이 경우에도 여러 앱이 해당 url을 딥링크로 등록해서 중복이 일어날 수도 있지만, 이 경우를 대비하여 다음과 같이 검증한다.

Android App에서는 Manifest에 다음과 같이 선언
``` xml
<intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="https" />
        <data android:host="myshop.com" />
        <data android:host="www.myshop.com" />
        <data android:pathPrefix="/product" />
        <data android:pathPrefix="/event" />
</intent-filter>
```

그리고 웹 서버에서는
```
https://myshop.com/.well-known/assetlinks.json 
```
파일에 "이 도메인은 이 앱(패키지명 + 앱 서명 인증서의 SHA-256 지문)을 신뢰한다"고 선언

``` json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.mycompany.myshop",
    "sha256_cert_fingerprints": ["AB:CD:12:..."]
  }
}]
```

해당 과정으로 검증 및 대조하고, 통과되면 앱이 자동으로 열리게 된다.

#### Universal Link

