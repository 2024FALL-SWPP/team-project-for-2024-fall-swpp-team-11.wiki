# Team 11 스프린트 3 Task 진행 요약

## 1. Development Log
[스프린트 3 개발 로그](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-3-Dev-Log)에서 팀원들의 개발 내역을 확인할 수 있습니다. [자동화 툴](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/tree/dev/docs/dev_log)을 개발하여 로깅 작업을 자동화하였습니다. 

1. Slack App + Slack API를 이용하여 [슬랙 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1732094891316289)에서 댓글 fetch
2. OpenAI API를 이용하여 각 댓글을 json 형태로 파싱, 첨부파일 분리
3. Google Drive API를 이용하여 [Drive](https://drive.google.com/drive/folders/17X4e57IHfd2EHPFsq60LYXBhLA7PzQO7?usp=sharing)에 업로드
4. Github API를 이용하여 [스프린트 3 개발 로그 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-3-Dev-Log)에 업로드

<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/219cfe45-d11d-400f-aa8a-74fe76bb5455"> <br>
<caption><strong>Sprint 3 Development Log (일부 발췌)</strong></caption>
</div><br>

## 2. Commit & PR Log
### 2023/11/20
- 2D 체력 및 재화 상태 구현 (task 54 / [a0b04d8](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/104/commits/a0b04d8c4182ddfaa23ea5188e8b8db72c1b8afe))

### 2023/11/25
- 3D NPC Dialogue 1차 구현 (task 47-53 / [2440855](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/103/commits/2440855fd0f887727a8bdb4e3ab36cbaca090943))

### 2023/11/26
- 저장 복원 기능 작업 시작 (task 68 / [e2c2dda](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/112/commits/e2c2dda964c5ef153419f2e73b627bbd02a63d55))
- 에셋 문서 베이스라인 작성 (task 61 / [wiki](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Assets))
- 3D 체력 및 재화 상태 구현 (task 54 / [a0b04d8](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/104/commits/a0b04d8c4182ddfaa23ea5188e8b8db72c1b8afe))

### 2023/11/27
- 저장 복원 기능 작업 진행 (task 68 / [a50d5a9](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/112/commits/a50d5a98c0eba08e2f47100d7c90fd057951de17))
- 2D NPC 제작, 비밀통로 맵 배치 (task 45-46 / [f3d4000](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/103/commits/f3d40004c68690ae7e60b678f3387b1d4a2e3271))
- PR 리뷰 (task 59, 60, 37 / [#102](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/102), [#85](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/85))
- Scene 배경음악 및 효과음 작업 시작 (task 66 / [10ad8c0](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/134/commits/10ad8c02fa302d913bc3dee5014b58de7ceb169c))

### 2023/11/28
- 2D 마법진 구현 (task 57 / [85ae902](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/109/commits/85ae902e4486358dbbd50f1b87f98bcaaeffc9aa))
- Scene 배경음악 및 효과음 추가 (task 66 / [6e03cf0](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/134/commits/6e03cf0d5cf2a0d4a5bdbaf138d430a6efcddb60))
- 스프린트 3 계획 회의록 작성 및 PR 리뷰 (task 72 / [#72](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/77))
- 상점 Ui 작업 진행 (task 55 / [3b70960](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/135/commits/3b709606d0896ae5bc61dc3d96734d9645e44cee))

### 2023/11/29
- 아이템 줍기, 퀘스트 효과음 추가 (task 66 / [d0b47ba](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/134/commits/d0b47ba4a8b8eebc3fddd33bc9c48c47caebc1ad))
- Pre-commit 버그 수정 및 PR 리뷰 (task U-18 / [0e52742](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/108/commits/0e5274259bc2c40fd22af53d1c1642472534e99b), [#108](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/108), [#109](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/109))

### 2023/11/30
- Dialogue Manager 리팩토링 및 UI 개선 (task 63, 65 / [09cbb4a](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/118/commits/09cbb4abce9ce5e36220989f4c033e257230e4a2))
- 발걸음 사운드 및 2D 책읽기 기능 추가 (task 66)
- 테스트 구축 및 PR 리뷰 (task 57, 68, 70 / [#109](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/109), [#112](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/112), [#119](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/119))

### 2023/12/01
- 상점 및 인벤토리 저장 기능 구현 (task 55, 56, 74 / [ca3b0d4](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/135/commits/ca3b0d43cd2f6eb23124ff92301d1105c32cf7eb))
- 인벤토리 리팩토링 및 아이템 사용 기능 추가 (task 44 / [e4a053f](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/125/commits/e4a053f32677532bede0e469240f6f8c78d6bb27))
- 던전 열쇠, 신분증, 양피지 기능 및 엔딩 씬 작업 (task 58, 63, 67, 65, 71)
- Quest UI 개선 (task 73 / [60cffe9](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/122/commits/60cffe9854cf263f5f0f8fd60057a469b412233a))

### 2023/12/02
- 스프린트 3 회고 회의
- 메인 메뉴 구현 (task U-21 / [ce0cd6d](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/127/commits/ce0cd6d2aec420acc463021a16bccecae4d3d57e))
- 묘약 해독제 구현 (task 77 / [5973f89](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/128/commits/5973f895caefc32222983ac94ba5ac31b19ad281))
- 엔딩 씬 기초 구현 (task 78 / [fce41c5](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/129/commits/fce41c5ed4544c2280c3a6482e2c3b84c83a4b15))
- 상점 리팩토링 (task 55 / [e08566a](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/135/commits/e08566aa1564ffe95b477dc42e535f9690b4bdec))

## 3. Project Metrics

### 3.1.Burndown Chart
스프린트 3의 번다운 차트입니다. (*기존에 주어진 번다운 차트는 스프린트 별로 계산하기에, 스프린트 3 기간 내의 번다운 차트를 다시 작성하였습니다. [Sheet 참고](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?pli=1&gid=1533464390#gid=1533464390)*)
<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/d3a43a3d-8aed-42d3-acac-70d5f3d5494f"> <br>
<caption><strong>Sprint 3 Burndown Chart</strong></caption>
</div><br>

<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/a160a839-4746-46e6-b7d9-e1c6d98f4e17"> <br>
<caption><strong>Sprint Burndown Chart (Per-sprint)</strong></caption>
</div><br>

### 3.2.Metrics
<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/999aa4e3-2ed9-47f8-b3d0-ed8c74edf7b7"> <br>
<caption><strong>Sprint 3 Metrics</strong></caption>
</div><br>

#### Task Metric
Sprint 3의 task metric은 1.0으로, sprint 1에 비해 overrun하는 경향은 줄었습니다. 하지만 여전히 스프린트 시작 당시 계획한 일들을 성공적으로 완료하고 있음을 확인할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/51d95d18-98ef-476e-9d34-d4f2f4d05b4d"> <br>
<caption><strong>Sprint 3 TM</strong></caption>
</div><br>

#### Average PPHM
평균 pair programming hours metric는 스프린트 3 기준 0.75입니다. 실제 계획한 pair programming hour보다는 살짝 낮은 수치이지만, 0.5와 1.5 범위 내에 있으므로 계획대로 진행되고 있음을 확인할 수 있습니다. Pair programming은 기준 완화에 따라 핵심 로직에 해당하는 두 task에 대해 두 pair를 지정하여 수행하였습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/47d32201-69ba-4f20-942e-f33b23482e28"> <br>
<caption><strong>Sprint 3 Average PPHM</strong></caption>
</div><br>

#### Load Factor
스프린트 3의 load factor는 0.940입니다. 실제 수행한 시간이 계획 시간보다 약간 많지만, 스프린트 2에 비해서는 나아진 모습을 보였습니다. 스프린트 2에서 태스크 수행까지의 예상 시간을 실제보다 적게 책정하는 경향이 있었는데, 이에 대한 피드백이 반영되었음을 확인할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/ef73b7f3-0815-4829-a59e-e1f6344656d2"> <br>
<caption><strong>Sprint 3 Load Factor</strong></caption>
</div><br>

#### Hours Per Member
스프린트 3의 hours per member입니다. PM인 박정훈, 비밀 통로나 NPC 배치 등 scene관련 task를 맡은 안성희는 non-programming hours가 상대적으로 높고, 다른 팀원은 programming hours가 높은 것을 확인할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/eb753b3b-ebd5-4bbe-aad3-08a6a4daa17c"> <br>
<caption><strong>Sprint 3 Hours Per Member</strong></caption>
</div><br>
