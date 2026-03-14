Git 워크북 1주차 정리
===================

요시
----


* Git이란?
> 파일의 변경 사항을 추적하고 여러 사용자 간 해당 파일들의 작업들을 조율하기 위한 분산버전 관리 시스템 - Division VCS


* Git/Github의 구조
> Working Directory

> Staging Area

> Local Repository

> Remote Repository


* 파일의 상태
> Unmodified

> Modified

> Staged

* Add/Commit/Push

1. Add - Modified된 파일을 add하면 staging area에 등록됨
```
git add .
```
모든 파일을 staged
```
git add (파일 이름)
```
특정 파일을 staged


2. Commit - Staging area에 올라가 있는 파일을 commit하면 Local Repository에 등록됨
```
git commit -m "(커밋 메시지)"
```

3. Push - Local Repository에 있는 파일을 push하면 Remote Repository(Github)에 등록됨
```
git push origin (브랜치 이름)
```

* Github와 로컬 레포 연결하기
> 새로운 레포 생성 후 다음 명령어를 입력하여 연결
```
git clone (레포지토리 주소)
```
* 내 파일 상태 확인하기
```
git status
```
* Branch 란?
> 내가 작업하는 독립적인 영역

> 개발자들이 동시에 작업하지만 서로에게 영향을 끼치지 않도록 처리해주는 것 (보통 기능 단위로 분리)

* Branch 만들기
```
git branch (브랜치 이름)
```

* Branch 전환하기
```
git switch (브랜치 이름)
```

* Branch merge 하기
```
git merge (병합할 브랜치)
```
위 코드이나 병합할 때 충돌위험이 있으므로 merge하지 않음!!!

대신 Pull Request를 사용!

* 커밋 기록 조회하기
```
git log
```

* HEAD란?
> HEAD는 현재 브랜치의 최신 커밋을 참조하는 값

