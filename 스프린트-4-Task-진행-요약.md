# Team 11 스프린트 4 Task 진행 요약

## 1. Development Log
[스프린트 4 개발 로그](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-4-Dev-Log)에서 팀원들의 개발 내역을 확인할 수 있습니다. [자동화 툴](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/tree/dev/docs/dev_log)을 개발하여 로깅 작업을 자동화하였습니다. 

1. Slack App + Slack API를 이용하여 [슬랙 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1733243809654929)에서 댓글 fetch
2. OpenAI API를 이용하여 각 댓글을 json 형태로 파싱, 첨부파일 분리
3. Google Drive API를 이용하여 [Drive](https://drive.google.com/drive/folders/1IG4yuj8V-0dAMBNSDUL0CatDPTtihuQE?usp=sharing)에 업로드
4. Github API를 이용하여 [스프린트 4 개발 로그 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-4-Dev-Log)에 업로드

<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/88c75baa-2f52-419c-a58f-5f43e9088e40"> <br>
<caption><strong>Sprint 4 Development Log (일부 발췌)</strong></caption>
</div><br>

## 2. Commit & PR Log
### 2024/12/10
- 이상한 묘약 아이템 관련된 아이템들의 의존성 구현 (사용 시 아이템 파괴) (task 77, 81 / [7a8fc11](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/139/commits/7a8fc11e9e68e6a0fd6bf9dd1e44d9790b8d5bbc))

### 2024/12/11
- 게임 설정창 구현, 미로 포탈 구현 (task 76, 80 / [2d06025](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/137/commits/2d06025bb87444d6965956c9d0021eb296150ffe))

### 2024/12/12
- 게임 설정창 추가 구현 (task 76 / [#140](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/140))

### 2024/12/14
- Quest 및 NPC 저장 복원 기능 구현 (task 79 / [1c344ab](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/142/commits/1c344ab9cf4f53748969e5358e42b517f3ded7b9))
- 신분증 아이템 에셋 리팩토링 ([27ddb56](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/143/commits/27ddb562ee4a4beabfda2fab55f76cad9c81550a))
- 엔딩 씬 기획 및 구현 (task 78 / [387b972](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/145/commits/387b972bd333b73afed2e3a00dd9c387563ec914))
- PR 리뷰 (task 76, 77, 79, 80, 81 / [#140](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/140), [#139](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/139), [#137](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/137), [#142](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/142), [#143](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/143))


### 2024/12/15
- 카메라 시점 개선 (task 97 / [784608e](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/144/commits/784608e6466c71e936970d2c8787dd1aa753dc77), [#144](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/144))
- 게임 조작 방법 창 구현 (task 89 / [896b68a](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/146/commits/896b68aa0658e1c29bda03998da9b998e40f2887), [#146](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/146))
- 시점 전환 시 사용되는 앵커 추가 구현 (task 91 / [c269f6e](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/149/commits/c269f6e1de6d2938edd2688770511e1722046b72), [#149](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/149))
- 대화 타이핑 애니메이션 개선 (task 95 / [ef435d9](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/150/commits/ef435d9c0569237e2940c7ab9fbca82d065431bc), [#150](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/150))
- 씬 탈출 방지 (task 96 / [713efee](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/153/commits/713efee2bcb4b0c11a09672c93b858d10f541f49), [#153](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/153))
- 에셋 한글화 (task 94 / [c5849d0](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/154/commits/c5849d09ccb96b628180d823e1de5569d851e846), [#154](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/154))
- ESC 바인딩 및 상호작용 범위 수정 (task 93, 99 / [ac247ba](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/155/commits/ac247ba99f2fdee260ba1953e5cd6041831b1db9), [#155](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/155))
- 튜토리얼 구현 (task 88 / [a49cc51](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/158/commits/a49cc51bdc10ddd1fe54ac6920ce77dffec7a032), [#158](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/158))
- 메이저 버그 1차 수정 (task 105 / [f2ab075](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/159/commits/f2ab0753f31480abdb1bfe732fc78171e47daa3b), [#159](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/159))

### 2024/12/16
- 아이템 설명 추가 (task 94 / [4def2a3](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/162/commits/4def2a3745fda55edbe0158394882b4e101dede9), [#162](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/162))
- 2D outline 구현 (task 104 / [e051ce5](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/164/commits/e051ce5502d846c6ce1afb32e03efab0761df35e), [#164](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/164))
- UI 개선 (task 101 / [0a06ec6](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/165/commits/0a06ec608b073ca488da79f5d481dfbd2fff05c1), [#165](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/165))
- 버그 2차 수정 (task 105 / [075d20d](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171/commits/075d20db4dc8cdc43c151f715807f09e20189646) - [2ad0cc2](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171/commits/2ad0cc22c99baeffce6407364f93ff0e3241510e), [#171](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171))

### 2024/12/17 - 2024/12/18
- BGM 추가 (task 86 / [69e5bd9](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/167/commits/69e5bd94531ba8e40877ed1fb5e3f6dae66f8764), [#167](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/167))
- 재화벌이 로직 추가 (task 103 / [4557b1b](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/168/commits/4557b1b1fc2eee3fb14f954caeb8be186c07d990), [#168](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/168))
- UI 재개선 (task 101 / [ee4b089](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/169/commits/ee4b089032e7347ac56ef126b01a6e941bee7458), [#169](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/169))
- 버그 3차 수정 (task 105 / [3242fc0](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171/commits/3242fc0c4d5a045769376fcfb4178f72f3dd637d) - [cbe5e95](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171/commits/cbe5e956d29da3db2d7436528648a301d1263fe6), [#171](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171))
  - `fix/everything-3` 추가 수정 ([f504c02](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/170/commits/f504c02785e8e5a777fdcaf7fa8338143a01c0ad) - [cbe5e95](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/170/commits/cbe5e956d29da3db2d7436528648a301d1263fe6), [#170](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/170))
  - `fix/everything-3`을 `fix/everything-2`로 머지 ([5e1cf49](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171/commits/5e1cf494aef5e70cf52c3e2f18684975b4a60ec8), [#171](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/171))
  - 최종적으로 `dev`로 머지 ([#170](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/170))
- Sprint 4 PR to `main` ([#172](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/172))


## 3. Project Metrics

### 3.1. Burndown Chart
스프린트 4의 번다운 차트입니다. (*기존에 주어진 번다운 차트는 스프린트 별로 계산하기에, 스프린트 4 기간 내의 번다운 차트를 다시 작성하였습니다. [Sheet 참고](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?pli=1&gid=1533464390#gid=1533464390)*)
<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/be9062ef-eb25-4d7e-88ce-55ae85a0ae2a"> <br>
<caption><strong>Sprint 4 Burndown Chart</strong></caption>
</div><br>

<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/6bf3186e-f2d1-43b2-8f56-28580c9dc828"> <br>
<caption><strong>Sprint Burndown Chart (Per-sprint)</strong></caption>
</div><br>

### 3.2. Metrics
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/edd08612-afd9-4f6b-9452-1bdd549ea7f7"> <br>
<caption><strong>Sprint 4 Metrics</strong></caption>
</div><br>

#### Task Metric
스프린트 4의 task metric은 약 0.9로, 완료하지 못한 백로그에는 앵커 추가(91), 용사 에셋 리팩토링(102), 그리고 최종 문서 작성(109)이 포함되어 있습니다. 기말고사 기간 등 시간적 한계로 인해 완료하지 못한 task가 스프린트 3에 비해 늘어난 것을 확인할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/cb3f9787-c123-4d43-ae30-37e4217d6f1d"> <br>
<caption><strong>Sprint 4 TM</strong></caption>
</div><br>

#### Average PPHM
평균 pair programming hours는 스프린트 4 기준 0.42입니다. 예상한 페어 프로그래밍 시간보다 실제 페어 프로그래밍 시간이 2배 이상 많은 것을 확인할 수 있습니다. 이는 스프린트 후반부에 모든 팀원이 모여서 개발을 진행했기 때문입니다. 특히 버그 수정 과정에서의 효율을 높이고자, 오랜 기간 페어 프로그래밍을 진행하였습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/e4fcc6f2-7d36-4b57-9267-ab5f9767f219"> <br>
<caption><strong>Sprint 4 Average PPHM</strong></caption>
</div><br>

#### Load Factor
스프린트 4의 load factor는 0.67입니다. 백로그 완료를 위해 계획한 시간보다 50% 가량 추가로 소모한 것을 확인할 수 있습니다. 이는 테스트와 버그 수정이 계획했던 것보다 오래 걸렸기 때문이라고 분석할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/db1bbd33-0c07-479f-bd91-84bea8a07106"> <br>
<caption><strong>Sprint 4 Load Factor</strong></caption>
</div><br>

#### Hours Per Member
스프린트 4까지 포함한 hours per member입니다. PM인 박정훈, 에셋을 담당한 안성희는 non-programming hours가 상대적으로 높고, 다른 팀원은 programming hours가 높은 것을 확인할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/48fa9ac4-b1ea-4529-b9eb-9fb2374e307f"> <br>
<caption><strong>Sprint 4 Hours Per Member</strong></caption>
</div><br>