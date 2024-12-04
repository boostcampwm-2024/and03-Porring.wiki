_Camera, 이미지 처리가 가장 중점적인 프로젝트이기 때문에 어떤 방법을 사용하여 이미지 로딩을 진행할지 고민_

# 🔍 Research

흔히 Image Loading을 위하여 사용하는 기술에는 Coil, Glide가 존재한다. 하지만 이러한 라이브러리를 사용하지 않고도 Image Loading을 구현할 수 있기 때문에 라이브러리를 사용하지 않을 때 어떻게 구현을 하고 어떤 불편함이 있는지 확인하고 Coil과 Glide 중에 어떤 것을 사용하면 좋을지 확인하기로 하였다.

## 📂 라이브러리 사용 X

우리의 앱은 기본적으로 Remote에서 이미지를 다운로드하고 표시하여야 하기 때문에 HttpUrlConnection을 사용하여야 한다.

```kotlin
val url = URL(imageUrl)
val connection = url.openConnection() as HttpURLConnection
connection.doInput = true
connection.connect()
val inputStream = connection.inputStream
val bitmap = BitmapFactory.decodeStream(inputStream)

imageView.post {
    imageView.setImageBitmap(bitmap)
}
```

이와같이 Remote에서 이미지를 다운로드하여 로드할 수 있다.

이렇게만 구성하면 로드하는 동안 UI 작업을 막고 여러 사진들을 로드하는데 시간이 오래 걸리기 때문에 Coroutines를 활용하여 비동기적으로 로드할 수도 있다.

이렇게 라이브러리를 사용하지 않으면 복잡한 과정을 거쳐서 로드를 진행하여야 하며, 효율을 높이기 위해서 캐싱이나 메모리 관리를 하려면 이를 위한 추가적인 설정이 필요하기 때문에 더 복잡해진다. 그리고 이를 제대로 처리하지 않으면 메모리 누수나 성능 저하가 발생할 수 있다.

## 라이브러리 확인

### Glide
Google에서 개발한 Image Load Library.

#### 다양한 포맷
GIF, WebP, PNG, JPG 등 다양한 이미지 포맷을 지원한다. 또한 GIF를 쉽게 로드하고 애니메이션까지 지원하는 특징이 있다.

#### 캐싱
LRU 캐싱 및 디스크 캐싱을 혼용하여 메모리와 저장소 사용량을 효율적으로 관리한다.

Lifecycle에 맞춰서 자동으로 리소스를 정리한다.

#### Resizing 지원
Glide는 기본적으로 Image View 사이즈에 맞게 Image를 다운로드하고 캐싱한다. 명시적으로 Image 사이즈를 변경하려면 override를 호출한다.
```kotlin
Glide
  .with(context)
  .load("Image URL" or "Image 리소스")
  .override(600, 200)
  .into(imageView)
```
이외에더 회정, 블러와 같은 다양한 이미지 변환 작업을 지원한다.

#### 비동기 로드
Glide는 내부적으로 이미지 로드를 IO 스레드에서 처리하여 메인 스레드를 막지 않는다.

#### 단점
- 라이브러리의 크기가 크기 때문에 앱의 크기를 키울 수 있음
- 단순한 사용법에 비하여 고급 기능 구현 시 러닝 커브가 높아짐
- Compose와의 통합이 부족. 최근 업데이트가 1년 전


### Coil
Android용 경량 이미지 로디 및 캐싱 라이브러리.
Kotlin과 Jetpack Compose에 최적화되어 있다. Google의 Kotlin Coroutine과 Jetpack Compose에 최적화.

#### AsyncImage
Jetpack Compose와 완벽히 통합되어 AsyncImage Composable을 기본으로 제공

#### Kotlin 기반
완전히 Kotli으로 작성되어 Coroutine, Flow를 활용한 비동기 로드 및 캐싱 지원

#### 최신 Android 기능
Bitmap 재활용, 디스크 및 메모리 캐싱 기본 제공.

#### 지원
XML, Compose 모두 완벽 지원.
XML => ImageView의 load()를 사용
Compose => AsyncImage 사용

#### 단점
- 캐싱이 되어 있지 않으면 로드하는 시간이 길어짐.
- 동영상 썸네일 생성, GIF 처리 등의 고급 기능 부족


## ✔️ Coil 결정

- 이미지 라이브러리를 사용하지 않으면 캐싱, 성능 처리를 하는데 너무 구현이 복잡해진다는 것을 확인하였고, 제대로 처리하지 못하면 메모리 누수, 성능 저하를 발생시킬 수 있기 때문에 라이브러리 사용하기로 결정.
- Glide와 달리 Coil은 Compose, Coroutine과 완벽 호환되어 Full Compose, Coroutine을 사용하는 우리의 프로젝트에 더 적합하다고 느낌.
- 고급 기능을 제공하지는 않을 예정이기 때문에 Glide를 사용하게 되면 불필요하게 앱의 크기가 커질 수 있다고 판단함. 이후에 GIF를 넣게 되어도 Glide보다 확장성을 고려하여 ExoPlayer를 사용할 것이라고 판단.

따라서 AsyncImage를 통하여 간단하게 이미지를 로드할 수 있는 Coil을 사용하기로 결정하였습니다.


