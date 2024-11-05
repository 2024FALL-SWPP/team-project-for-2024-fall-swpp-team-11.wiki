프로젝트 내에 `.gitmessage.txt` 파일이 있다면 git commit template을 적용할 수 있다. `commit.template` 안에 `.gitmessage.txt`를 적용해주면 됨

```
git config --local commit.template .gitmessage.txt
```