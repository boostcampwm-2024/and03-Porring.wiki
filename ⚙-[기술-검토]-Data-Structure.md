## 💻 기존의 데이터 구조
<img width="4000" alt="data_structure" src="https://github.com/user-attachments/assets/c24744a2-5cdd-494f-a334-1c8552cc6d0c">
기존의 FireStore에 대해서 모르는 상태로 ERD 설계를 진행하면서 일반적으로 사용되는 RDB 구조로 설계를 진행하였다.

RDB 방식의 구조를 사용하여 Firestore를 활용하려면 많은 데이터 통신 작업을 하게 되는데 이 과정에서 통신이 완료되기 까지 로딩이 너무 오래 걸리는 현상이 일어나서 이를 해결하고자 Network 요청 구조를 가능한 효율적으로 구성하고자 하였다.

### 1. DataSource분리

작업을 진행하며 가장 중점적으로 고려한 부분은 추후 수정에 대비해, 변경에 유연하게 대처할 수 있도록 하는 것이었다. 또한 DB와 통신하는 작업을 API를 제공하는 것처럼 인터페이스로 제공하고, 이에 따라 팀원들이 함수 하나로 손쉽게 데이터를 요청할 수 있도록 하는 것을 목표로 작업을 진행했다.

Firestore의 경우 REST API방식처럼 요청을 보내고 받아오는 방식이 아니었기 때문에, 각각의 Collection별로 DataSource로 분리해 인터페이스를 작성했다.

### 2. Repository에서 취합

UI에 표시되어야 할 값을 여러 DataSource에서 가져와야 하기 때문에 Repository에서 이를 취합해 UI에 표시될 모델로 매핑해 전달하도록 만들었다.

우선 Post를 가져오는 것부터 진행했다. 제일 먼저 Post의 ID를 알아야 하기 때문에 이를 먼저 가져온 뒤 해당 ID를 기반으로 Tag와 Reaction을 가져온 뒤 이를 매핑하는 방식으로 진행했다.

(Follow기능의 경우 미구현 상태이기 떄문에 추후에 추가 할 예정)

### 3. 비동기 작업으로 속도 개선

Collection을 통합해서 쿼리를 전송할 수 없기 때문에 기본적으로 하나의 Post를 불러오는데도 쿼리를 많이 요청해야 했고, Home화면의 경우 초기에 10개의 Post를 불러오기 때문에 로딩시간이 평균적으로 6~7초로 너무 길었다.

![coroutine](https://github.com/user-attachments/assets/9031261d-03eb-4200-9183-2e8aafc9fb69)

어차피 데이터를 불러오려면 모든 쿼리 요청을 보내야 했고, postId값만 있다면 이후에는 순서에 상관없이 데이터를 요청해도 상관 없었기 때문에 코루틴을 사용해 post를 가져오는 작업 이후 모든 요청을 비동기로 요청하도록 변경했다.

```kotlin
val tagsDeferred = async {
		posts.map {
        async {
            tagDataSource.getPostTag(it.postId).getOrElse {
                throw IOException("태그 불러오기 실패")
            }
        }
}.awaitAll()

val reactionsDeferred = async {
    posts.map {
        async {
            reactionDataSource.getReactionByPostId(it.postId).getOrElse {
                throw IOException("리액션 불러오기 실패")
            }
        }
}.awaitAll()
```

그 결과 로딩 시간을 평균 2초 정도로 단축시킬 수 있었다.

![coroutine2](https://github.com/user-attachments/assets/56a4e207-4f28-42d4-991d-3f7aa431a5bf)

## ⚠️ 문제점
위와 같이 RDB 구조로 Firestore 네트워크 통신을 구현하였을 때 가능한 속도를 높일 수 있었으나 다운로드, 업로드 속도의 한계가 존재하였다.
또한, 기본적으로 쿼리 요청이 너무 많아서 Firestore의 경우 요청 쿼리 횟수를 기준으로 가격이 책정되기 때문에 예상보다 높은 가격으로 책정이 되고 있었다.

### 🔍 Firestore 구조 확인
팀원들과 Firestore에 대해서 확인해본 결과 Firestore는 기본적으로 NoSQL 기반으로 데이터베이스를 제공하고 있었다. 이를 억지로 RDB 구조로 사용하기 위하여 많은 쿼리들을 보내고 있었다.

따라서 지금 발생하는 문제들을 해결하기 위해서는 현 RDB 방식에서 NoSQL 방식으로 설계된 ERD를 만들고 데이터 구조를 변경하여야 함을 알게 되었다.
실제 서비스를 진행하기 위해서는 NoSQL기반의 데이터 구조로 변경하는 것이 시급해보인다.




