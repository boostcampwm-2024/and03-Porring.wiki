## ❗ 피드백 사항
1. my, follow에 A라는 계정으로 접속 ⇒ 로그아웃 ⇒ B라는 계정 로그인 의 절차를 거치면 A라는 계정의 MyGallery와 Follow가 살아있는 것을 확인함.
2. 업로드 완료 후 my로 이동하면 해당 사진이 반영이 되지 않는 상황이 벌어짐.

## ❓ 해결 방안 고안

위와 같은 문제를 해결하기 위하여 모여서 회의를 진행하였다. 해결방안으로 나온 의견으로 3가지가 존재하였고 각각 서비스에 맞는지 검토하였다.

### Application Restart
로그아웃이 될 때 Application의 context를 가져와서 restart를 해버리는 방법이다.
```kotlin
val packageManager = context.packageManager
val intent = packageManager.getLaunchIntentForPackage(context.packageName)
intent?.apply {
    addFlags(Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK)
}
context.startActivity(intent)
```

위와 같이 flag를 가져와서 기존의 task를 지우고 새로운 태스크로 시작해버리는 방법이다.

#### 장점
- 간결하게 구현할 수 있음.
- 복잡한 과정없이 원하는 동작들을 이루어낼 수 있음.

#### 단점
- 실행해본 결과 동작이 부자연스러움을 느낌.
- 업로드 완료하고 my로 이동할 때 해당 사진이 반영되지 않는 문제를 해결하지 못함.

### Navigator에서 해결하기
navOptions를 지정하여 navigation이 이동할 때마다 각 화면을 stack에 저장하되 state를 저장하지 않게 하여 popbackstack을 하거나 navigate를 했을 때 화면이 재실행되도록 하는 방법이다.

#### 장점
- 문제가 되는 상황들을 모두 해결을 할 수 있을 거라고 생각함.
- navigate해서 간결한 코드로 쉽게 해결할 수 있다.

#### 단점
- navigate에 대한 개념을 완전히 이해하여야 한다.
- 원하는 동작을 위하여 각 화면 별로 backstack 동작을 정의하여야 한다.

### 각 화면에서 pagingSource에 대하여 invalidate하도록 한다.
Login이 되어 있는지 체크하는 부분에서 login이 되어있는 경우에 pagingSource를 재설정하는 과정을 넣는 방법이다.

#### 장점
- 가장 확실한 해결 방법이다.
- 위의 모든 상황들을 해결 가능하다.
- 화면 별로 처리하기 때문에 유연한 처리가 가능하다.

#### 단점
- pagingsource를 가져와서 연결하는 모든 과정을 이해할 필요가 있다.
- 비교적 코드가 길어진다.

## ✔️ 결론
마지막 방법인 pagingSource를 invalidate 하는 방법을 사용하기로 하였다.
다른 방법들에 비하여 각 화면들에 대한 문제 상황을 유연하게 해결할 수 있으며, 부자연스러움이나 문제 상황이 가장 발생하지 않을 방법이라고 판단하였기 때문이다.

## 적용
```kotlin
@HiltViewModel
class MyViewModel @Inject constructor(
    private val postRepository: PostRepository,
) : ViewModel() {
    private val deletedPostIds = MutableStateFlow<Set<String>>(emptySet())
    private var originalGalleryFlow = postRepository.getUserPosts().cachedIn(viewModelScope)

    val galleryFlow = combine(originalGalleryFlow, deletedPostIds) { pagingData, deletedIds ->
        pagingData.filter { post -> post.postId !in deletedIds }
    }

    fun deletePost(postId: String) {
        viewModelScope.launch {
            postRepository.deletePost(postId)
                .onEach {
                    deletedPostIds.update { deletedPostIds.value + postId }
                }
                .catch {
                    Log.e("GalleryItem", "deletePost error: $it")
                }
                .launchIn(viewModelScope)
        }
    }

    fun resetGalleryFlow() {
        deletedPostIds.value = emptySet()
        originalGalleryFlow = postRepository.getUserPosts().cachedIn(viewModelScope)
    }
}
```
처음에 위의 방법처럼 resetGalleryFlow에서 originalGalleryFlow를 새로 가져온 pagingSource를 이용하여 만들어진 Pager를 사용하려고 하였다.
하지만, originalGalleryFlow가 변경되지 않아서 데이터가 변경되지 않는 현상이 그대로 발생하였다.

