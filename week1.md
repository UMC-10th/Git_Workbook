# Git 정리 노트

## 1. Git의 본질

Git은 단순한 파일 저장 시스템이 아니라 **변경 기록(version history)을 관리하는 시스템**이다.  
파일 자체를 계속 덮어쓰며 저장하는 방식이 아니라 특정 시점의 **스냅샷(snapshot)** 을 저장한다.

일반적인 파일 버전 관리 방식


report_v1
report_v2
report_final
report_final_real


Git 방식


report
├ commit1
├ commit2
└ commit3


각 commit은 해당 시점의 **프로젝트 전체 상태(snapshot)** 를 나타낸다.

---

## 2. Commit 내부 구조

Git의 commit 객체는 다음과 같은 정보를 포함한다.


commit
├ tree (파일 구조 정보)
├ parent commit (이전 commit)
├ author
├ commit message


이 구조 때문에 Git history는 단순한 선형 구조가 아니라 **DAG(Directed Acyclic Graph)** 형태가 된다.

---

## 3. Git 작업 영역 구조

Git은 작업 공간을 3단계로 나누어 관리한다.


Working Directory
↓
Staging Area
↓
Local Repository


### Working Directory

현재 작업 중인 실제 파일들이 존재하는 공간.

파일 상태


unmodified
modified


---

### Staging Area

커밋에 포함할 파일을 선택하는 영역.


git add 파일명


의미


modified → staged


예시


A.txt 수정
B.txt 수정
C.txt 수정


A만 커밋하고 싶다면


git add A.txt


---

### Local Repository

커밋이 실제로 저장되는 영역.


git commit -m "message"


실제 저장 위치


.git/
├ objects
├ refs
└ HEAD


---

## 4. Remote Repository

GitHub 같은 원격 저장소는 **로컬 저장소를 공유하기 위한 서버 역할**을 한다.

구조


Local Repository ←→ Remote Repository


대표적인 작업 흐름


clone
add
commit
push


예시


git add .
git commit -m "login 기능 추가"
git push origin main


---

## 5. Branch 개념

브랜치는 **독립적인 개발 흐름(line)** 을 만들기 위한 기능이다.

하지만 내부적으로는 단순하다.


branch = 특정 commit을 가리키는 포인터(pointer)


예시


A --- B --- C (main)

D --- E (feature)


포인터 구조


main → C
feature → E


그래서 브랜치 생성은 매우 가볍다.


git branch feature


실제로는 **commit을 하나 더 복사하는 것이 아니라 pointer 하나 추가하는 것**이다.

---

## 6. HEAD

HEAD는 현재 작업 중인 위치를 가리키는 포인터다.

예시


HEAD → main → commit C


브랜치를 이동하면


HEAD → feature → commit E


즉 HEAD는 **현재 체크아웃된 브랜치의 최신 commit을 가리킨다.**

---

## 7. 기본 Git Workflow

협업 환경에서 일반적인 흐름

1. 이슈 생성


Issue #12
로그인 API 구현


2. 브랜치 생성


git switch -c feature/login


3. 작업 후 커밋


git add .
git commit -m "login API 구현"


4. 원격 저장소 push


git push origin feature/login


5. Pull Request 생성


feature/login → main


리뷰 후 merge

---

## 8. 자주 사용하는 Git 명령어

실제 개발에서 자주 사용하는 명령어


git clone
git status
git add
git commit
git push
git pull
git branch
git switch
git merge
git log


대부분의 기본적인 작업은 위 명령어로 처리 가능하다.

---

## 9. 핵심 개념 요약

Git을 이해할 때 중요한 개념


commit = snapshot

branch = commit pointer

HEAD = 현재 작업 위치


Git은 결국 **파일 관리 시스템이 아니라 commit graph 관리 시스템**이다.
