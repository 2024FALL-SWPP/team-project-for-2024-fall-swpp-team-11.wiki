## Git commit template 적용하기

프로젝트 내에 `.gitmessage.txt` 파일이 있다면 git commit template을 적용할 수 있다. `commit.template` 안에 `.gitmessage.txt`를 적용해주면 됨

```
git config --local commit.template .gitmessage.txt
```

## vi 기초

1. 입력 모드 진입: `I` 입력. 이제 키보드 입력할 수 있음 (터미널 아랫줄에 `--INSERT--`라고 나옴)
2. 작성 (요즘 vi는 방향키, 엔터 모두 지원)
3. 입력 모드 종료: `esc` 입력
4. 저장 `:wq`입력. 터미널 아랫줄에 `:wq`가 적히는 것을 볼 수 있음. 엔터로 저장