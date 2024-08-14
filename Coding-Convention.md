# 🚀 supernova 의 코딩 컨벤션

## 📍 Branch

> 브랜치는 `main`, `develop`, `feature` 를 사용하며 추가적인 브랜치는 feature의 하위로 생성합니다.
> 

### 🧷  작업 규칙

- 작업을 시작하기 전 Issue 를 발행합니다.
- 하나의 이슈는 가능한 하나의 커밋으로 구현합니다.
- PR 요청 당사자가 스스로 merge 합니다.

### 🧷  branch 규칙

- **이름 형식** → **feature/domain-이슈번호**
    - ex) feature/post-1
- 이슈 번호를
- 추가 기능 작업
    - 항상 develop 브랜치에서 분기하여 feature 브랜치를 생성합니다.
- 생성된 feature 브랜치의 수명은 되도록 짧게 가져갑니다.(자주 push하고 생성합니다.)
- 항상 develop은 Pull Request 를 통해 merge 합니다.
- QA 중 버그가 발생할 시, 기존의 규칙대로 feature를 생성하거나, hotfix 브랜치를 생성합니다.(특별히 구분하진 않습니다.)

---

## 📍 Issue/PR Convention

### 🧷  Issue

- **제목 형식** → **[Domain] 내용 요약**
    - ex) [FEATURE] 게시글 생성 기능 구현
- **Assignees / Labels** 를 할당합니다.
- 기능에 관련된 Issue라면 **Projects** 를 태그합니다.
- 이후 PR과 연동하여(PR 생성 시 Issue 를 태그하여) 진행상황을 공유합니다.

### 🧷  PR

- **제목 형식 → [FEATURE] 구현한 내용**
    - ex) [FEATURE] 게시글 생성 기능 구현
- PR 우측  **Reviewers** 필수로 추가
- 본문 하단에 키워드와 함께 이슈를 연동합니다.
    - 이슈 종료 키워드
        - resolve - 보통의 기능 추가 완료
        - fix - 이미 만든 기능의 버그 수정
        - close - 단순히 해당 이슈를 닫기
    - merge 시 자동으로 이슈가 close 됩니다.
- PR 시 반드시 1명 이상의 승인을 받고, 요청 본인이 merge 합니다.

---

## 📍 Commit Convention

### **🧷 형식**

`태그`: `구현한 내용`

### **🧷 예시**

feat: Oauth2.0 기반의 카카오 로그인 구현

| Tag Name | Description |
| --- | --- |
| Feat | 새로운 기능 추가 |
| Fix | 버그 수정 |
| Design | CSS 등 사용자 UI 디자인 변경 |
| !BREAKING CHANGE | 커다란 API 변경의 경우 |
| !HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우 |
| Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 |
| Refactor | 프로덕션 코드 리팩토링 |
| Comment | 필요한 주석 추가 및 변경 |
| Docs | 문서 수정 |
| Test | 테스트 코드, 리펙토링 테스트 코드 추가 |
| Chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트 |
| Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 |
| Remove | 파일을 삭제하는 작업만 수행한 경우 |

---

## 📍 Java Style

> 구글의 코딩 컨벤션을 기본으로 합니다.
> 

[GitHub - JunHoPark93/google-java-styleguide: Google의 Java StyleGuide를 번역한 문서 📝](https://github.com/JunHoPark93/google-java-styleguide)

---

## 📌  File Naming & Structure

### 🧷 File Naming

각 파일의 명명 규칙은 다음을 따릅니다.

아래에서 name 의 경우 도메인 이름(ex. Post-)을 그대로 사용해도 되고, 기존 name 에 중복 우려가 있거나 추가적인 의미가 필요할 경우 유연하게 수정 가능합니다.(ex.PostSave-)

- dto
    - [name]Request, [name]Response
- Controller/Service/Repository
    - [name]Controller
    - 이하 동일, 아래 예시 참조.

### 🧷 File Structure

![image](https://github.com/user-attachments/assets/5aae18da-4d22-4e5a-b116-a228c094bae2)

- /domain
    - 각자 맡은 도메인을 작업할 패키지 입니다.
    - ex) 글에 관련된 api 를 작성하는 경우 `post` 라고 이름 짓습니다.
    - /domain/`Entity`.java
        - `entity` 를 정의하는 파일입니다.
        - 앞서 erd 에서 정의한 각 entity 를 작성합니다.
    - /dto
        - /request/`Request`.java
            - `request` 를 정의하는 파일입니다.
            - 클라이언트로부터 각 api 에 필요한 data를 받아오는 형식을 정의합니다.
        - /response/`Response`.java
            - `response` 를 정의하는 파일입니다.
            - 클라이언트에게 data를 반환하는 형식을 정의합니다.
    - /presentation/`Controller`.java
        - api 가 담긴 `controller` 를 구현하는 파일입니다.
    - /infrastructure/`Repository`.java
        - DB 에 접근하는 `repository` 를 구현하는 파일입니다.
    - /application/`Service`.java
        - 비즈니스 로직이 담긴 service 를 구현하는 파일입니다.

---

## 📍 Conflict, Push

- develop 브랜치 동기화
    
    ```bash
    feature/domain-1$ git pull upstream develop
    ```
    
- 분기하여 feature 브랜치에서 작업, 커밋
    
    ```bash
    develop$ git switch -c feature/domain-1
    ```
    
- 다시 develop 브랜치로 이동하여 동기화(pull), feature 브랜치로 이동
    
    ```bash
    feature/domain-1$ git pull upstream develop
    feature/domain-1$ git switch feature/domain-1
    ```
    
- develop 브랜치를 feature 브랜치에 merge
    
    ```bash
    feature/domain-1$ git merge develop
    ```
    
- resolve conflict(충돌 해결: 작업 내용이 겹칠 경우 공유하여 어떤 작업을 merge 할 지 의견 나누기)
- 이후 commit, push