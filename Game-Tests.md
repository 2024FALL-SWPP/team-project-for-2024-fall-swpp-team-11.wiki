# Game Tests
Team 11의 Rebirth 프로젝트에 적용한 테스트에 대하여 설명합니다.

## 1. 테스트 계획
프로젝트 기간 동안 테스트 시스템이 궁극적으로 수행해야 할 테스트를 설명합니다

### 1.1. 테스트 목적
- 구현된 기능이 요구사항에 부합하는지 확인합니다.
- 통합된 시스템이 예상대로 동작하는지 확인합니다.
- 코드 변경 사항이 기존 기능에 미치는 영향을 최소하하기 위한 회귀 테스트 수행합니다.

### 1.2. 테스트 범위
- **단위 테스트**: 인벤토리, 퀘스트, 대화 등 시스템 단위로 테스트를 수행합니다.
- **통합 테스트**: 시스템 간의 상호작용을 고려한 테스트를 수행합니다.
- **E2E 테스트**: 게임 시나리오대로 전체를 플레이하면서, 각 모듈의 정상 동작을 확인합니다.

### 1.3. 테스트 종류
- **기능 테스트**: 각 백로그의 요구 사항을 충족하는지 확인합니다.
- **회귀 테스트**: 추가된 기능을 위한 코드가 기존 기능에 영향을 주지 않는 지 확인합니다
- **UI 테스트**: UI 요소들이 일관성 있게 노출되는지 확인합니다.

각 PR마다 세 종류의 테스트를 모두 수행하면서, 새로 구현된 기능이 정상 작동하면서도 기존 기능을 해치지 않는지 검증합니다.

## 2. 스프린트 별 테스트
### 스프린트 3
스프린트 3에서는 CI가 갖추어져 있지 않아, 모든 PR마다 전체 단위 테스트, 통합 테스트 케이스를 적용하여 정상 작동 여부를 확인하지 못하였습니다. 따라서, 각 PR에 대해서는 기능 테스트를 진행하고, 간단한 회귀 테스트를 수동으로 진행하였습니다. 그리고 스프린트 3 마감 직전에 `dev` 브랜치의 작업 내용을 대상으로 단위 테스트, 통합 테스트를 모든 팀원이 진행하여 정상 작동 여부를 확인하였습니다.
### 스프린트 4
스프린트 일정이 촉박하여 모든 PR에 대해 회귀 테스트를 진행하지 못하였습니다. PR 단위로는 유닛 테스트만 진행하고, E2E 테스트를 스프린트 후반에 지속적으로 수행하면서 메이저/마이너 버그를 수정하였습니다.

## 3. 테스트 개선 사항
### E2E 테스트 내 분리
저희 게임이 RPG 장르라는 특징을 지녔기 때문에, E2E 테스트를 하더라도 모든 스토리를 전부 수행하기 어려운 점이 있었습니다. 따라서, 게임 스토리의 처음부터 끝까지 플레이하는 happy path에 대한 테스트, 게임 플레이 내 엣지 케이스를 확인하는 테스트 등으로 구분하여 수행하였습니다.


## 4. PR 별 테스트 기록

### #85. Secret Passage ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/85))
**1차 기능 테스트 실패**
- 테스트 항목: 2D / 3D 미로 씬 정상 작동 여부
- 결과: 미로는 정상 작동하지만, 3D 미로 완료 결과인 book item을 습득한 후 인벤토리를 확인하면, 툴팁이 나오지 않음

**2차 기능 테스트 성공**
- `Event System`을 추가하여 해결 후, 기능 테스트 성공

### #86. 3D Craft Item ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/86))
**기능 테스트 성공**
- 3D 마법진에서 올바른 레시피에 대한 조합 성공 확인
- 3D 마법진에서 올바르지 않은 레시피에 대한 조합 실패 확인

### #98. Multidimension Inventory ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/98))
**1차 기능 테스트 실패**
- 인벤토리를 닫고 다시 열 때 마우스 포인터 초기화
- 2D 씬에서 아이템 습득 후, 3D 전환 후 다시 2D 씬으로 가면 아이템 재생성
- 인벤토리 창을 켠 채로 시점 전환 시, 마우스 포인터는 존재하지만 인벤토리 클릭이 되지 않는 버그 존재
- Outline 오류 발생

**2차 기능 테스트 & 회귀 테스트 성공**
- 기존처럼 마우스 포인터 원래 위치로 복원
- 씬 전환 간의 아이템 유지는 save & load system에서 구현해야 하는 사항
- Mesh outline 관련 오류 해결

### #100. Flower Garden in Village ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/100))
**기능 테스트 성공**
- Village 3D 씬에 배치된 꽃 아이템 습득 확인

### #102. Readable Book 3D ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/102))
**기능 테스트 성공**
- Library 3D에 배치된 읽기 가능한 책들에 대한 동작 확인 완료
- UI 크기가 개발 환경마다 상이한 문제 존재. 추후 리팩토링 진행 예정

### #104. Health Money status ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/104))
**1차 기능 테스트 실패**
- 씬 전환 시, 새로운 canvas로 넘어가게 되어 UI 초기화