### 문제 파악 과정
1. PagingSource에서 UI 적용까지 모든 부분에서 데이터를 Log를 찍었다.
2. Repository까지 userId와 pager가 변경되는 것을 확인
3. originalGalleryFlow가 변경되지 않는 것을 확인
4. Repository에서 currentPagingSource를 저장하고 새로운 PagingSource를 만들 때 invalidate 해주도록 구현
5. 그럼에도 이전의 datasource를 활용하는 것을 확인.
6. invalidate와는 관련이 없다!

### 문제의 이유
viewModel에서 cachedIn(viewModelScope)로 Flow를 ViewModel의 CoroutineScope 내에서 캐싱하여, 동일한 Flow를 여러 번 구독해도 데이터 스트림을 재사용하도록 한다.

Flow는 기본적으로 Cold Stream이며 구독이 발생하기 전에는 실행되지 않는다. 하지만, cachedIn은 Hot Stream으로 변환하여, 한 번 생성되면 동일한 Flow를 재사용한다.

cachedIn으로 캐싱된 Flow는 새로운 구독자들에게 같은 PagingData 스트림을 제공한다.

즉, originalGalleryFlow를 대체하여도 기존 cachedIn으로 캐싱된 Flow는 변경되지 않기 떄문에 이전 datasource를 참조하는 것.

- originalGalleryFlow를 새롭게 할당하면, 변수는 새 Flow를 참조하지만, 이미 구독 중인 기존 Flow는 취소되지 않는다.
⇒ 이 때문에, galleryFlow는 여전히 이전에 캐싱된 데이터 스트림을 따라간다.
- Pager와 PagingSource는 invalidate로 새로운 PagingSource를 생성할 수 있지만, 기존 Flow가 새 PagingSource로 연결되지 않으면, 이전 데이터를 계속 반환한다.

### 해결
```kotlin
@HiltViewModel
class MyViewModel @Inject constructor(
    private val postRepository: PostRepository,
) : ViewModel() {
    private val deletedPostIds = MutableStateFlow<Set<String>>(emptySet())
    private val pagerKey = MutableStateFlow(0)

    val galleryFlow = pagerKey.flatMapLatest { key ->
        combine(
            postRepository.getUserPosts().cachedIn(viewModelScope),
            deletedPostIds
        ) { pagingData, deletedIds ->
            pagingData.filter { post -> post.postId !in deletedIds }
        }
    }

    fun deletePost(postId: String) {
        viewModelScope.launch {
            postRepository.deletePost(postId)
                .onEach {
                    deletedPostIds.update { deletedPostIds.value + postId }
                }
                .catch {
                    Log.e("GalleryItem", "deletePost error: $it")
                }
                .launchIn(viewModelScope)
        }
    }

    fun resetGalleryFlow() {
        deletedPostIds.value = emptySet()
        pagerKey.value++
    }
}
```
pagerKey를 만들어서 reset을 할 때 이 값을 변경시켜줌.

pagerKey가 상태가 변경이 되면 새로운 값을 방출함. MutableStateFlow의 값이 업데이트 되고, 그 결과 이를 관찰하고 있는 flatMapLatest가 재구성됨.

#### flatMapLatest?

최신 값에 기반하여 Flow를 다시 생성.

pager.key가 증가할 때마다, 새로운 galleryFlow를 생성하도록 트리거 됨.

이 과정에서 이전 Flow가 취소되고 새로운 Flow가 실행되기 떄문에 기존 PagingSource가 무효화되고 새로운 PagingSource가 생성됨.

pagerKey가 바뀌면 기존 Flow가 자동으로 취소되고, 새로운 Flow를 생성하여 구독한다. 이 과정에서 Pager가 PagingSource가 새롭게 연결된다.

pagerKey값을 기반으로 항상 최신 Flow를 제공한다. 이로 인하여 cachedIn의 HotStream 캐싱 문제를 피할 수 있다.
