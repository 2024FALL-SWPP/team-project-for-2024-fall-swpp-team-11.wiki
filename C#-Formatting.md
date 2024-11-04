# C# Formatting

<p align="right">작성자: 박정훈</p>

팀원들 간의 code convention을 통일하기 위해서 .NET sdk를 이용. commit 시도 시, pre-commit hook을 동작시켜 code convention에 맞게 작성하였는지 검사, 맞지 않는 부분은 수정

## 1. dotnet 설치

[.NET sdk 설치 링크](https://dotnet.microsoft.com/en-us/download/dotnet)를 통해 .NET 설치. 아래 명령어에 version이 잘 나오면 됨

```
dotnet --version
8.0.402 # 작성자 기준
```

## 2. dotnet-format 설치
```
dotnet tool install -g dotnet-format
```

## 3. 