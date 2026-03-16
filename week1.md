# Week1 Git 정리

### Git
- 파일의 변경 사항을 추적하고 여러 사용자 간에 해당 파일들의 작업들을 조율하기 위한 분산 버전 관리 시스템

## 1. 파일 관리

### Working Directory
- 내가 현재 작업하고 있는 공간(폴더)

### Staging Area
- 추적되는 파일들(`.gitignore`에 추가되지 않은)의 변경사항을 반영하는 곳

1. `unmodified`: 변경되지 않은 파일
2. `modified`: 변경된 파일
3. `staged`: commit을 위한 준비 단계 (`add`를 통해 modified file을 stage 한다.)

### Local Repository
- 내 작업이 기록되는 곳
- Staging Area에 올라간 파일들의 변경 사항을 기록하는 곳 (`commit`을 통해 `local repository`에 반영한다.)
- 이후 `push` 명령어를 통해 원격 레포에 반영

## 2. Git 사용법
### .gitignore
- Working Directory 내에서 추적되지 않아야 하는 파일 목록을 지정하는 파일
- .gitignore은 숨김처리(`.`) 된 파일이기 때문에 파일 탐색기에서 숨김 처리 해제해야 함

1. 특정 파일을 추적 해제하고 싶을 때: `파일명.(확장자 이름)`
2. 특정 확장자를 추적 해제하고 싶을 때: `*.(확장자 이름)`
3. 특정 폴더를 추적 해제하고 싶을 때: `(폴더 이름)/`

### `add`, `commit`, `push` 명령어
1. `add`: 파일을 `staged` 상태로 변경하고 싶을 때 사용하는 명령어
    - 모든 파일: `git add .`
    - 특정 파일: `git add (파일 이름)`

2. `commit`: `staged` 된 파일들의 변경 사항을 로컬 레포에 반영하고 싶을 때 사용하는 명령어

    `git commit -m "(커밋 메시지)"`

3. `push`: 로컬 레포에 반영된 내용을 원격 레포에 보내기 위해 사용하는 명령어

    `git push origin (브랜치 이름)`

## 3. 브랜치(Branch)
### Branch
- 내가 작업하는 독립적인 영역
- 한 시점에서 서로에게 영향을 주지 않은 작업을 진행하기 위해 생성
- `main` 브랜치가 기본 브랜치로 설정

### Branch 생성 및 전환, 병합
1. branch 생성: `git branch (브랜치 이름)`
2. branch 전환: `git switch (브랜치 이름)`
3. branch 병합: `git merge (병합할 브랜치)`
    > `merge` 명령어는 충돌 위험이 있어 사용 X. 보통 병합을 위해 `Pull Request`를 사용!

## 4. Commit 기록 조회
### 조회 방법
- `git log` 명령어 사용

### 내 브랜치의 최신 주소
- `Head`: 현재 브랜치의 최신 커밋을 참조하는 값

## 5. Issue, PR
### Issue
- `main` 브랜치에서 기능 브랜치를 나누기 전 팀원들과 프로젝트의 작접 진행 현황과 기능 구현, 버그 수정, 리팩토링 등을 공유하기 위해 생성하는 것

- Issue 내용
    - 제목
    - 내용
    - Assignees: 해당 이슈를 담당하는 작업자
    - Labels: 이슈의 종류나 상태를 구분하기 위한 태그
    - Projects, Milestone: 프로젝트 진행 상황이나 목표 일정과 연결하는 항목
    - Development: 해당 이슈와 연결된 브랜치 또는 Pull Request 정보

### Pull Request(PR)
- 이슈 생성 후 다른 브랜치에서 작업한 내용을 main 브랜치에게 반영하도록 요청하는 것
- PR 내용
    - 제목
    - 내용
    - Reviewers: Pull Request의 변경 사항을 검토하고 코드 리뷰를 진행하는 사람
    - Assignees
    - Lables
    - Projects, Milestone
    - Development
    