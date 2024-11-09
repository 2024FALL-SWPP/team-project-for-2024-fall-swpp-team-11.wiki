# 1st Scrum (Sprint 2)

<p align="right">2024.11.09, 참석자: 전원</p>

## 1. 2D 맵 진행 상황
마을 맵, 상점 제외하고 구현 거의 완료. 다만 아직 인벤토리에 넣을 아이템 에셋은 찾아야 함

<table>
  <thead>
    <tr>
      <th>던전</th>
      <th>용사의 집</th>
      <th>도서관</th>
      <th>마을(미완성)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/988ad5f2-e6be-4cde-a3cc-6f5c2b7fb284" alt="던전" width="400"></td>
      <td><img src="https://github.com/user-attachments/assets/1256e3b5-3175-4f0e-ba80-8193d3d2b7ef" alt="용사의 집" width="400"></td>
      <td><img src="https://github.com/user-attachments/assets/98f6e994-217e-4c70-a1d1-0c2ad2bc440e" alt="도서관" width="400"></td>
      <td><img src="https://github.com/user-attachments/assets/0bdd54be-ffff-4d7f-becb-23fb328d3b0d" alt="마을(미완성)" width="400"></td>
    </tr>
  </tbody>
</table>

### 참고 사항
- 맵 별 비율을 고려해야 함. 카메라 비율에 맵을 맞추지 말고, 맵에 여백을 두는 방식으로 결정. 특히, 도서관은 카메라가 캐릭터를 따라다니게 구현
- 마을과 건물 내부 맵들의 분위기가 다소 다름. 잔디 등을 건물 내부에 맞게 수정할 필요가 있음
- 2D 맵의 그림자와 건물 테두리 등의 디테일을 챙겨야 함
- 2D 마을 맵의 건물이 배치된 시점과 땅/절벽의 시점이 맞지 않음

## 2. 개발 진행 상황 - Movement 조작감 개선
[Issue #29](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/issues/29) 참고하여 개발 거의 완료. 개발 과정 중에 3D 상점 맵의 스케일이 캐릭터와 맞지 않아 수정의 필요성을 느끼고 task 분리. 현재 [PR#32](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/32) 올라온 상태

## 3. 3D 상점 수정
[Issue #30](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/issues/30)을 참고하여 수정 중. 내일 3시까지 PR 올라올 예정

## 4. 개발 진행 상황 - Inventory
구현 거의 완료. 완료되는대로 PR. 테스트용 scene을 하나 만들어서 [3D 무료 에셋](https://assetstore.unity.com/packages/2d/gui/fantasy-wooden-gui-free-103811) 참고하여 아이템 습득과 인벤토리의 기본 UI까지 구현

## 5. 개발 진행 상황 - Quest & Dialogue
로직은 구현 완료. Inventory의 UI와 유사한 분위기로 퀘스트 & 대화 UI 구현 진행 중

## 개발 기한
현재 개발 중인 feature 모두 다음 스크럼인 11/11 월요일 전까지 완료 목표
