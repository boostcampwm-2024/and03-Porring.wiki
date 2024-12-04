_Google Auth를 사용해 Email 회원가입 기능을 제공하고 있으나, 사용자의 입장에서는 아직 알 수 없는 어플리케이션에 개인정보를 제공하는게 꺼려질 수 있다._

_따라서 Google Login을 사용해 회원 가입을 하지 않고 로그인 할 수 있도록 소셜 로그인 기능을 추가했다._

<br/>
<br/>

# Credential Manager

<b><i>Firebase Auth</b></i>의 공식 문서에서는 `BeginSignInRequest`를 사용해 구글 ID토큰 요청을 보내 인증하는 방식을 가이드 하고 있었다.

하지만 이 방법으로 코드를 작성했을때 해당 방법이 `Deprecate`되었다는 것을 알 수 있었고, Android 공식 문서를 확인해 `CredentialManager`를 사용해 인증 정보를 처리하는 방식을 권장하고 있다는 것을 알 수 있었다.

<br/>

`Credential Manager`는 Jetpack라이브러리에 포함된 API로, 하나의 API로 다양한 방식의 로그인을 지원한다.

패스키를 사용해 생체 인식, PIN번호 입력, 패턴 입력과 같은 인증을 제공하는 것도 가능하며, 안드로이드 기기에 등록된 Google계정을 사용해 인증하는 방법도 제공하고 있다.

<br/>

# 사용 방법

### 1️⃣ Google 로그인 요청 생성

CredentialManager에서 Google계정을 사용한 로그인 요청을 보내기 위해서는 우선 Google계정 로그인에 대한 요청을 인스턴스로 생성해야한다.

``` kotlin
val googleIdOption: GetGoogleIdOption = GetGoogleIdOption.Builder()
  .setFilterByAuthorizedAccounts(false)
  .setServerClientId(WEB_CLIENT_ID)
  .build()
```

`GetGoogleIdOption`의 빌더를 생성해 해당 빌더에 원하는 옵션을 세팅해 빌드해주면 요청이 인스턴스화된다.

> - `setFilterByAuthorizedAccounts`: 매개변수를 `ture`로 전달할 경우 API를 호출해 사용자가 이전에 로그인한 계정이 있는지 확인할 수 있다.
>
> - `setServerClientId(WEB_CLIENT_ID)`: 서버클라이언트 ID를 입력해야 OAuth에서 등록된 클라이언트로 인식해 인증이 진행된다.
>
> - `setAutoSelectEnabled`: 매개변수를 `true`로 전달할 경우 사용자가 이전에 인증한 정보가 있다면 자동으로 로그인 할 수 있도록 설정할 수 있다.

<br/>

### 2️⃣ CredentialManager인스턴스 생성 후 인증 요청

생성된 인증 옵션을 `GetCredentialRequest `에 전달해 인증 요청을 생성한 뒤 `CredentialManager`에 요청을 보내 인증 정보를 가져온다.

``` kotlin
// 생성한 요청 옵션을 추가해 인증 요청을 생성
val credentialManager = CredentialManager.create(context)
val request: GetCredentialRequest = Builder()
  .addCredentialOption(googleIdOption)
  .build()


credentialManager.getCredential(
    request = request,
    context = activityContext,
)
```

<br/>

### 3️⃣ 인증 결과 처리

가져온 인증 결과를 처리해 Google인증 정보를 가져와야 한다.

`getCredential`을 통해 가져온 인증 정보는 크게 `PublicKeyCredential`, `PasswordCredential`, `CustomCredential` 3가지로 나뉜다.

Google토큰 정보의 경우 `CustomCredential`에 해당하기 때문에 when문을 사용해 Google에 대한 인증정보를 핸들링 할 수 있도록 해준다.

``` kotlin
when (credential) {
    is PublicKeyCredential -> {}

    is PasswordCredential -> {}

    is CustomCredential -> {
        // credential의 type을 확인해 해당 credential이Google ID 토큰 타입임을 확인한다.
        if (credential.type == GoogleIdTokenCredential.TYPE_GOOGLE_ID_TOKEN_CREDENTIAL) {
         // 인증 로직 작성
        }
    }

    else -> {
      Log.e(TAG, "Unexpected type of credential")
    }
}
```

<br/>

### 4️⃣ Google토큰을 사용해 Auth에 로그인

Google ID 토큰을 가져오긴 했지만 Auth에 등록하기 위해서는 `AuthCredential`라는 새로운 인증정보를 생성해 Auth에 로그인 요청을 보내야했다.

