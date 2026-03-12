### Git이란?
- 파일의 변경 사항을 추적하고 여러 사용자 간에 해당 파일들의 작업들을 조율하기 위한 분산 버전 관리 시스템이다

- 저장소는 내 컴퓨터인 로컬(local), 인터넷 상 저장소인 Github를 원격(remote)으로 이해한다.

- Git은 한 파일이 아닌 여러파일을 관리할 수 있도록 저장소(repository)라는 개념을 사용한다.
이 역시 로컬과 원격으로 나누어져 있다.

### Working Direcotry
내가 현재 작업하고 있는 공간(폴더)를 **워킹 디렉토리**라고 부른다. <br>
`.gitignore` 파일을 생성하여 해당 파일들을 모두 넣어주면, 변경 사항이 추척되지 않는다.

### 파일 상태
추적되는 파일들은 세가지 상태로 나눈다. <br>
`unmodified(변경 없음) -> 변경됨(modified) -> 스테이지됨(staged)`

**그 전에!! add와 commit의 개념을 먼저하자.**

변경사항이 생기면(`modified`)에서 "체크포인트"를 만들고 싶다? `commit`을 하면 된다.

이런 과정 중에 커밋을 선택해서 할 수 있는 것이 staged 단계이다.

`modified -> staged -> commit`의 단계로 볼 수 있다.
이때, `modified`된 파일을 `staged`하는 것을 `add`한다고 한다.

`commit`을 통해 변경 사항을 기록하는 곳을 **Local Repository**라고 부른다.
이후, 이 변경 사항을 원격(Github)에 반영하기 위해서는 `push`라는 명령어가 필요하다.

### Git 사용법 요약
1. 원격 레포 생성하고 로컬 레포와 연결
 github에서 레포를 만들고 <br> `git clone (레포지토리 주소)` <br>를 입력한다.

2. `.gitignore` 로 파일 추적되지 않게 관리하기
 앞서 말했다시피 추적이 되지 말아야할 파일도 있기 때문에 `.gitignore`을 생성하여 한다. <br>
    - [gitignore.io](www.gitignore.io "gitignore.io") 라는 사이트를 활용하면 내 프로젝트에 맞는 `.gitignore` 파일을 자동으로 생성하는 것이 가능!
    - `touch` 명령어로 파일 생성이 가능하다

    > **`.gitignore`의 사용법** <br>
    > - `*.txt` : txt 확장자 전부 <br>
    > - `folder_name/` : folder_name 밑에 있는 파일 전부
3. `git add .` , `git add (파일 이름)` 을 통해 `stage`을 시킴

4. `git commit -m "(커밋 메시지)` 을 통해 `commit` 함과 동시에 어떤 부분을 수정했는지 적음

5. `git push origin (브랜치 이름)` 을 통해 Github에 `push` 함
<br> 이 때, `origin`은 원격 레포의 URL을 담고있는 키워드로 매번 레포 주소를 입력하기엔 힘드니 `origin`을 이용하는게 더 좋음

### 현재 파일 상태 확인
`git status`로 현재 내 파일 상태를 확인할 수 있다.

### branch
브랜치는 서로에게 영향을 끼치지 않돋록 작업 공간을 분리하는 것이다.
`branch`는 `git branch (브랜치 이름)` 로 생성하고 생성한 브랜치로 이동하기 위해서는 `git switch (브랜치 이름)` 을 하면 된다. <br>
**주의! `checkout`을 그 전까지는 사용하였지만, `checkout`의 담당 역할이 과도하여서 <br> 브랜치를 이동시키는 `switch`와 파일의 수정 내용을 복원하는 `restore`로 명령어를 나누었다.**

### merge
`git merge (병합할 브랜치)` 로 한다. 현재 브랜치에서 다른 브랜치의 변경사항을 현재 브랜치에 적용시키고 싶을 때 사용한다. <br>
**주의! 협업시에는 충돌의 위험이 있기 때문에 `merge` 명령을 사용하여 병합하는 경우는 없음**

### Pull Request
그런 상황에 대해서 사용하는 것이 `pull request`이다. 이는 메인 브랜치에 Pull을 받아줄 것을 **요청**하는 것이다.

### 커밋 기록
커밋 된 기록을 확인하기 위해서는 `git log` 를 사용하면 확인 가능하다/

### HEAD
`HEAD`는 현재 브랜치의 최신 커밋을 참조하는 값으로, 현재 내가 위치하고 있는 브랜치의 최신 커밋을 포인터로 가르킨다.
`main` 브랜치에서 A라는 커밋까지 진행하고, `main`에서 `tardy` 브랜치을 만들어 B라는 커밋을 진행하면 `main -> A`, `tardy -> B`를 가르킨다고 볼 수 있다.

### Issue
팀원들과 프로젝트의 작업 진행 현황과 기능 구현, 버그 수정, 리팩토링등을 공유하기 위해 `Issue`라는 것을 생성한다.
`Issue`에는 `이슈 제목`, `feature`, `이슈 내용`, `Assigness`, `Labels`, `Project`, `Milestone`, `Development`가 있다.
