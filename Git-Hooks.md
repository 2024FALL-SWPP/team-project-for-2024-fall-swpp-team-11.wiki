## Pre-commit Formatter

1. dotnet 설치
[.NET 설치 링크](https://dotnet.microsoft.com/ko-kr/download)

아래 명령어에서 version이 잘 나오면 성공
```
dotnet --version
8.0.402 # 작성자 기준
```

2. dotnet format 설치
```
dotnet tool install -g dotnet-format
```

3. install pre commit hook
전부 설정해두었습니다. Unity Editor로 프로젝트 한번만 여시면 됩니다. (최초 한 번만 열어도 ok)

4. add & commit
pre-commit hook이 동작하면 성공

<p align="center">
<img src="https://github.com/user-attachments/assets/a445e6e5-9fe4-4733-af18-2b7b48c9f193">
</p>