## 1. 파일 관리?
### Working direcotry
- 나의 작업 공간, 현재 작업하고 있는 공간(폴더)
> .gitignore 파일을 통해 추적되지 않도록 막을 수 있음.

### Staging Area
- (.gitignore에 추가되지 않은) 즉 추적되는 파일의 변경사항을 반영함.

1. unmodified: 변경 X ; 변경되지 않은 파일
2. modified: 변경 O ; 변경된 파일
3. staged: commit의 준비 단계, add한 뒤의 상태

> "add": modified file를 stage, "commit": modified 상태의 checkpoint를 만드는 행위

### Local Repository
- 내 작업이 기록되는 곳, commit을 통해 파일의 변경 사항을 기록하는 곳
> 이를 위해선 push command를 이용

---

## 2. Git 사용법
### 원격 repo 생성 & 로컬 repo 연결
- 원격 repo 생성의 경우 github profile ~ Repositories click -> 우측 상단 New button click
- 로컬 repo 연결의 경우 `git clone (repo address)` command 이용

### .gitignore 이용해 파일 추적 방지
> .gitignore 파일은 숨김처리된 파일이므로 주의!
1. 특정 파일을 추적 해제하고 싶다면 해당 파일명을 그대로 입력(확장자 포함)
2. 특정 확장자를 추적 해제하고 싶다면 `*.(확장자명)` 입력
3. 특정 폴더를 추적 해제하고 싶다면 `(폴더명)/` 입력

### `add`, `commit`, `push`로 추적상태 관리
1. add
	1. 모든 파일: `git add .`
	2. 특정 파일: `git add (파일명)`
2. commit: `git commit -m "(commit message)"`
3. push: `git push origin (branch name)`

### 파일 상태 확인하기 
- `git status` 이용

---

## 3. Branch?
### Branch란?
> 내가 작업하는 독립적인 영역. 한 시점에서 서로 영향을 주지 않는 작업을 진행하기 위한 영역

### Branch 생성 및 전환
1. branch 생성: `git branch (브랜치명)`
2. branch 전환: `git switch (브랜치명)`
> branch 전환의 경우 이전에는 `checkout` command를 사용했지만 현재는 checkout 기능을 switch와 restore 2개로 분리함.

### Branch merge
- `git merge (병합할 브랜치)` 이용

---

## 4. Commit record 확인
### 어떻게 확인?
- `git log` 이용

### 내 브랜치의 최신 주소는?
- 모든 branch ~ HEAD 존재
- HEAD: 현 브랜치의 최신 커밋 참조 값(현 브랜치의 최신 커밋을 가리키는 pointer)
> `git log` 확인 시 commit log에 만약 (HEAD -> (현 브랜치명))이 있다면 HEAD는 현 브랜치의 커밋을 가리키고 있다는 것을 의미하니 참고!

---

## 5. Issue, PR
### Issue
- main 브랜치에서 기능 별로 브랜치를 나누기 전 팀원들과 프로젝트의 진행 현황, 기능 구현, 버그 수정, 리팩토링 등을 공유하기 위해 생성함.

- 내용
	1. 제목
	2. 내용
	3. Assigness: 이슈 작업 담당자
	4. Labels: 작업 태그 할당란
	5. Projects, Milestone: 좀 더 큰 단위의 작업 내용란
	6. Development: Issue와 연결된 브랜치 / PR

- 작성법: Repository ~ Issues click -> New Issue click

### PR(Pull Request)
- main 브랜치에게 Pull을 받아줄 것을 요청

- 내용
	1. Issue 내용의 모든 format
	2. Reviewers: 리뷰가 필요한 상황시, 리뷰를 진행할 사람

- 작성법: Repository ~ Pull requests click -> New pull request click 
