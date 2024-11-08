Rebirth 프로젝트를 관리하기 위한 team practice를 설명하는 페이지입니다.

## Git Practices

### Branch Convention
#### Branch Flow
- `main`: Sprint 마다 전체 팀원의 코드 리뷰 후에 PR 병합. 직접 push 제한
- `dev` : Sprint 과정에서 구현할 기능들에 대한 브랜치는 이 브랜치로 병합됨. PM의 코드 리뷰 후에 PR 병합. 직접 push 제한
- `<type>/<name>`: 특정 기능 구현을 위한 브랜치. `dev`에서 생성

모든 팀원은 `dev`에서 아래 naming convention에 맞게 브랜치를 생성하여 작업 후 `dev`로 합치는 pull request를 생성합니다. PM은 해당 PR을 리뷰한 후 병합합니다. 각 sprint가 끝나면 `dev`를 `main`에 병합하는 PR을 생성하고, 모든 팀원들의 코드 리뷰를 거쳐 병합을 완료합니다.

#### Branch Naming Convention
브랜치의 구분을 쉽게 하기 위해 브랜치의 카테고리를 prefix로 설정합니다.

- `feat/<feat-name>`: feature branch. 새로운 기능 구현
- `asset/<asset-name>`: asset branch. 새로운 에셋 구현
- `fix/<feat-name>`: 기존에 있는 feature의 버그를 수정
- `refactor/<feat-name>`: 기존에 있는 feature를 리팩토링
- 이 외에도 `docs/...`, `proj/...` 등 prefix의 종류에는 제한을 두지 않습니다.

### Pull Request, Commit Convention
[Pull request](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/main/.github/pull_request_template.md)와 [commit](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/main/.gitmessage.txt)을 위한 template을 따릅니다. [템플릿 적용 가이드](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Git-commit-template-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)를 참고하여 commit template을 설정합니다. 

## Unity Project
- Git Repository 관리를 용이하게 하기 위해 Unity Project 디렉토리를 git repository 내의 subdirectory로 관리한합니다 (`Rebirth`) 
- `./Rebirth/Assets`에 `OOO Assets` 형태로 에셋들을 분리합니다. `./Rebirth/Assets/Scenes`에 scene 별로 분리합니다. `./Rebirth/Assets/Prefabs`에 prefabs 별로 분리합니다. 
- Conflict 방지를 위해서 다른 팀원이 동일한 scene, prefab을 수정하지 않습니다. 다른 팀원의 에셋을 수정해야할 경우, 원본 파일은 그대로 두고 복사해서 복사본을 수정합니다. 해당 에셋에 대한 병합은 마지막에 한 번만 진행합니다.

## Code
[Pre-commit Git Hook](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Git-Hooks)으로 format 통일

## Test

## Team Communication
- sprint meeting, scrum
- github issue