`AuthCredentail`을 생성하기 위해 가져온 인증 정보에서 GoogleID토큰을 추출한 뒤 해당 토큰을 사용해 다시 AuthCredential을 생성해 사용자 로그인 기능을 구현했다.

``` kotlin
val googleIdTokenCredential = GoogleIdTokenCredential.createFrom(credential.data)

GoogleAuthProvider.getCredential(googleIdTokenCredential.idToken, null).let {
    auth.signInWithCredential(it)
}
```

<br/>
<br/>

# 프로젝트에 적용하기

<div align="center">

<img width="800" alt="auth_flow" src="https://github.com/user-attachments/assets/fe847105-2c73-4815-8951-9c6b1f3ecbd4">

</div>

<br/>

`Porring`에서는 멀티 모듈을 사용해 Network요청을 분리하고 있었기 때문에 Auth에 대한 요청을 분리해 작성해야 했지만, `CredentialManager`의 경우 `ActivityContext`를 사용해 호출하고, 인증 정보를 가져온다.

물론 `Hilt`를 사용해 <b>Application Context</b>를 공급해 사용할 수 있기도 하지만, `context`의 경우 최대한 Presentation영역에서 처리하는게 옳다고 생각하기도 하고, `CredentialManager`의 경우 사용자와 상호작용을 하기 때문에 Presentation영역에 위치 하는게 맞다고 판단했다.

따라서 Util패키지를 통해 CredentialManager를 호출해 인증을 진행한 뒤 Credential객체를 반환하도록 만들고, 반환되는 Credential객체를 전달해 핸들링 하는 방식으로 로그인을 구현했다.

<br/>

### CredentialProvider - Util

``` kotlin
internal suspend fun getCredential(
    platform: LoginPlatform,
    context: Context,
): Result<GetCredentialResponse> {
    return runCatching {
        val credentialManager = CredentialManager.create(context)
        val credentialOption = when (platform) {
            LoginPlatform.Google -> buildGoogleOptions()
        }
        val request = GetCredentialRequest.Builder()
            .addCredentialOption(credentialOption)
            .build()

        credentialManager.getCredential(
            request = request,
            context = context as Activity
        )
    }
}

private fun buildGoogleOptions(): GetGoogleIdOption {
    return GetGoogleIdOption.Builder()
        .setFilterByAuthorizedAccounts(false)
        .setServerClientId(BuildConfig.GOOGLE_CLIENT_ID)
        .setAutoSelectEnabled(true)
        .build()
}
```

혹시나 다른 플랫폼 인증 정보를 요청하는 경우가 생길 경우를 대비해 플랫폼에 대한 정보를 `enum`클래스로 만들어 전달하도록 했다.

<br/>

### AuthRepository

뷰모델을 통해 `AuthRepository`에 인증 객체를 전달하고 해당 객체의 타입을 식별해 핸들링 할 수 있도록 했다.

Auth에 대한 모든 동작은 `googleAuthDataSource`에서 진행하도록 했다.

```
fun signInWithCredential(credential: Credential): Result<Unit> {
    return kotlin.runCatching {
        when (credential) {
            is CustomCredential -> handleCustomCredential(credential)
        }
    }
}

private suspend fun handleCustomCredential(credential: CustomCredential) {
    if (credential.type == GoogleIdTokenCredential.TYPE_GOOGLE_ID_TOKEN_CREDENTIAL) {
        googleAuthDataSource.signInWithCredential(credential)
    }
}
```

공개키 인증이나, 비밀번호 인증에 대한 핸들링 역시 Repository에서 진행할 수 있도록 상위 함수를 만들어 분류할 수 있도록 했고,

다시 CustomCredential에 대한 핸들링을 처리하는 과정에서 Google ID 토큰 타입을 식별해 핸들링 할 수 있도록 했다.

<br/>

### Google Auth Data Source

GoogleAuth 인증 정보를 가져오는 것은 Google Auth에 대한 기능을 제공하는 DataSource내부에서 진행하는게 역할에 맞다고 판단해 가져온 토큰을 사용해 Auth 인증정보를 만든뒤 해당 정보를 통해 SignIn을 진행하도록 했다.

``` kotlin
override suspend fun signInWithCredential(credential: CustomCredential): Result<Unit> {
    return kotlin.runCatching {
        val googleIdTokenCredential = GoogleIdTokenCredential.createFrom(credential.data)

        GoogleAuthProvider.getCredential(googleIdTokenCredential.idToken, null).let {
            auth.signInWithCredential(it)
        }
    }
}
```