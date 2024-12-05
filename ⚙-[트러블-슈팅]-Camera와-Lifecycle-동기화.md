## ⚠️ 문제 상황

많이 일어나는 상황은 아니었지만 카메라를 연결했을 때 특정 기기, 혹은 여러 기기에서 간헐적으로 Exception이 발생하여 앱이 종료되는 일이 발생하였다.

특정 조건을 만족하면 반드시 발생하는 일이 아니라 간헐적으로 발생하기 때문에 원인 파악이 어려웠는데, 이런 경우는 보통 비동기 문제라는 것을 경험적으로 알고 있어서

카메라와 앱의 생명 주기 간 문제가 발생하는 것으로 예상하였다.

카메라는 카메라를 실행시키는 전용 Thread가 있고, 이런 Thread와 우리가 만드는 App의 MainThread 간의 데이터 통신이 필요하기 때문에 이런 것들을 잘 다루는 것이 중요하다.

그래서 **"간헐적"**으로 발생하는 것을 막기 위해, 그리고 조금 더 안전한 CameraX API 사용을 위해 카메라의 상태와 생명 주기를 맞추기로 했다.


## ✔️ 문제 해결

### CameraState

카메라를 안전하게 사용하기 위해서는 카메라의 여러 상태에 따라 사용할 지, 말아야 할 지를 결정해야 한다.

그래서 CameraX의 LifeCycleCameraController에는 이러한 상태를 관찰할 수 있는 LiveData를 제공해 준다.

```kotlin
val cameraStateLiveData = lifeCycleCameraController.cameraInfo?.cameraState
```
(cameraState는 Livedata이다.)

위의 코드 그대로 사용한다면, 아마 null을 반환하는 것을 알 수 있다.

왜냐하면 카메라가 준비되어 있는 시점인지 아닌지 알 수 없기 때문이다.

따라서 언제 준비되는지 알아야 하는데, 이때 LifeCycleCameraController에는 initializationFuture가 존재한다.

이 Future를 통해 어느 시점에 init되는지 callback으로 알 수 있다.

callback은 `Kotlin`스럽지 않으니, 이를 suspend하게 바꿀 수 있는 함수를 먼저 준비했다.

```kotlin

suspend fun <T>ListenableFuture<T>.getSuspendedResult(context: Context):T= suspendCoroutine{ continuation ->
    this.addListener({
        try {
            continuation.resume(get())
        } catch (e: Exception) {
            continuation.resumeWithException(e)
        }
    },ContextCompat.getMainExecutor(context))
}
```

이제 위의 확장함수를 사용해서 카메라가 준비되는 것을 기다리면 된다.

suspend 함수이니, Fragment라면 viewModelLifecycleOwner.lifecycleScpoe,

Activity라면 lifecycleScope를 사용하여 launch(혹은 async)를 하면 된다.

<br/>

<br/>

이번 프로젝트에서는 Compose를 사용했기 때문에, LaunchedEffect를 사용하였다.

```kotlin

//livedata 저장
var cameraStateLiveData: LiveData<CameraState>? = null

//카메라 상태 저장
var cameraState: CameraState? by remember { mutableStateOf(null) }

//observe할 동안 할 일
val observer = remember {
    Observer<CameraState> { state ->
        cameraState = state
    }
}


LaunchedEffect(Unit) {
    //카메라가 완료될 때 까지 대기
    cameraController.initializationFuture.getSuspendedResult(context)
    //livedata 저장
    cameraStateLiveData = cameraController.cameraInfo?.cameraState
    //observing
    cameraStateLiveData?.observeForever(observer)
}
```

livedata를 observeForever를 해 주었는데, 이렇게 되면 LifeCycle과 관계 없이 계속 observing 할 것이다.

그래서 DisposableEffect로 removeObserver를 하여 해제해 주었다.

```kotlin
DisposableEffect(Unit) {
    //dispose 될 시 해제
    onDispose {
        cameraStateLiveData?.removeObserver(observer)
    }
}
```

### ❓ 왜 DisposableEffect에서 모두 처리 하지 않았나?

DisposableEffect는 의외로 lambda 내부가 suspend가 아니다. 따라서 suspend 함수를 실행할 수 없다.

![스크린샷 2024-12-03 오후 8 46 11](https://github.com/user-attachments/assets/4def5da7-a940-4fe5-be96-5e88812ae8c4)

LaunchedEffect는 block이 suspend이기 때문에 suspend 함수를 실행할 수 있다.

![스크린샷 2024-12-03 오후 8 46 34](https://github.com/user-attachments/assets/97bc852f-fe4c-48ad-bb3f-40912122a38c)