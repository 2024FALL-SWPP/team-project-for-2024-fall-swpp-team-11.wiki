`.gitignore`가 변경되었다거나 하는 이유로, 이미 remote repository에 올라간 파일을 삭제해야하는 일이 생길 수 있다. 이때 `git rm`에 `--cached` 옵션을 사용하여 해결할 수 있다.

```
git rm <file-name> # remote와 local repo에 있는 파일 모두 삭제
git rm --cached <file-name> # remote repo에 있는 파일 삭제. local에는 남겨둠
```

file name을 쓰기 귀찮다면 그냥 아래꺼 고고

```
git rm -r --cached . # 원격 레포에 있는 모든걸 일단 삭제
git add . # local에 있는 모든 걸 staged 상태로 만듦. 이때 바뀐 .gitignore에 의해 불필요한건 빠지게 됨
git commit # commit
git push
```

[참고](https://velog.io/@yoogail/GitHub%EC%97%90-%EC%9D%B4%EB%AF%B8-%EC%98%AC%EB%A6%B0-%ED%8C%8C%EC%9D%BC-history%EC%97%90%EC%84%9C-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0)