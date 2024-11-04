# Branch 생성 및 작업
<p align="right"> 작성자: 박정훈 </p>

### 1. Sync Upstream
`origin` 레포는 개개인의 작업만 담겨있기에, 그 사이에 `upstream`에는 다른 팀원들이 작업한 내용이 반영되었을 수 있음. 브랜치를 새로 만들기 전에는 `Sync fork`를 눌러 레포가 최신 상태임을 확인하여야 함. 이때 **`dev` branch가 up-to-date인 상태가 되도록 sync**
<p align="center">
<img src="https://github.com/user-attachments/assets/b05b8b63-7b37-4035-977d-62be589291ab">

</p>

### 2. Pull origin `dev`
`origin`에서 `upstream`과 sync된 내용(다른 팀원들의 작업 내용)을 내가 작업할 로컬 환경에도 가져와야 함
```
git checkout dev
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