**2차 기능 테스트 ~~성공~~ 실패**
- ~~2D/3D 차원에 맞는 UI 노출, character status를 UI가 적절히 반영~~
- 차원 변환 과정에서 바뀐 status value가 UI에 반영되지 않는 문제 발생

**3차 기능 테스트 성공** 
- [PR#106](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/106)에서 버그 해결
- 차원 변환을 UI가 반영하는 것 확인 완료

### #109. 2D Craft Item ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/109))
**기능 테스트 성공**
- 2D 마법진에서 올바른 레시피에 대한 조합 성공 확인
- 2D 마법진에서 올바르지 않은 레시피에 대한 조합 실패 확인

### #112. Save & Load ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/112))
**기능 테스트 성공**
1. Scene 전환
- 인벤토리 데이터 유지
- 캐릭터 status 유지
- scene data 유지
2. 시점 전환
- 인벤토리 데이터 유지
- 캐릭터 status 유지
- scene data 유지
3. 게임 종료 후 재시작
- 인벤토리 데이터 유지
- 캐릭터 status 유지
- scene data 유지

### #118. NPC Dialogue ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/118))
**내용이 방대하여 별도 테스트 진행 예정**

### #125. Refactor Inventory ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/125))

**회귀 및 기능 테스트 성공**
- 아이템 우클릭으로 사용 기능 확인 완료
- 인벤토리 정렬 및 swap 확인 완료
- save manager가 enabled된 상태로 묘약 사용 시, 시점 변환 능력이 유지되는 것 확인 완료

### #126. Input System Migration ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/126))

**회귀 테스트 성공**
- 기존 input API가 담당하던 움직임 및 시점 변환 작동 확인 완료
- Action callback 작동 확인 완료

### #127. Main Menu ([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/127))

**기능 테스트 성공**
- Main Menu 씬에서 각 버튼 클릭 후 작동 확인 완료
- ESC 버튼 바인딩 확인 완료

### #130 - #172
기능 테스트만 진행하고, E2E 테스트를 지속적으로 수행
#### 버그 수정 브랜치
- [`fix/everything-2`](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171)
- [`fix/everything-3`](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/170)

## 5. 전체 테스트 기록
`dev` branch에 대한 전체 테스트 기록은 [Test Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)에서 확인할 수 있습니다.

한편, 모든 테스트는 영상으로 촬영하였으며, 영상은 [Slack Test 스레드](https://2024fallswppimo.slack.com/archives/C07J19NHCGP/p1733152182267369)에서 확인할 수 있습니다.

### Character
캐릭터 움직임, 상태창, 관련 사운드 시스템에 대한 유닛 및 통합 테스트를 완료하였습니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/1cb5a8e9-9d72-4305-8b69-87dd67695643"> <br>
<caption><strong>Character Test</strong></caption>
</div><br>

### Craft
2D/3D 마법진을 이용한 아이템 조합 관련 유닛, 통합 테스트를 완료하였습니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/27f26b26-7e33-430d-a513-b698018cf5cc"> <br>
<caption><strong>Craft Test</strong></caption>
</div><br>

### Dialogue, NPC
NPC 대화에 대한 유닛 테스트를 완료하였습니다. 퀘스트와의 통합 테스트 및 실제 퀘스트 컨텐츠 E2E 테스트는 스프린트 4에서 진행할 예정입니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/c2eabfa8-c78b-4ef4-9999-773fffeac6f2"> <br>
<caption><strong>Dialogue, NPC Test</strong></caption>
</div><br>

### Quest
Quest 시스템에 대한 유닛 테스트를 완료하였습니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/6116520c-7b8e-49f5-a3d6-a6974b00f42f"> <br>
<caption><strong>Quest Test</strong></caption>
</div><br>

### Scene Transition
포탈을 이용한 씬 이동에 대한 유닛 테스트를 완료하였습니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/a8ecff4f-9dc2-4cc1-a06b-ab8f4c972800"> <br>
<caption><strong>Scene Transition Test</strong></caption>
</div><br>

### Inventory
인벤토리 시스템에 대한 유닛 테스트를 완료하였습니다. 양이 많아 일부만 발췌하였습니다. [Test Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing) 참고 바랍니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/41070f7a-22d8-4f82-bbdf-18979f17c3f6"> <br>
<caption><strong>Inventory Test</strong></caption>
</div><br>

### Main Menu
메인 메뉴에 대한 유닛 테스트 및 저장 복원 시스템과의 통합 테스트를 완료하였습니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/6bd3e9d2-a94d-4b0d-ad11-04bf5622593a"> <br>
<caption><strong>Main Menu Test</strong></caption>
</div><br>

### Save & Load
저장 복원 시스템에 대한 유닛 테스트를 완료하였습니다. 해당 시스템과 다른 시스템의 통합 테스트는 스프린트 4에서 본격적으로 진행할 예정입니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/7d95cdec-e900-4708-8afa-d1d8e979291e"> <br>
<caption><strong>Save & Load Test</strong></caption>
</div><br>

### Store
상점 시스템에 대한 유닛 테스트, 인벤토리 및 게임 상태와의 통합 테스트를 완료하였습니다.
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/eaf449f6-d178-444c-90e1-55b7d4eb3f81"> <br>
<caption><strong>Store Test</strong></caption>
</div><br>

