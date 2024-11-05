PR을 날린 개발자가 `origin: feat-branch -> upstream: dev`로 PR을 날린 것이 아닌, **`origin: feat-branch -> upstream: feat-branch`로 먼저 날려서 merge한 후 `upstream: feat-branch -> upstream: dev`로 PR을 날린 경우**에는 `upstream` 레포지토리에 해당 feature branch가 존재하기 때문에, PR merge 전에 해당 브랜치를 clone해서 확인해볼 수 있다.

<p align="center">
<img width="300" src="https://github.com/user-attachments/assets/62cd5481-bbf3-493b-9662-56a04beb9739"> <br>
SWPP 레포에도 존재하는 feature branch
</p>

### 1. git clone (SWPP repo)
```
git clone https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11.git
```

### 2. fetch all, checkout branch
```
git fetch -a
git checkout -b <feat-branch-name>
```

### 3. pull
```
git pull origin <feat-branch-name>
```
**지금은 fork된 개인 레포를 통해서 clone해온 것이 아닌, SWPP 레포를 직접 clone했기에, origin이 SWPP repo이다**

>**Trouble shooting:** 만약 안된다면, `main`에서 feat-branch를 생성해서 그랬을 수 있다. 아래처럼 main->dev->feat-branch 순서로 생성해볼 것 <br>
```
git fetch -a
git branch # main인 상태
git checkout -b dev # dev로 변경
git pull origin dev # origin dev에 있는 내용 pull
git checkout -b <feat-branch-name> # feat branch 생성
git pull origin <feat-branch-name> # origin feat에 있는 내용 pull
```

### 4. Review
이제 PR에 올라온 변경사항이 로컬에 들어왔다. Unity Editor를 열어 동작 확인
