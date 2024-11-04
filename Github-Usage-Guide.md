# Github Usage Guide
<p align="right">작성자: 박정훈</p>

## Fork Repository
여러 레포 정책이나 권한 제한이 있는 SWPP의 레포지토리 대신, 해당 레포를 fork하여 개인 레포에서 작업하면 보다 더 유연하게 작업할 수 있음
- remote `upstream`: SWPP의 원래 레포
- remote `origin`: SWPP의 레포를 fork한 개인 계정의 레포
Github의 `upstream` 레포에서 `fork`를 눌러 개인 계정으로 가져올 수 있음
<p align="center">
<img width="665" alt="image" src="https://github.com/user-attachments/assets/cdbabe03-9894-4709-aac9-81a40191d4eb">
</p>
개인 레포에서 작업 후, 완료된 작업은 `upstream` 레포에 pull request를 업로드하여 contribute 가능

## Clone Repository
개인 레포 (`origin`)을 local로 clone
```
git clone <repo-url>
```

## Branch 생성 및 작업
### 1. Sync Upstream
`origin` 레포는 개개인의 작업만 담겨있기에, 그 사이에 `upstream`에는 다른 팀원들이 작업한 내용이 반영되었을 수 있음. 브랜치를 새로 만들기 전에는 `Sync fork`를 눌러 레포가 최신 상태임을 확인하여야 함
<p align="center">
<img width="465" alt="image" src="https://github.com/user-attachments/assets/005a41c9-70cf-4131-84cb-e29984067faa">
</p>

### 2. Pull origin `dev`
`origin`에서 `upstream`과 sync된 내용(다른 팀원들의 작업 내용)을 내가 작업할 로컬 환경에도 가져와야 함
```
git branch dev
git pull
```
처음 `git pull`을 입력하면 git은 내 local branch가 remote `origin`의 어느 branch와 연결되어있는지 모르기 때문에 pull이 실패할 수 있음(이름이 같아도 안됨). 아래 명령어를 먼저 실행하여 로컬 브랜치와 원격 브랜치를 연결
```
git branch --set-upstream-to=origin/<remote-branch> <local-branch>
(ex) git branch --set-upstream-to=origin/dev dev
```

>**`main`을 pull하지 않는 이유?** 해도 OK. 하지만 실제 branch는 `dev` branch에서 생성할 것이기 때문에, `dev`는 무조건 pull 해줘야 함

### 3. Create branch
**현재 branch가 `dev`인지 확인**
```
git branch # dev라고 나와야 함
```

branch 생성
```
git checkout -b feat/<feat-name>
git branch # 방금 만든 feat/<feat-name>으로 나와야 함
```

해당 branch에서 작업하면 됨

### 4. Add and Commit
Commit은 자주 남길수록 좋음. 나중에 대참사가 일어났을 때 돌아갈 퇴로가 되니 습관화할 필요가 있음
```
git add . # directory는 지정할 수 있음 .는 현재 pwd 기준 전부를 확인하여 바뀐 file들을 add
git commit -m <commit-msg>
```
만약 git hooks 등으로 linter 등이 설치되어 있다면, code convention이 안맞는다거나 기타 team practice를 위반하는 내용이 있으면 commit이 안될 수 있음. 해당 내용 확인하여 수정 후 다시 commit

### 5. Push
작업이 끝난 `feat/<feat-name>` branch에서 push 진행 (`origin`으로 push)
```
git push
```
마찬가지로, 한번도 `origin`의 branch와 연결한 적이 없다면, 관련 에러 메세지가 뜰 수 있음. 아래 명령어로 연결해주면 됨.
```
git branch --set-upstream-to=origin/<remote-branch> <local-branch>
```
마찬가지로 만약 git hooks이 설치되어 있고, 기타 team practice를 위반하는 내용이 있으면 push가 안될 수 있음. 해당 내용을 수정하는 commit을 다시 작성하여 push.

## Pull Request
push 후에 개인 레포나 SWPP 레포에 들어가면 보통 compare & pull request라는 버튼이 나타날 것. 해당 버튼을 눌러 **본인이 작업한 branch(`compare: feat/<feat-name>`)에서 `base: dev`로 merge하는** pull request를 생성(개인 레포가 아닌, SWPP의 `dev`에 merge하는 PR)
<p align="center">

<img alt="image" src="https://github.com/user-attachments/assets/51ad9401-b78d-4b71-be84-46b4da617236">

</p>

Reviewer에는 PM을 지정
<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/1fe7d752-8966-4b24-b248-40fcba320419">
</p>