# week1

### Git이란?
- 파일의 변경 사항을 추적하고 여러 사용자 간에 해당 파일들의 작업들을 조율하기 위한 분산 버전 관리 시스템

### Working Directory
- 현재 내가 작업하고 있는 곳

### Staging Area
- 내 파일의 변경사항을 반영하는 곳
- unmodified: 변경되지 않은 파일
- modified: 변경된 파일
- staged: 커밋을 위한 준비 단계 (장바구니에 파일을 담은 느낌, add로 담음)

### Local Repository
- 내 작업이 기록되는 곳

### .gitignore
- 워킹 디렉토리 내에서 추적되지 않아야 하는 파일 목록을 지정하는 파일

### 원격 레포지토리에 파일 올리는 법
- ```git add . || git add (파일 이름)``` 변경된 파일 staging
- ```git commit -m "(커밋 메세지)``` 로컬 레포지토리에 변경 사항 반영
- ```git push origin (브랜치 이름)``` 원격 레포지토리에 변경 사항 반영

### 브랜치란?
- 내가 작업하는 독립적인 영역

### 브랜치 만들고 전환하는 법
- ```git branch (브랜치 이름)``` 브랜치 생성 
- ```git switch (브랜치 이름)``` 브랜치 전환
- ```git merge (병합할 브랜치)``` 브랜치 병합

### Issue란?
- 앞으로 개발 할 작은 목표를 담음

### Issue 내용
- 이슈 제목: 작업 태그와 작업 요약
- 이슈 내용: 작업할 브랜치와 작은 단위의 To-Do
- Assignees: 이슈를 작업할 담당자
- Labels: 작업 태그
- Project, Milestone: 큰 단위의 작업 내용을 적을 수 있는 부분
- Development: 이슈와 연결된 브랜치 또는 PR 연결

### Pull Request
- 다른 브랜치에서 작업을 진행한 후 작업한 내용을 메인 브랜치로 반영하는 작업