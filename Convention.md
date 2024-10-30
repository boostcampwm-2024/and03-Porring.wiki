## 📈 Git 전략

### GitHub Flow

- 출시를 고려하고 있지 않기 때문에 Git Flow와 같이 무거운 전략이 필요 없을 것으로 판단
- 서로의 작업을 빠르게 합쳐, 변화에 빠르게 대응하기 위함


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
    


## 문서화 규칙

- 완료한 기능 명세
- 
- 고민사항

Wiki와 Notion에 모두 정리

노션에 모두 흩뿌려놓고 Wiki에 정리해서 올려놓는 것이 좋다고 생각

프로젝트를 하면서 기술을 어떻게 사용했는지

어떤 기획으로 어떤 회의를 했는지

우리는 어떤 고민을 했고, 어떤 식으로 협업을 했다.

기술적인 설정 근거와 협업 방식

면접관들에게 어떤 것을 보여주고 싶은지를 생각하고 그런 것들을 작성한다.

## 브랜치 전략 - Github Flow

- git flow?
- main
    
    : 배포가 가능할 정도로 리뷰된 코드 & 앞으로의 추가 개발의 base가 될 수 있는 코드
    
- dev
    
    : 개발중인 branch, feature의 merge 대상
    
- feature
    
    : 기능 단위의 branch
    

main - dev - feature

1. 작업진행 → dev pull → push → pr - dev

pr 날릴 떄도, pull 할 때에도 rebase를 이용해보는 것은 어떤지?

git pull —rebase remote [branch]

github PR merge 할 때 옵션을 rebase로 지정하기

Git Flow를 쓰기에는 프로젝트 규모가 작음. 릴리즈 버전을 관리할 필요가 없다고 판단.

GitHub Flow를 사용하여 개발 진행해보는 걸로

feature/branch-name

## Pull Request Convention

[{task_name}/#{issue_number}] 끝마친 작업 나열

```kotlin
[Login/#2] 로그인 api 연결 
```

## Issue Convention

브랜치 전략을 따라가도 될 듯?