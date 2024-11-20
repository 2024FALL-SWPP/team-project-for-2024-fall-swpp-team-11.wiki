# Team 11 스프린트 2 Task 진행 요약

## 1. Development Log
[스프린트 2 개발 로그](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-2-Dev-Log)에서 팀원들의 개발 내역을 확인할 수 있습니다. 스프린트 1과 달리 [자동화 툴](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/tree/dev/docs/dev_log)을 개발하여 로깅 작업을 자동화하였습니다. 

1. Slack App + Slack API를 이용하여 [슬랙 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1730883320374799)에서 댓글 fetch
2. OpenAI API를 이용하여 각 댓글을 json 형태로 파싱, 첨부파일 분리
3. Google Drive API를 이용하여 [Drive](https://drive.google.com/drive/folders/1Znu4rnVSe2emFO-BMuWj-cUyiHFGoize?usp=sharing)에 업로드
4. Github API를 이용하여 [스프린트 2 개발 로그 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-2-Dev-Log)에 업로드

<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/0bf06342-9f05-4b37-abe3-c76298551cd3"> <br>
<caption><strong>Sprint 2 Development Log (일부 발췌)</strong></caption>
</div><br>

## 2. Commit & PR Log

|Task ID|Description|Related PR/Page|
|:-:|-|:-:|
|13|스프린트 2 계획 회의| -|
|U-4|개발 설계 회의| -|
|14|Github Repository 설정 (code convention)| [#18](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/18)|
|15|Prefabs 폴더 생성| [#24](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/24), [#25](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/25), [#28](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/28) |
|16|Convert orthogonal image to 2D pixel image| [#44](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/44), [#54](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/54) |
|17|Class 구조 만들기| [#24](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/24), [#25](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/25) |
|18|에셋 - 던전 (내부)|[#26](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/26) |
|19|에셋 - 용사의 집 (내부)| [#27](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/27) |
|U-6|에셋 - 상점 스케일 변경 + 아이템| [#41](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/41) |
|20|[움직임] 유저 3D 움직임 구현| [#24](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/24), [#25](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/25) |
|U-3|[움직임] 유저 3D 움직임 개선| [#31](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/31), [#33](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/33), [#34](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/34)|
|21|[움직임] 유저 마을-건물 입출입 구현 (3D)| [#67](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/67) |
|22|[상호작용] 유저-NPC 대화 구현 (3D)| [#55](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/55), [#69](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/69) |
|23|[상호작용] 유저-NPC 퀘스트 받기| [#55](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/55), [#69](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/69)  |
|U-9|[상호작용] 유저-NPC 대화 및 퀘스트 리팩토링| [#69](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/69), [#82](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/82) |
|24|유저 인벤토리 구현| [#39](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/39), [#40](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/40) |
|U-5|개발 활동 기록 자동화| [#94](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/94) |
|26|3D 아이템 Prefab 만들기| [#58](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/58), [#60](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/60) |
|U-7|메인 UI| [#47](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/47), [#48](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/48) |
|U-8|2D 맵 레이어 오류 해결| [#54](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/54) |
|U-14|3D 맵 lighting 오류 해결| [#77](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/77) |
|27|[움직임] 2D 움직임 구현(애니메이션, 카메라 포함)| [#64](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/64), [#75](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/75)|
|28|[움직임] 유저 마을-건물 입출입 구현 (2D)| [#67](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/67) |
|29|저장 복원 기능| [#65](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/65) |
|30|[움직임] 유저 3D-2D 시점 변환| [#67](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/67) |
|U-12|[움직임] 유저 시점 및 입출입 모든 맵에 적용| [#67](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/67) |
|31|Integration Test 목록 작성| [#51](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/51) |
|32|Essential Integration Test(움직임, 퀘스트, 대화, 인벤토리, 저장)| [#89](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/89) |
|U-13|퀘스트 및 대화 시스템 개발 편의성 개선 (graph view 도입)| - |
|U-10|프로젝트 구조 리팩토링| [#62](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/62) |
|U-15|디자인 패턴 리팩토링 및 정리| [#81](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/81), [#82](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/82) |
|33|[마을] 3D 마법진| [#80](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/80), [#86](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/86) |



## 3. Project Metrics

### Burndown Chart
스프린트 2의 번다운 차트입니다. (*기존에 주어진 번다운 차트는 스프린트 별로 계산하기에, 스프린트 2 기간 내의 번다운 차트를 다시 작성하였습니다. [Sheet 참고](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?pli=1&gid=1533464390#gid=1533464390)*)
<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/d7a2612a-71c6-482a-aa88-e484f2e85ac3"> <br>
<caption><strong>Sprint 2 Burndown Chart</strong></caption>
</div><br>

<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/f8851db5-d8f1-4db0-be65-7075b1ca1c85"> <br>
<caption><strong>Sprint Burndown Chart (Per-sprint)</strong></caption>
</div><br>

### Metrics
스프린트 2의 작업에 대한 metrics를 정리하였습니다. TM은 1.474로, 높게 나타나지만, 이는 퀘스트 및 대화 시스템의 작업 개발의 병목으로 인해 스프린트 3의 백로그를 미리 가져와 개발하게 되면서 발생한 현상입니다. 실제로는 task들을 under-estimate하여 생긴 결과입니다. Pair programming은 두 쌍의 pair가 각각 하나의 task를 수행하며 진행하였습니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/07339066-0edb-4c55-a659-d0dcdbd7e501"> <br>
<caption><strong>Sprint 2 Metrics</strong></caption>
</div><br>