# Firestore기본

`Firestore`는 ***Collection***을 기반으로 데이터를 저장한다. ***Collection***은 `관계형 데이터베이스`에서 말하는 ***Table***과 유사한 개념으로 각 ***Collection***은 ***Document***를 사용해 데이터를 저장한다.

***Doucument***는 ***Row***와 비슷하게 `개별 데이터`를 저장하는 역할로 각 ***Document***는 `Key`와 `Value`로 이루어진 필드로 구성된다. 

`Firestore`의 경우 ***NoSQL*** 기반의 데이터베이스이기 때문에 `관계형 데이터베이스`처럼 엄격한 스키마 구조를 가지지 않는다. 따라서 각 ***Document***에 필드는 자유롭게 구성이 가능하며, ***Document*** 안에 ***Collection***을 중첩 할 수도 있다.

<br/>

# Query

Firestore는 NoSQL기반의 데이터베이스지만, 기본적으로 요청시에 원하는 데이터를 가져오기 위한 간단한 쿼리를 지원한다.

### where()

특정 필드의 값을 기반으로 조건에 맞는 값을 필터링 하는 메소드로, `.where()`로 원하는 필터 내용을 만들 수 있으며, `.whereEqualTo()`, `.whereGreaterThan()`, `.whereIn()`와 같이 특정 값을 기반으로 간단한 필터링을 제공하는 메소드를 사용할 수도 있다.

### orderBy()

특정 필드를 기준으로 정렬하는 메소드로, `.orderBy("정렬 기준이 될 필드 Key", 정렬 방향)` 형식으로 사용해 기준이 될 필드와 해당 값을 기준으로 정렬하는 방향을 지정해줄 수 있다. 

`orderBy`는 다른 쿼리 없이 사용할 경우 기준이 되는 값만 가져와 정렬해 주기 때문에 `where`와 잘 조합해 시용할 경우 `Firestore`의 탐색 횟수를 줄일 수도 있다.

<br/>

# 데이터 다루기

### 단일 접근

`Friestore`는 ***Document***를 기준으로 데이터가 저장되고 불러와 진다.  기본적으로 데이터에 대한 접근은 ***Collection***을 기반으로 하며, ***Collection***명과 ***Document***명을 입력해 ***Document***를 지정한 뒤 `.get()`메소드를 사용해 데이터를 불러올 수 있다.

```kotlin
val firesotre = Firebase.firestore
val postCollection = firestore.collection("post")

val postA = postCollection.document("postA").get()
```

***Document***를 지정한 뒤 데이터를 불러올 경우 `DocumentSnapshot`의 형태로 반환되며 해당 Snapshot에는 해당 Document에 대한 정보와 함께 저장된 데이터를 함께 반환하게 된다.

`.data`프로퍼티에 접근해 `Map`형태로 해당 데이터를 조회할 수 있으며, ***DocumentSnapshot***에서 제공하는 `.toObject()` 메소드에 해당 필드에 대응되는 구조를 가진 Class형식을 입력해 객체형태로 바로 변환이 가능하다.

<br/>

### Query를 통한 접근

`.where()`이나 `.orderBy()`메소드를 사용해 쿼리를 사용해 데이터를 가져올 경우 ***QuerySnapshot***의 형태로 데이터가 가져와 진다. ***QuerySnapshot***은 ***QueryDocumentSnapshot***들을 가지고 있는 값으로 쿼리를 통해 필터된 ***DocumentSnapshot***들을 ***QueryDocumentSnapshot***의 형태로 가지고 있다. 기본적으로 ***Collection***과 같이 `.map()`, `forEach()`와 같은 메소드들을 제공한다.

`.map()` 메소드를 사용해 각 ***Snapshot***들에 `.toObject()`를 사용하면 , 해당 타입의 ***List***로 반환된다.

```kotlin
suspend fun getRandomPost(page: Long, perPage: Long): List<Post> {
    val result = postCollection
        .whereGreaterThan("random", page)
        .orderBy("random", Query.Direction.ASCENDING)
        .startAt(page)
        .limit(perPage)
        .get()
        .await()
        .let { q -> q.map { it.toObject(Post::class.java) } }
        // List<Post>로 반환
```

<br/>

# Random 로직 만들기

`Firestore`에서는 기본적으로 랜덤하게 값을 가져오는 방법이 존재하지 않는다. 따라서 클라이언트에서 랜덤하게 데이터를 가져와야 했고, 이를 구현하기 위해 각 `Post`에 ra***ndom필드***를 사용해 시드를 배정할 수 있도록 했다.

```kotlin
Post(
    ...
    random = (0..Long.MAX_VALUE).random()
)
```

이후 데이터 요청시 쿼리를 통해 랜덤한 값을 기준으로 데이터를 불러와 랜덤한 데이터를 가져온다.

```kotlin
val randomValue = (0..Long.MAX_VALUE).random()

val result = postCollection
    // randomValue를 기준으로 시드가 이상인 값을 가져옴
    .whereGreaterThan("random", randomValue)
    .orderBy("random", Query.Direction.ASCENDING)
    .limit(10)
    .get()
```

페이징 시 무제한으로 데이터를 제공하기 위해 어떤 방식을 사용할지, Random시드 관리에 대한 부분에 대해서는 추후 결정이 필요하다.