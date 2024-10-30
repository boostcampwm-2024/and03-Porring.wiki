## 📈 Git 전략

### Commit Message Convention

<br/>

Commit 기록을 보고 완료한 기능이 무엇인지 잘 파악하기 위해 아래와 같은 규칙으로 작성한다.

<br/>

``` bash

{Header}: {완료한 기능 제목}
- Detail1
- Detail2
...

```

### Header 목록

<br/>

|Header|Content|
|:---|:-----|
|**UI**|화면 개발 (View, compose)|
|**Fix**|버그 픽스|
|**Refactor**|리팩토링 진행|
|**Docs**|문서 수정, 주석 추가|
|**File**|파일 삭제, 이름 변경|
|**Chore**|이외 프로젝트 변경사항(빌드, 버전 변경)|
    

<details>
<summary>예시</summary>
<div markdown="1">

<br/>

    ```
    Header: 제목 이름
    - 디테일한 사항들은
    - 이렇게 추가해요
    ```

</div>
</details>

## Branch Convention

- 서로의 작업을 빠르게 합쳐, 변화에 빠르게 대응하기 위하여 GitHub Flow를 활용

### Branch

- main

    => 배포가 가능할 정도로 리뷰된 코드 & 앞으로의 추가 개발의 base가 될 수 있는 코드
    
- dev

    =>개발중인 branch, feature의 merge 대상
    
- feature
    
    => 기능 단위의 branch
    

- 작업진행 → dev pull → push → pr - dev
- pull을 할 때에는 rebase를 활용
- git pull —rebase remote [branch]

```
feature/branch-name
```

## Pull Request Convention

[{task_name}/#{issue_number}] 끝마친 작업 나열

```kotlin
[Login/#2] 로그인 api 연결 
```

- github PR merge 할 때 옵션을 rebase로 지정하기

## Issue Convention

- Issue를 생성할 때 Create Branch를 하여 Issue와 연결된 Branch를 생성한다.
- 연결된 Branch가 아닌 경우에 해당 이슈와 관련된 commit을 하면 #{issue_number}를 명시한다.
- Issue의 Naming은 `[작업이름] 설명`으로?