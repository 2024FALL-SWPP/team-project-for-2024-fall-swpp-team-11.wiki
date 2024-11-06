Rebirth 프로젝트를 관리하기 위한 team practice를 설명하는 페이지입니다.

## Git Practices
branch policy
commit convention

## Unity Project
- Git Repository 관리를 용이하게 하기 위해 Unity Project 디렉토리를 git repository 내의 subdirectory로 관리한다 (`Rebirth`) 
- `./Rebirth/Assets`에 `OOO Assets` 형태로 에셋들을 분리한다. `./Rebirth/Assets/Scenes`에 scene 별로 분리한다. `./Rebirth/Assets/Prefabs`에 prefabs 별로 분리한다. 
- Conflict 방지를 위해서 다른 팀원이 동일한 scene, prefab을 수정하지 않는다. 다른 팀원의 에셋을 수정해야할 경우, 원본 파일은 그대로 두고 복사해서 복사본을 수정한다. 해당 에셋에 대한 병합은 마지막에 한 번만 진행한다.

## Code
coding convention (linting, ...

## Test

## Team Communication