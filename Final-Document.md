# Team 11 Rebirth Project Final Documentation

# I. Project Proposal
Rebirth 프로젝트에 대한 제안서입니다.

# 1. Team
## 1.1. 팀명 및 소개
팀명: 타오르는 후회의 불꽃 속 피로 묶인 운명   
소개: 드래곤을 무찌르기 위해 모인 정의감으로 똘똘 뭉친 5명의 용사들

2019-19385 김준서             
2020-17926 변민규         
2020-10966 박정훈                  
2022-11152 김시현      
2022-15318 안성희      

## 1.2. 팀원 개인별 소개 및 현재 보유한 스킬

### 1.2.1. 팀원 소개

<table>
  <thead>
    <tr>
      <th width="50">이름</th>
      <th>소개</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>김준서</strong></td>
      <td>기계공학부 19학번. 유니티 사용 VR앱 개발 1회, AR앱 개발 1회 경험이 있음. 블렌더 사용 경험 없음.</td>
    </tr>
    <tr>
      <td><strong>변민규</strong></td>
      <td>컴퓨터공학부 20학번. 유니티 및 블렌더 사용 경험 없음. 중학생 때 블록코딩을 이용하여 테이블 축구와 비슷한 게임을 만들어본 적이 있음.</td>
    </tr>
    <tr>
      <td><strong>박정훈</strong></td>
      <td>컴퓨터공학부 20학번. Python에 능숙한 편. RAG 기반의 LLM 관련 인턴 경험 있음. Blender 사용 경험 없음. Unity 사용 경험 없음. 여러 프로젝트에서 git 사용 경험 있음.</td>
    </tr>
    <tr>
      <td><strong>김시현</strong></td>
      <td>컴퓨터공학부 22학번. Solar API를 활용한 LLM 프로젝트(해커톤) 경험이 있음. 유니티, 블렌더 사용은 처음임. 초등학생 때 아주 간단하게 인터랙티브 스토리텔링 게임을 만든 것이 컴퓨터 게임 개발의 전부임. 와플스튜디오에서 Django 세미나 수강하면서 Git을 다뤄본 경험은 있으나 능숙하진 않음.</td>
    </tr>
    <tr>
      <td><strong>안성희</strong></td>
      <td>자유전공학부 22학번. 이전까지 블랜더 사용해본 경험은 전혀 없음. 유니티를 사용해 과제 수준의 미니게임 개발해 본 경험 1회 있음. 웹개발 경험이 있어 Git 사용은 많이 해보았음.</td>
    </tr>
  </tbody>
</table>


### 1.2.2. 팀원 별 역할
**김준서**: 개발 및 디자인    
**변민규**: 개발 및 디자인   
**박정훈**: PM 및 개발   
**김시현**: 개발 및 디자인    
**안성희**: 기획, 개발 및 디자인   

# 2. Requirement & Specification

## 2.1. 게임 소개
**게임 제목**: 용사 어쩌구 게임 (Hero Blah-Blah Game)

### 2.1.1. 게임 배경
    
인간, 드래곤, 엘프, 드워프, 고블린 등의 이종족들이 존재하는 판타지 세계이다. 세계는 하나의 큰 대륙으로 이루어져 있으며, 다섯 종족이 각각 모여 사는 다섯 개의 마을로 이루어져 있다. 마을 이름은 순서대로, 아스탈론(인간 마을), 벨카론(드래곤 마을), 에프론(엘프 마을), 모스탈론(드워프 마을), 칼론(고블린 마을)이다.  

인간 이외의 다른 4 종족들도 모두 인간의 형태로 변신 가능하다. 종족 특유의 모습을 유지하는 건 마력이 많이 드는 일이기 때문에, 각 종족의 왕을 제외한 이종족들은 평상시 인간화된 모습으로 지내며, 그래서 다른 마을들도 인간 마을과 비슷한 구조로 되어있다. 

다섯 종족 이외에도 세계 곳곳에는 마력이 풍부한 곳에서 태어난 정령들이 존재한다. 정령들은 태어난 마력의 특성에 따라 기본적으로 하나의 강력한 마법을 구사할 수 있고, 마법의 일부를 나누어 줄 수도 있다.  

다섯 대륙 중 가장 마력이 풍부한 대륙은 ‘벨카론’이며, 그렇기에 벨카론을 지배하는  드래곤 킹에게는 강력한 마법의 힘이 주어진다. 드래곤 킹은 살면서 딱 한 번, 가장 악의를 품은 상대에게 가장 강력한 저주를 걸 수 있다.   

또한 대륙에는 마력을 먹고 자라는 특수한 꽃들이 피기도 한다. 꽃들에는 각기 다른 꽃말이 있으며, 각 꽃은 꽃말에 어울리는 특수한 능력을 내재하고 있다.

### 2.1.2. 게임 내용

**한줄 소개:** 플레이어가 의문의 과거를 가진 **용사**가 되어서, 2D와 3D 시점을 오가면서 미션을 수행하고, 목표를 달성하며 용사의 과거를 알아가는 판타지 퍼즐 어드벤처 게임

### 2.1.2.1. 게임 성격
1. 퍼즐 형식의 게임: 서브 미션과 메인 미션들을 완료하기 위하여 2D와 3D 시점을 번갈아가며 퍼즐을 풀고, 모든 미션을 완료했을 때 엔딩을 볼 수 있습니다.
2. 멀티 엔딩 게임: 다회차 플레이 게임으로, 총 4개의 엔딩으로 구성됩니다. 일반적인 멀티엔딩 게임과 달리, 4개의 엔딩을 전부 봐야 진엔딩을 볼 수 있는 직선적 구조입니다.
3. 오픈 월드 게임: 비록 엔딩을 위해 미션이 필요하지만, 게임은 플레이어가 어떤 행동을 하라거나, 어떤 미션을 수행하라고 강요하지 않습니다. 자유롭게 2D 3D 시점을 바꿔가며 마을 이곳 저곳을 돌아다니고 NPC와 대화하며 세계의 비밀을 파헤쳐 갑니다. 


### 2.1.2.2. 조작 방법
- **움직임**: WASD, 3D 한정 점프 (space)
- **차원 시점 변환**: T
- **상호작용**: F (NPC, 아이템, 포탈 등 상호작용 가능한 모든 객체)
- **마법진 조합**: C
- **설정창**: G


### 2.1.2.3. 맵 구성
플레이를 시작한 플레이어는 기본적으로 2D 환경에서 **마을, 용사의 집, 도서관, 던전, 상점, 그리고 미로**라는 비밀 맵이 있는 작은 하나의 마을을 자유롭게 돌아다닐 수 있습니다. 특정 매커닉을 통해 3D 시점 변환 기능을 얻게 되면, **2D 맵에 대응되는 3D 맵** 역시 탐험이 가능합니다.

2D 뷰에서는 '탑다운' 형식의 픽셀 뷰를, 3D에서는 1인칭 뷰를 제공하며, 각 차원에서의 시점 차이와 조작의 차이를 통해, 한 차원에서는 불가능한 플레이를 다른 차원에서 이룸으로써 메인 미션을 해결하는 데에 도움을 얻습니다.

모든 맵이 자유롭게 이동하거나 시점 전환할 수 있는 것은 아닙니다. 스토리 진행을 위해서, 아래와 같은 제약사항이 존재합니다.
- **던전**: 차원에 맞는 **던전 열쇠** 아이템 필요. 2D 던전은 2D 던전 열쇠가 있어야 입장 가능. 던전에서는 드래곤과 상호작용하기 전까진 마을로 나올 수 없으며, 시점 전환도 불가능함
- **도서관**: **신분증** 아이템을 보유하여, 도서관 앞 NPC와 상호작용하여 출입 명부에 등록해야 함
- **미로**: 도서관 맵에서 숨겨진 비밀 통로를 통해 입장 가능


### 2.1.2.4. 게임 진행을 위한 요소
플레이어는 최종적으로 드래곤을 치유하기 위한 **치유의 물약**을 마법진에서 조합해야 합니다. 이 과정에서 치유의 물약의 레시피가 적힌 **훼손된 양피지를 복원**해야 하고, 복원 재료를 얻기 위해 NPC로부터 미션을 받아 수행하는 형식으로 진행됩니다.

**이상한 묘약 & 묘약 해독제**
- **이상한 묘약**: 2D 상점에서 1회 구매 가능하며, 사용 시 2D-3D 간 시점 전환이 가능해집니다.
- **묘약 해독제**: 3D 상점에서 1회 구매 가능하며, 사용 시 시점 전환이 불가능해지고 2D 시점으로 고정됩니다.

**리안나 미션**
- 미션 시작 조건: **영혼의 엘릭서** 보유 (3D 상점에서 구매 가능)
- 미션 내용: **금서** 획득 (미로 맵에서 획득 가능)
- 미션 보상: **마법의 수정구슬** (양피지 복원 아이템)

**케트릭스 미션**
- 미션 시작 조건: **츄르** 보유 (3D 상점에서 구매 가능)
- 미션 내용: 마을의 다른 고양이 3마리에게 츄르 주기
- 미션 보상: **크리스탈 바인딩** (양피지 복원 아이템)

**카르나스 미션**
- 미션 시작 조건: **진실의 돌** 보유 (마법진 조합을 통해 획득 가능)
- 미션 내용: **드래곤 깃털용 빗** 획득 (우물 미션을 통해 획득 가능)
- 미션 보상: **드래곤 날개 깃털** (마법진 조합 아이템; 조합을 통해 **매직 블록** `획득 가능)

**우물 미션**
- 미션 시작 조건: **평범한 빗** 보유 (3D 상점에서 구매 가능)
- 미션 내용: 선택 옵션 중 **평범한 빗** 선택
- 미션 보상: **드래곤 깃털용 빗** (카르나스 미션 요구 아이템)

**마법진 조합**
- 레시피 1: **피카츄의 꼬리 깃털** + **베일라시스 꽃** = **진실의 돌**
- 레시피 2: **드래곤 날개 깃털** + **엘릭서 베일** = **매직 블록**
- 레시피 3: **세렌티스 꽃** + **피닉스로즈 꽃** = **치유의 물약**

### 2.1.3. 타겟 사용자
- 방탈출 게임을 좋아하는 사람
- 퍼즐 게임을 좋아하는 사람
- 반전 스토리를 좋아하는 사람
- 중세시대 배경 게임을 좋아하는 사람

### 2.1.4. 경쟁 게임 및 차별성
### 2.1.4.1. 피보(PIVO)
"피보(PIVO)"는 2D 공간과 3D 공간을 오가며 퍼즐을 푸는 게임이다. "용사 어쩌구 게임"은 "피보"와 달리, 플랫포머 게임의 형태만을 갖는 것이 아닌, 차원 변경 로직을 보다 더 다양한 컨텐츠에 활용한다.

### 2.1.4.2. 젤다
“젤다의 전설: 신들의 트라이포스 2”에서는 캐릭터가 벽화로 변하여 벽 안을 이동할 수 있으며, 벽화 상태에서만 얻을 수 있는 힌트들을 이용하여 문제를 해결해나간다. 다만, 해당 게임에서는 3D 공간인 상태에서 간헐적으로 2D 기믹을 활용하지만, “용사 어쩌구 게임”은 2D 공간의 비중이 3D 공간보다 낮지 않다. 모든 지역에서 변환이 가능하기에, 플레이어의 탐험 경험과 전략적 선택의 기회를 키운다.

<div align="center">
<table>
    <tr align="center">
        <td>
            <img src="https://github.com/user-attachments/assets/e1ef9b4a-0b9a-41bb-8ab9-695e4d2e271f" width="200"/> 
        </td>
        <td>
            <img src="https://github.com/user-attachments/assets/b5c416b8-449a-49a9-9467-7873b28c8245" width="200"/>
        </td>
        <td>
            <img src="https://github.com/user-attachments/assets/b5cd6332-d6ee-4eb1-bdab-d4a61f6437d4" width="200"/>
        </td>
        <td>
            <img src="https://github.com/user-attachments/assets/3a84bf10-b328-4ed3-abee-eb6cbe8a3dfd" width="200"/>
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>피보 3D</strong>
        </td>
        <td>
            <strong>피보 2D</strong>
        </td>
        <td>
            <strong>젤다 3D 공간 (기본)</strong>
        </td>
        <td>
            <strong>젤다 2D 공간(벽화)</strong>
        </td>
    </tr>
</table>
</div>

## 2.2. 유저 스토리 

|분류|유저 스토리|
|--|--|
|시점 전환|플레이어로서, 시점을 자유롭게 전환할 수 있다. 그 결과, 두 차원의 맵을 오가며 서로 다른 시점으로 단서를 찾을 수 있다.|
|NPC와의 상호작용|플레이어로서, NPC와의 대화를 통해 미션을 수락할 수 있다. 그 결과, 스토리 진행에 필요한 아이템과 정보를 얻을 수 있다.|
|미션 진행 관리|플레이어로서, 진행 중인 퀘스트 리스트를 확인할 수 있다. 그 결과, 놓친 미션과 미션 별 요구 아이템을 확인할 수 있다.|
|2D/3D 맵 탐험|오픈 월드 내의 유저로서, 2D와 3D 맵을 자유롭게 탐험할 수 있다.|
|상점|플레이어로서, 상점에서 아이템을 구매할 수 있다. 그 결과, 미션 진행과 마법진 조합을 위한 아이템을 얻을 수 있다.|
|마법진 조합|플레이어로서, 아이템을 조합할 수 있다. 그 결과, 치유의 물약이나 진실의 돌 등 게임 진행에 필요한 아이템을 얻을 수 있다.|
|멀티 엔딩|플레이어로서, 플레이어의 선택에 따라 여러 엔딩을 볼 수 있다. 그 결과, 모든 엔딩을 확인하고, 진엔딩을 볼 수 있다.|
|훼손된 양피지 복원|플레이어로서, 복원 아이템을 이용해 훼손된 양피지를 복원할 수 있다. 그 결과, 치유의 물약 레시피를 확인할 수 있다.|
|대화에서의 선택지|NPC와 대화 중인 플레이어로서, 선택지에 따라 다른 보상을 얻을 수 있다. 그 결과, 우물 미션처럼 플레이어의 선택이 게임 진행에 영향을 줄 수 있다.|
|인벤토리 관리|플레이어로서, 인벤토리 화면에서 획득한 아이템을 확인할 수 있다.|
|설정창|플레이어로서, 설정 창을 열어 게임 설정을 변경할 수 있다. 그 결과, 볼륨 조절, 게임 종료, 게임 조작 방법 확인 등이 가능하다.|

## 2.3. 예상 게임 화면 혹은 컨셉

### 2.3.1. 예상 게임 화면

### 2.3.1.1. 시점

<div align="center">
<table>
    <tr align="center">
        <td>
            <img width="400" src="https://github.com/user-attachments/assets/f482aace-58cb-489d-88af-82af68a99e0c"/> 
        </td>
        <td>
            <img width="400" src="https://github.com/user-attachments/assets/67fc4f3e-de68-4e25-8bf7-ba018bdfea6c"/>
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 탑다운 뷰</strong>
        </td>
        <td>
            <strong>3D 1인칭 뷰</strong>
        </td>
    </tr>
</table>
</div>

### 2.3.1.2. 맵

<div align="center">
<table>
    <tr align="center">
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/16a0a424-9c82-49db-9b06-0625fb8941f6">
        </td>
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/91e5bb6d-cd6c-4bb2-9035-67d05d2c688a">
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 마을 맵</strong>
        </td>
        <td>
            <strong>3D 마을 맵</strong>
        </td>
    </tr>
    <tr align="center">
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/176b90ef-cbdc-4fd1-8f05-f12ea8226c09">
        </td>
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/903f69ea-e8bb-4869-bcbf-ef26b0631073">
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 던전 맵</strong>
        </td>
        <td>
            <strong>3D 던전 맵</strong>
        </td>
    </tr>
    <tr align="center">
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/189629c8-0e1a-4e79-9dc9-2456f6d6dc8f">
        </td>
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/16569aca-795c-4e56-8de4-0c4c8d38107d">
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 도서관 맵</strong>
        </td>
        <td>
            <strong>3D 도서관 맵</strong>
        </td>
    </tr>
    <tr align="center">
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/d02d4d5a-8e1f-423f-8f87-a531e73ddaf9">
        </td>
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/42c48e5e-57cf-46ac-a559-de2da08daa4d">
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 미로 맵</strong>
        </td>
        <td>
            <strong>3D 미로 맵</strong>
        </td>
    </tr>
    <tr align="center">
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/68d562ea-e95c-44c7-9115-c4e21e232c84">
        </td>
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/d1fa92da-4745-4732-aaa8-12d433216589">
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 상점 맵</strong>
        </td>
        <td>
            <strong>3D 상점 맵</strong>
        </td>
    </tr>
    <tr align="center">
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/927df013-22f9-4651-afe6-0db0d49c10e2">
        </td>
        <td>
            <img width = "300" src="https://github.com/user-attachments/assets/079395ad-cea5-46b3-be9f-d156b29ec886">
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>2D 용사의 집 맵</strong>
        </td>
        <td>
            <strong>3D 용사의 집 맵</strong>
        </td>
    </tr>
</table>
</div>

### 2.3.1.3. 대화
<div align="center">
<table>
    <tr align="center">
        <td>
            <img width="400" src="https://github.com/user-attachments/assets/7050695c-4777-4ef1-8819-62c901ad1372"/> 
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>NPC와의 대화 (2D/3D 동일)</strong>
        </td>
    </tr>
</table>
</div>

### 2.3.1.4. 시스템 UI
<div align="center">
<table>
    <tr align="center">
        <td>
            <img width="300" src="https://github.com/user-attachments/assets/59ed2ad0-a930-41d4-980c-f04c4c3bd4cb"/> 
        </td>
        <td>
            <img width="300" src="https://github.com/user-attachments/assets/4dcfdb4d-f691-4d78-9e28-d3427fd60c38"/> 
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>퀘스트 창</strong>
        </td>
        <td>
            <strong>상점 창</strong>
        </td>
    </tr>
    <tr align="center">
        <td>
            <img width="300" src="https://github.com/user-attachments/assets/89b090f9-adee-4b26-a372-6cf1e510bc54"/> 
        </td>
        <td>
            <img width="300" src="https://github.com/user-attachments/assets/97977c6f-6341-47a9-9d94-352afa744908"/> 
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>인벤토리 창</strong>
        </td>
        <td>
            <strong>설정 창</strong>
        </td>
    </tr>
</table>
</div>

### 2.3.2. 컨셉
이 게임은 판타지 세계를 배경으로 하는 액션 어드벤처 게임으로, 다양한 종족과 마법이 공존하는 대륙에서 펼쳐지는 이야기를 다룹니다. 주인공은 기억을 잃은 용사로, 과거의 친구였던 동료가 드래곤으로 변한 것을 알게 되고, 저주를 풀기 위한 여정을 시작합니다. 이 여정에서 플레이어는 다섯 개의 종족 마을을 탐험하고, 각종 아이템을 모으며, 마법과 전투를 통해 게임을 진행합니다.

게임의 주요 목표는 저주받은 동료를 구하기 위한 치유의 물약을 제작하고, 최종적으로 던전에 있는 드래곤과의 결전을 통해 다양한 엔딩을 해금하는 것입니다. 저주의 영향으로 인해, 주인공은 반복되는 선택의 순간에 직면하게 되며, 각 선택이 게임의 진행과 결말에 중요한 영향을 미칩니다.

# 3. Design & Planning
## 3.1. 타겟 환경 및 기대 사양
마인크래프트를 참고하여 작성하였습니다.
|분류|권장 사양|최소 사양|
|-|-|-|
|CPU | 인텔 i3-3210 3.2GHzAMD A8-7600 APU 3.1 GHzApple M1 | 인텔 i5-4690 3.5GHzAMDA10-7800 APU 3.5 GHzApple M1|
|RAM | 2GB 이상 | 4GB 이상|
|그래픽 카드 | 인텔 HD Graphics 4000AMD 라데온 R5 시리즈 (OpenGL 4.4) | NVIDIA GeForce 700 시리즈AMD 라데온 Rx 200 시리즈 (OpenGL 4.5)|
|여유 공간 | 최소 1GB | 4GB|
|운영 체제 | 공통 - 64비트 운영 체제- Windows: Windows 7 이상- macOS: 14.41 Sonoma 이상 | 공통 - 64비트 운영 체제- Windows: Windows 10 이상- macOS: 14.41 Sonoma|

## 3.2. 프로덕트 백로그
| Index | 백로그 |
| --- | --- |
| 1 | [움직임] 유저는 다음 2D 환경을 탑다운 뷰로 방향키를 이용해 자유롭게 돌아다닐 수 있어야 한다. 마을, 도서관, 용사의 집, 던전 |
| 2 | [움직임] 유저는 다음 3D 환경을 1인칭 시점으로 방향키를 이용해 자유롭게 돌아다닐 수 있어야 한다. 마을, 도서관, 용사의 집, 던전 |
| 3 | [움직임] 유저는 키 입력을 통해 3D와 2D 세계 변환을 할 수 있어야 한다. |
| 4 | [움직임] 유저는 마을에서 건물에 입장할 수 있어야 한다. |
| 5 | [상호작용] 유저는 NPC와 대화할 수 있어야 한다. |
| 6 | [상호작용] 유저는 NPC로부터 퀘스트를 받을 수 있어야 한다. |
| 7 | [상호작용] 유저는 아이템을 획득하고 사용할 수 있어야 한다. |
| 8 | 유저는 퀘스트를 수행하고 필요한 아이템 혹은 능력을 얻을 수 있어야 한다. |
| 9 | 유저는 인벤토리를 통해 아이템을 관리할 수 있다. 유저는 상점에서 물건을 살 수 있어야 한다. |
| 10 | 유저는 나레이션을 보고 게임의 세계관을 파악할 수 있어야 한다. |
| 11 | [도서관] 유저는 신분증이 있어야 출입명부에 등록할 수 있다. |
| 12 | [도서관] 유저는 출입명부에 등록이 되어야 입장할 수 있다. |
| 13 | [도서관] 유저는 NPC와 대화하여 출입명부에 등록할 수 있다. |
| 14 | [도서관] 유저는 도서관의 훼손된 양피지를 아이템 혹은 능력으로 고칠 수 있다. |
| 15 | [도서관] 유저는 도서관에서 비밀통로에 들어갈 수 있다. |
| 16 | [도서관] 유저는 도서관에서 책을 읽을 수 있다. |
| 17 | [동굴] 유저는 보유한 열쇠의 차원에 맞춰 던전에 입장 가능하다. |
| 18 | [동굴] 유저가 던전에 입장하기 전에 경고 메시지를 받는다. |
| 19 | [동굴] 유저는 보유한 던전에서 보유한 아이템을 사용하고 그에 따라 엔딩을 본다. |
| 20 | [구조물/마법진] 유저는 보유한 아이템을 기반으로 조합이 가능하다. |
| 21 | [구조물/꽃밭] 유저는 꽃밭에서 아이템(꽃)을 취득할 수 있어야 한다. |
| 22 | [구조물/우물] 유저는 NPC와 대화하여 아이템을 획득할 수 있다. |
| 23 | [아이템] 특정 아이템은 차원이 일치할 때만 소지와 취득이 가능해야 한다. |
| 24 | [아이템] 아이템은 핵심/필수/보조 아이템으로 나뉜다. |
| 25 | [아이템] 핵심 아이템은 새로하기를 눌러도 사용 데이터가 사라지지 않는다. |
| 26 | [게임 진행] 유저는 시작하기를 눌러 게임을 시작할 수 있다. |
| 27 | [게임 진행] 유저는 새로하기를 눌러 게임을 새로 시작할 수 있다. |
| 28 | [게임 진행] 유저는 게임방법을 눌러 게임의 조작방법을 익힐 수 있다. |
| 29 | [미니게임] 유저는 미로 안을 돌아다닐 수 있어야 한다. |
| 30 | [미니게임] 유저는 미니게임을 통해 드래곤을 잡을 수 있다. |
| 31 | [미니게임] 유저는 미니게임을 통해 돈을 벌 수 있다. |
| 32 | [게임 진행] 유저는 게임을 세이브할 수 있어야 한다. |

## 3.3. 개발 일정
|스프린트(날짜) | 구현 목록|
|-- | --|
|1주차 (10/23~11/5) | Asset Design: 필요한 아이템 Mesh 혹은 픽셀화 이미지 생성. <br/> Environment Design: 2D/3D 맵 빌딩. <br/> Basic UI Design: 게임 시작화면, 준비화면, 설명 화면 생성. <br/> Player Control: 맵 내의 플레이어 움직임 구현, NPC와의 |상호작용 구현, 건물 및 구조물과의 상호작용 구현 |
|2주차 (11/6~11/19) | NPC Design: NPC와의 대화 구현, NPC의 퀘스트 보상 시스템 구현 <br/> Inventory System: 인벤토리 시스템 및 아이템 사용 구현 <br/> Main Quest Design: 메인 퀘스트와 보상 시스템 구현 <br/> Ending System Design: 엔딩 조건에 따른 멀티 엔딩 생성 로직 구현. <br/> Building Functionality System: 도서관, 상점, 던전, 용사의 집 등의 건물에서 각자 고유의 역할을 수행하는 것 구현.|
|3주차 (11/20~12/3) | Testing: 테스팅 및 버그 개선.  <br/>  Code Refactoring: 디자인 패턴 기반으로 코드 리팩토링. <br/> Mini Game: 전투 미니게임, 돈 벌기 미니게임등 구현. <br/> Game Saving System: 세이브 기능 구현. 
4주차 (12/4~12/18) | User test: 유저 테스팅 및 피드백을 기반으로 추가 기획 / 추가 개발.|

## 3.4. 형상관리계획
### 3.4.1. Branch Policy
**Main Branch**: 항상 구동 가능한 게임 상태를 유지합니다. 스프린트가 끝난 후에만 main에 머지되며, 머지 전에는 모든 개발자가 함께 코드 리뷰를 진행합니다.

**Dev Branch**: 스프린트 동안 개발이 이루어지는 브랜치입니다. 각 스프린트가 완료되면 main에 병합되며, 병합 전에는 전체 코드 리뷰가 필요합니다.

**Feature Branches**: 각 기능 개발마다 dev 브랜치에서 feature branch를 생성합니다. feature branch는 개발이 완료되면 dev에 병합되며, 병합 전에 PM의 확인을 받습니다.
### 3.4.2. Commit Rule
제목: 짧고 명확한 변경 사항 요약
본문 - 선택 사항:   
어떤 이유로 이 변경이 필요한지, 추가적인 맥락 설명, 변경 사항의 상세 내용을 적습니다.
### 3.4.3. Code Review
기본적으로 Pair Programing을 원칙으로 하되, 불가피한 경우에서만 Code Review를 받습니다.
또한, 병합 전에 PM의 review 혹은 Approve를 받습니다.
### 3.4.4. Workflow
Unity Test Framework를 통해 테스트 스크립트를 Unity 에디터에서 작성합니다.
GitHub Workflow에서 자동으로 테스트를 실행하도록 설정합니다.
코드 푸시 시마다 테스트가 자동으로 실행되어 테스트 결과를 받을 수 있습니다.

## 3.5. 테스팅

### 3.5.1. Unity Test Framework
GitHub Workflow에서 자동으로 테스트를 실행하도록 설정합니다.
코드 푸시 시마다 테스트가 자동으로 실행되어 테스트 결과를 받을 수 있습니다.

### 3.5.2. 플레이를 통한 테스팅
| Index | 테스팅 목록 |
|-------|-------------------------|
| 1     | [움직임] 플레이어가 3D 맵에서 좌우로 움직일 수 있다. |
| 2     | [움직임] 플레이어가 2D 맵에서 상하좌우로 움직일 수 있다. |
| 3     | [아이템] 플레이어가 마을에서 취득 가능한 아이템들을 취득할 수 있다. |
| 4     | [아이템] 플레이어가 상점에서 취득 가능한 아이템들을 취득할 수 있다. |
| 5     | [아이템] 플레이어가 아이템을 사용할 수 있다. |
| 6     | [아이템] 플레이어가 취득한 아이템들이 인벤토리에 들어간다. |
| 7     | [아이템] 플레이어가 사용한 아이템들이 인벤토리에서 사라진다. |
| 8     | [NPC] 플레이어가 NPC와 기본대화를 할 수 있다. |
| 9     | [NPC] 플레이어가 트리거 아이템을 소지한 채 NPC와 대화를 시도하면, 이벤트 대화를 할 수 있다. |
| 10    | [NPC] 플레이어가 NPC가 요청한 미션을 수행하면, 필요한 아이템을 얻을 수 있다. |
| 11    | [NPC] 플레이어가 NPC와의 이벤트가 끝난 뒤 대화를 시도하면, 마무리 대화를 할 수 있다. |
| 12    | [건물] 플레이어가 입장 조건이 없는 건물에 입장할 수 있다. |
| 13    | [건물] 플레이어가 입장 조건이 걸려 있는 건물에 입장 조건을 충족해야 입장할 수 있다. |
| 14    | [환경] 플레이어가 ‘이상한 묘약'을 먹지 않은 시점에서  2D <-> 3D로 화면시점을 바꿀 수 없다. |
| 15    | [환경] 플레이어가 2D <-> 3D로 화면시점을 바꿀 때, 플레이어의 위치가 동기화된다. |
| 16    | [환경] 플레이어가 ‘이상한 묘약'을 먹은 시점에서  2D <-> 3D로 화면시점을 바꿀 수 있다. |
| 17    | [환경] 플레이어가 ‘묘약의 해독제'을 먹지 않은 시점에서  2D <-> 3D로 화면시점을 바꿀 수 없다. |
| 18    | [환경] 플레이어가 취득한 엔딩에 따라 플레이 환경 내의 아이템이 설정된다. |
| 19    | [미니게임] 플레이어가 미니게임 입장조건을 충족했을 때, 미니게임이 시작된다. |
| 20    | [미니게임] 플레이어가 미니게임을 성공했을 때 적절한 보상을 받는다. |
| 21    | [미니게임] 플레이어가 미니게임에 실패했을 때 보상을 받을 수 없다. |
| 22    | [전투] 플레이어가 던전에 입장했을 때, 갖고 있는 아이템들에 따라 선택지가 다르게 나타난다. |
| 23    | [엔딩] 플레이어가 충족한 조건에 따라 다른 엔딩이 나타난다. |


# II. Sprint Kickoff

# Team 11 스프린트 1 계획 회의

<p align="right">2024.10.25. / 참석자: 전원</p>

## 1. 스프린트 기간 개발 방식
이 회의가 종료되면 PM이 `main` branch에 기본 Unity Project를 push해두고, `dev` branch를 생성할 예정입니다. 개발자들은

1. Team Repo를 fork하여 개인 Repo로 가져오고
2. `main`과 `dev`를 최신 상태로 만든 후
3. `dev`에서 `feat/<feat-name>` branch를 생성하여

해당 branch에서 작업해주세요. 

## 2. 스프린트 기간 활동 보고 방식
1. 스프린트 마다 스레드 생성
    - [Sprint 1 활동 보고 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1729844316360079)
2. 개발자들은 활동할 때마다 아래 양식과 함께 스레드 댓글 작성
```
[당일 업무 보고(MM월 DD일) - OOO & OOO]
진행한 일 - (task id)
상태 - (status)
진행한 시간 - HH:MM ~ HH:MM (N시간 N분)
장소 - (ex. 관정 425호)
참가자(역할) - (driver, navigator)
업무 내용 요약- (업무 내용)
업무 관련 자료(증빙 사진 등)-
ex) 블렌더의 경우 3장 이상 캡쳐한 사진을, 코딩을 한 경우 github PR 링크를, 
다른 업무의 경우 증빙할 수 있는 어떠한 자료(줌 스샷, 단체 사진 등등)
기타 특이사항 -
ex) 어떠어떠한 부분이 어렵습니다.. 도움이 필요합니다. 등 코드 리뷰가 필요한 경우, PM등을 멘션.
```
3. PM은 스프레드시트 & Wiki Page 동기화
    - [Schedule SpreadSheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)
    - [Sprint 1 활동 기록 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-1-Dev-Log)

## 3. 스프린트 회의
스프린트 마감 주 월요일에 **해당 스프린트에 대한 회고** 및 **다음 스프린트 계획 회의**를 함께 진행합니다. 회고 회의 1시간, 계획 회의 2시간이 소요될 것으로 예상합니다. Sprint 1의 경우 예외적으로 금요일인 10.25에 진행하였습니다.

|Sprint Meeting|Date|예상 소요 시간|회의 방식|비고|
|--------------|----|-------------|--------|----|
|스프린트 1 계획 회의|2024/10/25 (금)|2h|대면|시험기간으로 금요일에 진행|
|스프린트 1 회고 회의|2024/11/04 (월)|1h|대면||
|스프린트 2 계획 회의|2024/11/04 (월)|2h|대면||
|스프린트 2 회고 회의|2024/11/18 (월)|1h|대면||
|스프린트 3 계획 회의|2024/11/18 (월)|2h|대면||
|스프린트 3 회고 회의|2024/12/02 (월)|1h|대면||
|스프린트 4 계획 회의|2024/12/02 (월)|2h|대면||
|스프린트 4 회고 회의|2024/12/16 (월)|1h|대면||

## 4. 스크럼
매주 월, 목 오후 10시에 ~~슬랙 허들~~(*Slack이 무료 플랜이라 Zoom으로 대체*)로 비대면 스크럼을 진행합니다. 예상 시간은 약 20분이며, 약 3일간 진행한 개발 현황을 팀원 별로 공유하고, 간단한 리뷰를 진행합니다. 계획한 일정보다 빠르거나 느린 task의 경우, 일정 조정 역시 진행합니다. 격주마다 월요일에는 스크럼과 스프린트 회의가 겹치는데, 해당일에는 스크럼을 스프린트 회의로 대체합니다. 결과적으로 스프린트마다 (목요일, 월요일, 목요일) 총 3번의 스크럼을 진행합니다.

>스프린트 1의 경우, 계획 회의가 금요일에 시작했으며, 시험 기간인 팀원이 대부분이라 10/28 월요일 스크럼을 생략하고 10/31 목요일 스크럼만 진행하였습니다.

|Scrum|Date|예상 소요 시간|회의 방식|비고|
|-----|----|------------|--------|----|
|~~Scrum 1~~|2024/10/28 (월)|10min|Zoom|시험기간으로 인해 생략|
|Scrum 1|2024/10/31 (목)|10min|Zoom||

## 5. 스프린트 1 백로그
기획 당시에는 스프린트 1에서 움직임과 관련된 로직을 구현하기로 계획하였으나, 에셋 개발에 걸리는 예상 소요 시간을 처음보다 길게 책정하여, 스프린트 1에서는 에셋 개발에 집중하기로 결정하였습니다. 백로그는 [Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에서 확인할 수 있으며, 기본적으로 task id는 오름차순으로 지정하되, **Plan Unexpected인 task의 경우 U-{num}형태로 지정합니다.** (*2024.11.05. 내용 및 이미지 업데이트 됨*)

<p align="center">
<img src="https://github.com/user-attachments/assets/b6ca4190-b418-4aaf-9a48-cbc19ccffafa"> <br>
Sprint 1 Backlog
</p>

계획 단계에서는 각 backlog마다 다음과 같은 field를 정해두어야 합니다.
- Task ID, description, type, planned starting/end date, critical path 유무

### 세분화 기준
Assets을 백로그 단위로 나누기 위해 다음과 같은 방법들을 고려하였습니다.

1. ~~3D / 2D로 구분~~ : 어차피 assets들을 pair로 찾아야 해서 비효율적
2. Map 기준으로 나누기 : 맵 별로 예상 소요 시간이 다름 -> 가용 시간 고려하여 할당

최종적으로, 마을 맵, 도서관 맵, 용사의 집 맵, 던전 맵, 상점 맵, NPC, 아이템으로 구분하여 할당하였습니다.

## 6. Pair Programming
Sprint 1 기간에는 assets 개발에 집중하기 때문에 script를 작성하는 task가 존재하지 않습니다. 따라서, pair programming이 의무사항이 아니며, 개발한 assets에 대한 리뷰만 요구됩니다. Assets 개발을 개인 별로 맡아 개발하며, 주기적으로 스크럼을 진행하여 진행상황을 공유하고, assets에 대한 리뷰를 진행하기로 결정하였습니다.

## 7. 개인별 가용 시간 체크 및 Task 할당

### 개인별 스프린트 일정
[Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에 스프린트 1에 대한 일정을 팀원 별로 기록하였습니다.

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/1c607729-8866-4670-83c3-6f6dacbd328e">
</p>

### Task 할당
개인별 가용 시간을 고려하여 task를 할당하였습니다. (*2024.11.06. 수정됨*)

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/d2d12bcd-9413-4109-bef8-a9ef9698fe5e">
</p>

## 8. 기타 논의 사항
- Assets은 [슬랙 채널](https://2024fallswppimo.slack.com/archives/C07U5MZV1RN) 파서 스레드 별로 레퍼런스 공유
- 아이템 에셋은 미리 리스트를 완벽하게 만들어두는 것이 작업에 용이할 듯
<p align="center">
<img src="https://github.com/user-attachments/assets/ea580f84-6ee1-4bd0-85b9-98a326db6cf5"> <br>
아이템 리스트
</p>


## 9. 개발 유의 사항
Unity 협업이 익숙하지 않은 만큼, scene과 prefab을 PR을 통해 `dev`와 병합하는 과정에서 충돌이 발생할 수 있습니다. 충돌 발생 시, text-based conflict를 효과적으로 해결할 수 있는 방법을 찾아야 합니다.

## 10. 인증샷

<p align="center">
<img width="450" src="https://github.com/user-attachments/assets/40ac546d-e59a-40d5-86e2-e6f4a841f5f5">
</p>

# Team 11 스프린트 2 계획 회의

<p align="right">2024.11.04., 11.06. / 참석자: 전원<br><i>11.06.에 보충 계획 회의 진행</i></p>

## 1. 스프린트 기간 개발 방식 (Team Practice)

스프린트 1에 비교했을 때, 팀의 동기화를 위한 team practice가 추가되었으며, 자세한 내용은 [team practices 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Team-Practices)에서 확인할 수 있습니다.
### Branch Convention
`dev` 브랜치에서 task 개발을 위한 브랜치를 생성하여 개발을 진행한 후 PR을 통해 merge합니다. 이때, 브랜치의 구분을 쉽게 하기 위해 브랜치의 카테고리를 prefix로 설정합니다.

- `feat/<feat-name>`: feature branch. 새로운 기능 구현
- `asset/<asset-name>`: asset branch. 새로운 에셋 구현
- `fix/<feat-name>`: 기존에 있는 feature의 버그를 수정
- `refactor/<feat-name>`: 기존에 있는 feature를 리팩토링
- 이 외에도 `docs/...`, `proj/...` 등 prefix의 종류에는 제한을 두지 않습니다.

### Pull Request, Commit Convention
[Pull request](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/main/.github/pull_request_template.md)와 [commit](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/main/.gitmessage.txt)을 위한 template이 추가되었습니다. [템플릿 적용 가이드](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Git-commit-template-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)를 참고하여 모든 팀원들이 commit template 설정을 완료하였습니다. 

### Unity Project (Scene & Prefab)
팀원 별로 `Assets/`아래의 scene과 prefabs을 따로 관리합니다. 작업하는 scene 역시 구분하여 작업 후, 마지막에 병합합니다.

>ex) Library Scene에서 A와 B가 동시에 작업해야 하면, A는 원본 Library Scene과 원본 `Assets/Prefabs/LibraryPrefabs`에서, **B는 이를 복사한 Library Scene 2와 `Assets/Prefabs/LibraryPrefabs2`** 에서 각각 작업합니다. 이때 다른 개발자의 scene과 prefabs는 절대 수정하지 않고, branch merge 시에 한 번만 충돌을 관리합니다.

해당 규칙을 지키기 위해서, `Prefabs/` 폴더를 생성하였습니다. 기존에 scene에서 활용되고 있는 prefabs의 dependency 역시 함께 해결하였습니다.

## 2. 스프린트 기간 활동 보고 방식
스프린트 1과 동일하게 [Sprint 2 활동 보고 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1730883320374799)에 개발할 때마다 댓글을 작성합니다. PM은 [Schedule SpreadSheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)와 [Sprint 2 활동 기록 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-2-Dev-Log)를 스레드 댓글과 동기화합니다. 

## 3. 스크럼 및 회의

계획한 일정대로 월, 목 오후 10시에 개발 현황 공유와 일정 재조정을 위한 스크럼을 진행하고, 11/06(수)에 추가적인 비정기 회의를 진행합니다. 해당 비정기 회의는 이 페이지에 작성한 계획 회의를 보충합니다.

|Meeting|Date|예상 소요 시간|회의 방식|비고|
|-|-|-|-|-|
|비정기회의 1|2024/11/06 (수)|2h|대면|계획 회의 보충|
|Scrum 1|2024/11/09 (토)|10min|Zoom|비정기 회의로 인해 연기|
|Scrum 2|2024/11/11 (월)|10min|Zoom||
|Scrum 3|2024/11/14 (목)|10min|Zoom||

## 4. 스프린트 2 백로그
### 스프린트 선정

스프린트 1에서 완벽하게 구현하지 못했던 [2D 에셋 문제](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-1-%ED%9A%8C%EA%B3%A0-%ED%9A%8C%EC%9D%98#2d-%EB%A7%B5-%EB%B9%8C%EB%94%A9)를 [이미지-픽셀 변환 도구](https://tezumie.github.io/Image-to-Pixel/)를 적극 활용하여 해결하기 위한 2D 에셋 관련 task를 선정하였습니다. 또한 Scene과 Prefabs를 브랜치 별로 병합하는 과정에서 생긴 [문제](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-1-%ED%9A%8C%EA%B3%A0-%ED%9A%8C%EC%9D%98#merge-scenes--prefabs)로 인해 마무리하지 못한 3D 던전과 용사의 집 맵을 `dev` 브랜치에 병합하기 위해 3D 에셋 관련 task 역시 선정하였습니다.

한편, 기획 당시에 스프린트 1에서 완료할 것으로 계획했던 3D 움직임 관련 로직이 스프린트 2로 연기됨에 따라, 스프린트 2에서는 움직임, NPC, 인벤토리 시스템, 퀘스트, 대화 등 게임 진행에 필수적인 사항을 우선적으로 개발하고, 추후 맵 별로 구현해야 하는 특별한 상호작용을 추가로 구현하기로 결정하였습니다.

움직임, 상호작용 등의 핵심 기능은 서로가 높은 의존성을 지니고 있어, 효율적인 task 분배를 위해 개발 시작 전 object dependency 설계를 위한 회의를 계획하였습니다(스프린트 2 비정기 회의에 함께 진행).

### 스프린트 백로그
구현해야 할 기능이 많아 스프린트 2는 백로그가 다소 많습니다. 처음에는 스프린트 기간의 백로그를 모두 작성하여 작업하는 것을 시도하였으나, 그 복잡도가 커서 팀 내부 협의를 통해
1. 스프린트 기간 동안 완료해야 할 백로그를 개괄적으로 작성
2. **게임 진행에 필수적인 사항에 대한 백로그를 먼저 세분화하여 작성 및 할당한 후 개발**
3. 추가 회의를 통해 남은 백로그를 정제 및 세분화하고 할당하여 개발

의 순서로 진행하기로 결정하였습니다. 스프린트 백로그는 [Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에서 확인할 수 있습니다.

<table align="center">
    <tr>
        <td><img width="400" src="https://github.com/user-attachments/assets/f02be1c2-3b63-4360-a95e-502511442db1"></td>
        <td><img width="400" src="https://github.com/user-attachments/assets/4cd8339a-bb9c-4ad4-b42b-47b69c75cba2"></td>
    </tr>
    <tr>
        <td colspan="2" align="center">스프린트 2 백로그</td>
    </tr>
</table>

### 스프린트 백로그 우선순위
3D 맵에서의 움직임, 상호작용과 관련한 기능은 대부분의 개발에서 재사용되기에, 개발 우선순위를 높게 책정하여 최우선으로 개발하기로 계획하였습니다. 한편, 2D 에셋은 에셋 개발 및 배치에 시간이 소요되므로, 2D 맵에서의 기능과 3D-2D 전환 기능은 높은 우선순위를 부여하되, 2D 에셋 개발이 완료된 이후 시작하여 개발하는 것으로 계획하였습니다. 

던전, 도서관 등 특정 맵 내에서 게임을 진행하기 위해 필요로 하는 기능은 위의 필수 기능 구현이 완료되면 빠른 시일 내에 구현할 수 있을 것으로 예상하여, 상대적으로 낮은 우선순위를 부여하였습니다. 

## 5. Pair Programming
프로젝트의 pair programming 규칙이 변경됨에 따라(두 pair가 각각 1시간 이상 진행하여, 팀 내 pair programming hour가 2시간 이상이면 인정), 게임의 까다로운 핵심 로직은 pair programming으로 진행하고, 나머지 task들은 개개인에게 할당하여 진행하였습니다.

|Pair No.|Driver|Navigator|Task ID|
|-|-|-|-|
|1|김시현|박정훈|22, 23|
|2|변민규|김준서|24|

## 6. 개인별 가용 시간 체크 및 Task 할당

### 개인별 스프린트 일정
[Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에 스프린트 2에 대한 일정을 팀원 별로 기록하였습니다.

<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/1a882105-5f8e-4d90-bca6-1afec0397c52"> <br>
</p>

### Task 할당
개인별 가용 시간을 고려하여 task를 할당하였습니다.


<p align="center">
<img width="900" src="https://github.com/user-attachments/assets/f625bc27-44da-4862-bb5d-53066ecadc7e"> <br>
</p>


## 7. 기타 논의 사항
게임 내에서 사용하는 object의 수가 많기 때문에, object diagram을 먼저 정한 후 개발할 필요성을 느꼈습니다. 해당 내용은 위에서 계획한 비정기 회의에서 다루기로 계획하였습니다.


## 8. 인증샷

<p align="center">
<img width="600" src="https://github.com/user-attachments/assets/f10472d7-b6a7-4d4b-87fb-dc441bf03c91"> <br>
</p>

# Team 11 스프린트 3 계획 회의

<div align="right">2024.11.19. / 참석자: 전원</div>

## 1. 스프린트 1 기간 개발 방식 (Team Practice)

Branch convention, Pull Request / Commit convention, Unity convention은 스프린트 1, 2와 동일하게 유지하여 개발합니다. 다만, 이번 스프린트에서는 테스트를 도입해야하는 만큼, 테스트 케이스 작성을 위한 team practice와 PR 시 CI/CD에서 어디까지 테스트할 지 등의 규칙을 정해야합니다. 이 부분은 테스트 시스템을 어떻게 구축할지에 대한 고민이 선행되어야 하므로, 스프린트 도중에 스크럼에서 논의하기로 결정하였습니다.

## 2. 스프린트 기간 활동 보고 방식

이전 스프린트들과 동일하게 [Sprint 3 활동 보고 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1732094891316289)에 개발할 때마다 댓글을 작성합니다. PM은 [Schedule SpreadSheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)와 [Sprint 3 활동 기록 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-3-Dev-Log)를 스레드 댓글과 동기화합니다. 스프린트 2에서 개발한 [slack-to-wiki](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/tree/dev/docs/dev_log) 모듈을 이용하여 이를 자동화합니다.

## 3. 스크럼 및 회의

월, 목 오후 10시에 개발 현황 공유와 일정 재조정을 위한 스크럼을 진행합니다. 월요일의 경우, 강의 시간 종료 후 필요에 따라 스크럼 대신 대면 회의로 대체하여 진행합니다.

|Meeting|Date|예상 소요 시간|회의 방식|비고|
|-|-|-|-|-|
|Scrum 1|2024/11/21 (목)|30min|Zoom||
|Scrum 2|2024/11/25 (월)|1h|대면||
|Scrum 3|2024/11/28 (목)|30min|Zoom||
|Review|2024/12/02 (월)|2h|대면|

## 4. 스프린트 3 백로그

### 스프린트 백로그 선정 이유
움직임, 인벤토리, 대화, 퀘스트 등 게임 플레이를 위한 핵심적인 기능을 스프린트 2에서 개발 완료하였습니다. 스프린트 3에서는 이 기능들을 이용하여 실제 게임 컨텐츠 개발에 집중합니다. 실제 퀘스트들을 구현하고, 아이템들을 배치하며, 아이템 습득 시 특수 효과들을 개발합니다. 하지만 그 전에, 핵심 기능에 오류가 없는지 검증하여 기능에 대한 신뢰성을 높일 필요를 느꼈습니다. 그래서 핵심 기능들에 대한 통합 테스트를 계획하였습니다.

스프린트 2에서 대화 및 퀘스트 시스템 개발에 예상보다 시간을 오래 썼습니다. 이 과정에서 스프린트 3에서 개발 예정이었던 마법진 등의 백로그를 스프린트 2에서 완료하고, 대화 시스템에 의존하는 NPC 및 퀘스트 등은 스프린트 3으로 연기하였습니다. 스프린트 3에서는 해당 시스템 개발이 완료된만큼, 연기된 백로그를 완료할 예정입니다.

테스트를 위한 백로그 역시 선정할 계획입니다. 다만 해당 테스트 시스템은 스프린트 계획 회의에서 모든 청사진을 그려놓고 진행하기에는 테스트 관련 지식과 경험이 부족하다고 판단하여, unexpected task로 별도로 관리하기로 결정하였습니다. 테스트와 관련하여, 스프린트 1, 2 개발 도중 발견한 버그들을 [Github Issues](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/issues)에 기록해두었는데, 해당 버그들을 스프린트 3에서 해결할 예정입니다.

### 스프린트 백로그
스프린트 2에서는 3-4일 간격의 스크럼마다 백로그를 계속 세분화하여 작성하고, 할당하는 것을 반복하였습니다. 이는 기능 간 의존도가 높아 개발 예상 시간을 산정함에 있어 오차를 줄이기 위해서였습니다. 스프린트 3에서는 기능 간 의존도가 높지 않아, 스프린트 1에서 했던 것처럼 계획회의에서 모든 백로그를 작성 및 할당 후 개발을 진행하였습니다(테스트 관련 백로그 제외). 전체 스프린트 백로그는 [Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)에서 확인할 수 있습니다.

<table align="center">
    <tr>
        <td><img height="500" src="https://github.com/user-attachments/assets/edb48b80-7bfa-4ae5-a63c-e29d6ca12a91"></td>
        <td><img height="500" src="https://github.com/user-attachments/assets/73ca92ed-fcbe-430b-95fa-33ca51bc3330"></td>
    </tr>
    <tr>
        <td colspan="2" align="center">스프린트 3 백로그</td>
    </tr>
</table>

### 스프린트 백로그 우선순위
핵심 기능 중 아직 완벽하게 마무리되지 않은 것들이 존재합니다. 2D 인벤토리, 아이템 사용, 상점 기능 등이 이에 포함됩니다. 이 기능들을 최우선으로 구현함과 동시에, NPC 대화나 퀘스트 같이 대화 시스템을 이용하는 백로그를 함께 진행할 예정입니다. 저희 게임을 플레이하는 과정에서 저장 및 복원 기능 또한 핵심적인 요소이기 때문에, 이 기능 역시 우선순위를 높여 진행할 계획입니다.

게임 사운드와 관련된 태스크는 우선순위 자체는 높지 않지만, 빠르게 시작하여야 개발을 계속 해나가면서 부족한 사운드를 발견해내고 완성도를 높일 수 있다고 판단하여, 스프린트 초반에 스케줄하였습니다. 2D 관련 작업들과 독립적이므로, 낮은 우선순위에도 빠르게 시작할 수 있습니다.

## 5. Pair Programming
게임 개발 과정에서 까다롭게 느껴지는 로직은 pair programming으로 진행하고, 나머지 태스크들은 팀원 별로 할당하여 진행할 예정입니다.

|Pair No.|Driver|Navigator|Task ID|
|-|-|-|-|
|1|변민규|김준서|54(상점)|
|2|김시현|안성희|69(대화 및 퀘스트 개선)|

## 6. 개인별 가용 시간 체크 및 Task 할당
### 개인별 스프린트 일정
[Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)에 스프린트 3에 대한 일정을 팀원 별로 기록하였습니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/01894340-4d1f-4e1b-b749-b19d2c799b7d"> <br>
<caption><strong>스프린트 3 가용 시간</strong></caption>
</div><br>

### Task 할당
개인별 가용 시간을 고려하여 task를 할당하였습니다. 스프린트 3에서 개발 시간에 여유가 있는 김준서, 안성희 팀원에게 많은 개발 시간이 예상되는 태스크가 할당되었습니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/1f05c683-ebd0-493c-a72f-a230b2b93f7b"> <br>
<caption><strong>스프린트 3 태스크 할당</strong></caption>
</div><br>

## 7. 기타 논의 사항
- 아이템, NPC 등 에셋 목록이 정확하게 정리된 문서가 없어, 개발 과정에서 이를 찾는 오버헤드가 존재하였습니다. 에셋들을 [Wiki Page](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Assets)에 정리하여 기록할 예정입니다.
- 유닛 테스트가 가능한지, CI/CD에서는 어떻게 자동화할 지 등의 테스트 방법을 모색하여야 합니다.

## 8. 인증샷
<table align="center">
    <tr>
        <td><img width="500" src="https://github.com/user-attachments/assets/383f15f8-762f-4e66-8854-d74bc03f7191"></td>
        <td><img width="500" src="https://github.com/user-attachments/assets/45b482a7-52bc-4d7f-ae11-48a6314181e4"></td>
    </tr>
    <tr>
        <td colspan="2" align="center">스프린트 회의 겸 페어 프로그래밍</td>
    </tr>
</table>

# Team 11  스프린트 4 계획 회의

<div align="right">2024.12.02. / 참석자: 전원</div>

## 1. 스프린트 4 기간 개발 방식 (Team Practice)

Branch convention, Pull Request / Commit convention, Unity convention은 이전 스프린트 1~3과 동일하게 유지하여 개발합니다. 개발 효율을 높이고, 스프린트 4에서 집중적으로 진행하는 리팩토링의 정확성을 위해, Github Actions를 사용하여 최소한의 CI를 유지합니다.

## 2. 스프린트 기간 활동 보고 방식
이전 스프린트들과 동일하게 [Sprint 4 활동 보고 스레드](https://2024fallswppimo.slack.com/archives/C07Q9RVUARW/p1733243809654929)에 개발할 때마다 댓글을 작성합니다. PM은 [Schedule SpreadSheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)와 [Sprint 4 활동 기록 페이지](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Sprint-4-Dev-Log)를 스레드 댓글과 동기화합니다. 스프린트 2에서 개발한 [slack-to-wiki](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/tree/dev/docs/dev_log) 모듈을 이용하여 이를 자동화합니다.

## 3. 스크럼 및 회의

시험기간으로 인하여, 이전의 스프린트들과는 다른 일정으로 스크럼을 진행합니다. 12.12까지 할당된 태스크를 완료한 후, 12.13에 남은 기간동안의 활동을 계획하는 회의를 진행합니다.

|Meeting|Date|예상 소요 시간|회의 방식|비고|
|-|-|-|-|-|
|Scrum 1|2024/12/13 (금)|2h|대면||
|Scrum 2|2024/12/15 (일)|4h|대면||
|Review|2024/12/16 (월)|2h|대면||

## 4. 스프린트 4 백로그

### 스프린트 백로그 선정 이유
스프린트 2에서 컨텐츠 구현을 위한 인벤토리, 퀘스트 시스템 등 핵심 기능을 구현하였고, 스프린트 3에서 이 기능들을 이용하여 실제 게임 플레이에 필요한 컨텐츠를 만들었습니다. 스프린트 4에서는 해당 컨텐츠들을 테스트하고, 버그를 수정하며, 테스트 씬에만 있던 기능들을 프리팹화하여 실제 게임 씬에 옮기는 작업을 진행합니다.

또한 게임 플레이의 편의성 개선을 위한 백로그들을 선정하였습니다. 인벤토리나 퀘스트 창을 ESC 키로 닫을 수 있게 바인딩하고, 대화 타이핑 애니메이션을 개선하며, 캐릭터가 NPC나 아이템과 상호작용하는 거리를 적절하게 조정하는 등 게임 퀄리티를 개선하는 백로그들이 추가되었습니다. 

리팩토링과 관련된 백로그는 스프린트를 진행하면서 유연하게 정하는 것으로 결정하였습니다. 스프린트 1~3에서 핵심 시스템에 대해서는 충분히 많은 리팩토링을 해왔고, 스프린트 4의 진행도에 따라 추가 리팩토링 여부를 결정할 계획입니다.

### 스프린트 백로그

시험기간 때문에, 시험기간 동안 완료해야할 높은 우선순위의 백로그와, 시험기간 이후 게임 기능 통합을 위한 백로그를 구분하였습니다. 전체 스프린트 백로그는 [Schedule SpreadSheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)에서 확인할 수 있습니다.

<table align="center">
    <tr>
        <td><img width="500" src="https://github.com/user-attachments/assets/ac8b04e1-a2a7-42e2-ae12-02197cbb8419"></td>
        <td><img width="500" src="https://github.com/user-attachments/assets/6c889a2d-0b95-4667-b490-e5f0250e2700"></td>
    </tr>
    <tr>
        <td colspan="2" align="center">스프린트 4 백로그(일부)</td>
    </tr>
</table>

### 스프린트 백로그 우선순위
시험기간 종료 후(12.12부터), 모든 기능 구현이 완료된 채 기능들을 통합하고, 실제 게임을 플레이하며 테스트하는 것에 집중하기로 결정하였습니다. 이에 따라, 그 전까지 아직 구현하지 못한 핵심 기능들에 높은 우선순위를 부여하여 최우선으로 개발을 진행합니다(위 표에서 왼쪽 붉은 백로그). 시험기간 이후에는 게임 퀄리티 개선과 리팩토링, 테스트와 관련된 태스크를 집중적으로 수행합니다(위 표에서 오른쪽 노란 백로그).

게임 사운드와 관련된 백로그는 스프린트 3에서도 진행하였었습니다. 높은 우선순위의 백로그가 아니었지만, 빠르게 시작해야 부족한 사운드를 발견하고 채워나가기 용이하다고 판단했습니다. 스프린트 4에서도, 높은 우선순위의 백로그들과 병행하여 완성도를 높이는 작업을 계속할 예정입니다.

## 5. Pair Programming
게임 개발 과정에서 까다롭게 느껴지는 로직은 pair programming으로 진행하고, 나머지 태스크들은 팀원 별로 할당하여 진행할 계획입니다.
|Pair No.|Driver|Navigator|Task ID|
|-|-|-|-|
|1|변민규|안성희|75(상점)|
|2|김시현|김준서|76(게임 설정 창)|

## 6. 개인별 가용 시간 체크 및 Task 할당

### 개인별 스프린트 일정
[Schedule Sheet](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?usp=sharing)에 스프린트 4에 대한 일정을 팀원 별로 기록하였습니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/3f4e2e86-dfb3-4b84-b3ab-178ea625a40c"> <br>
<caption><strong>스프린트 4 가용 시간</strong></caption>
</div><br>

### Task 할당
개인별 가용 시간을 고려하여 task를 할당하였습니다. 스프린트 4에서 개발 시간에 여유가 있는 김분서, 변민규 팀원에게 많은 개발 시간이 예상되는 태스크가 할당되었습니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/3841ee04-c8ae-46e1-b6b9-5718c337c306"> <br>
<caption><strong>스프린트 4 태스크 할당</strong></caption>
</div><br>

## 7. 기타 논의 사항

- 최종 문서 제출을 위한 문서 작업이 필요합니다.
- 최소한의 CI에 어떤 테스트가 들어가야할 지에 대한 논의가 필요합니다.

## 8. 인증샷
<table align="center">
    <tr>
        <td><img width="500" src="https://github.com/user-attachments/assets/cd0063d0-a21f-46d6-bc87-27cd48b42112"></td>
        <td><img width="500" src="https://github.com/user-attachments/assets/dba8a3aa-1bc5-4c8f-89af-fab79c41bc3e"></td>
    </tr>
    <tr>
        <td colspan="2" align="center">스프린트 회의 겸 페어 프로그래밍</td>
    </tr>
</table>


# III. Daily Task Summarzation

## 1. Development Log
|Sprint No. | Development Log |
|-|-|
|1|[Development Log](Sprint-1-Dev-Log)|
|2|[Development Log](Sprint-2-Dev-Log)|
|3|[Development Log](Sprint-3-Dev-Log)|
|4|[Development Log](Sprint-4-Dev-Log)|

[자동화 툴](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/tree/dev/docs/dev_log)을 개발하여 로깅 작업을 자동화하였습니다. 

1. Slack App + Slack API를 이용하여 슬랙 스레드에서 댓글 fetch
2. OpenAI API를 이용하여 각 댓글을 json 형태로 파싱, 첨부파일 분리
3. Google Drive API를 이용하여 [Drive](https://drive.google.com/drive/folders/1snHeciJL7w-ONlqPt3abYS2maBswB_qn?usp=drive_link)에 업로드
4. Github API를 이용하여 개발 로그 페이지에 업로드

<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/88c75baa-2f52-419c-a58f-5f43e9088e40"> <br>
<caption><strong>Sprint 4 Development Log (일부 발췌)</strong></caption>
</div><br>

## 2. Commit & PR Log

### Sprint 1
| Task ID | Description           | Related PR/Page   | Final commit |
|:---------:|------------------------|-------------------|:--------------:|
| 1       | 스프린트 1 계획 회의     |    [Wiki Page](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-1-%EA%B3%84%ED%9A%8D-%ED%9A%8C%EC%9D%98)       |     -    |
| 2       | 에셋 - NPC             |   [PR#15](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/15)           |   [58353a2](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/15/commits/58353a28b554baa8096f0fc4b3b32b318254f302)   |
| 3       | 에셋 - 마을             |      [PR#21](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/21)       |  [365b102](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/21/commits/365b102e07e458312fd4ae41123bf6a7aaa94396)      |
| 4       | 에셋 - 상점(내부)        |      [PR#12](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/12)       |    [ad91caa](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/12/commits/ad91caaaac6a65ac9bf97cdc2347f4451463eb21)     |
| 5       | 에셋 - 던전 (내부)       |      [PR#10](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/10) <br> Merge is postponed to sprint 2       |    [b9c559c](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/10/commits/b9c559c113faf3513005cc5c46b2a44bf17e5a76)     |
| 6       | 에셋 - 도서관 (내부)     |      [PR#14](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/14)        |  [fc280ce](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/14/commits/fc280cec386c18bd97343bd2a8ae6ece35263347)    |
| 7       | 에셋 - 용사의 집 (내부)  |       [PR#10](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/10) <br> Merge is postponed to sprint 2      |   [b9c559c](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/10/commits/b9c559c113faf3513005cc5c46b2a44bf17e5a76)    |
| 8       | 에셋 - 아이템           | Postponed to Sprint 2         |       -     |
| 9       | Github Repository 설정   |  [PR#2](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/2),   [PR#7](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/7), [PR#18](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/18)        |    [7fb943a](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/18/commits/7fb943a26e25d89d2fcfff77da9017835dd89475)     |
| 10      | Github Wiki Page 작성    |   [Wiki Home](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki)        |      -     |
| 11      | Github 사용 가이드 작성   |      [Wiki Page](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Github-Usage-Guide)      |     -   |
| U-1     | 에셋 - 수동 병합         |     [PR#19](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/19)       |     [f4bf128](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/19/commits/f4bf1285f9ef71db1447dc1c0ac266204675fcc6)   |
| 12      | 스프린트 1 회고 회의     |     [Wiki Page](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-1-%ED%9A%8C%EA%B3%A0-%ED%9A%8C%EC%9D%98)       |     -     |
| U-2     | 스프린트 1 보고서 작성   |    This Page        |    -      |
|-|Merge `dev` into `main`| [PR#23](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/23) | [b1d94bc](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/23/commits/b1d94bcfa07afa8a0330e65d57ceeca96bc66e1e) |  

### Sprint 2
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

### Sprint 3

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

### Sprint 4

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

<div align="center">
<table>
    <tr align="center">
        <td>
            <img src="https://github.com/user-attachments/assets/142c7066-2089-423f-97f5-ff708b054734" width="400"/> 
        </td>
        <td>
            <img src="https://github.com/user-attachments/assets/d7a2612a-71c6-482a-aa88-e484f2e85ac3" width="400"/>
        </td>
    </tr>
    <tr align="center">
        <td>
            <strong>스프린트 1</strong>
        </td>
        <td>
            <strong>스프린트 2</strong>
        </td>
    </tr>
    <tr>
        <td>
            <img src="https://github.com/user-attachments/assets/d3a43a3d-8aed-42d3-acac-70d5f3d5494f" width="400"/>
        </td>
        <td>
            <img src="https://github.com/user-attachments/assets/be9062ef-eb25-4d7e-88ce-55ae85a0ae2a" width="400"/>
        </td>
    </tr>
    <tr align="center">>
        <td>
            <strong>스프린트 3</strong>
        </td>
        <td>
            <strong>스프린트 4</strong>
        </td>
    </tr>
</table>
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
스프린트 백로그 계획이 미숙하여 unexpected task가 자주 생성되고, 시간적으로 여유가 있어 많은 양의 백로그를 완료한 스프린트 1, 2에서는 높은 TM을 보였습니다. 반대로 스프린트 3과 4에서는 백로그 별 규모를 적절히 예상하여, 필요한 백로그들만 생성하고 완료하였습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/cb3f9787-c123-4d43-ae30-37e4217d6f1d"> <br>
<caption><strong>Sprint 4 TM</strong></caption>
</div><br>

#### Average PPHM
스프린트 1에서는 에셋만 개발하였기 때문에, 페어 프로그래밍 시간이 없습니다. 스프린트 2-4에서는 시간이 지날수록 예상한 페어 프로그래밍 시간보다 더 많은 양의 시간을 페어로 진행하였습니다. 이는 기능 개발이 복잡해지고, 시스템 간 의존성이 높아짐에 따라 독립적인 개발보다는 시스템을 담당하는 팀원들이 모여서 개발하는 것이 더 효율적이었기 때문입니다.

<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/e4fcc6f2-7d36-4b57-9267-ab5f9767f219"> <br>
<caption><strong>Sprint 4 Average PPHM</strong></caption>
</div><br>

#### Load Factor
스프린트 전반에 걸쳐 load factor는 1을 넘지 않았습니다. 이는 백로그 완료를 위해 계획한 시간보다 실제 소모한이 더 많았다는 뜻입니다. Team 11은 스프린트 전반에 걸쳐 백로그의 예상 시간을 넉넉하게 잡지 않는 경향을 보였고, 이는 단점으로 작용하여 효율적인 스프린트 진행을 막는 요소로 작용하기도 하였습니다.

<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/db1bbd33-0c07-479f-bd91-84bea8a07106"> <br>
<caption><strong>Sprint 4 Load Factor</strong></caption>
</div><br>

#### Hours Per Member
PM인 박정훈, 에셋을 담당한 안성희는 non-programming hours가 상대적으로 높고, 다른 팀원은 programming hours가 높은 것을 확인할 수 있습니다.
<div align="center">
<img width="500" src="https://github.com/user-attachments/assets/48fa9ac4-b1ea-4529-b9eb-9fb2374e307f"> <br>
<caption><strong>Sprint 4 Hours Per Member</strong></caption>
</div><br>

# IV. Design Pattern
Team 11의 Rebirth 프로젝트에 적용한 디자인 패턴을 설명합니다. 코드를 모듈 단위로 관리하고 있기 때문에, 디자인 패턴 별로 나누어 설명하는 것보단 모듈 단위마다 적용한 디자인 패턴을 설명하는 것이 더 적합하다고 판단하여 모듈 단위로 섹터를 구분하였습니다. 이 페이지에서 기술하는 코드에 대한 전체 UML은 [여기](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/dev/docs/UML.svg)에서 확인할 수 있습니다.

## 0. Script Structure
Design Pattern 설명에 앞서 Rebirth 프로젝트의 "용사 어쩌구 게임"에서 사용되는 코드의 계층 구조를 간략히 설명합니다.
```
Scripts
├─Base # SingletonManager.cs와 같은 게임 구현에 핵심이 되는 코드들
├─Camera # 카메라 제어 관련 코드
├─Character # 캐릭터 움직임/상호작용/애니메이션
├─Dialogue # 대화 시스템
│  ├─Base
│  ├─Conditions
│  ├─Editor
│  ├─Nodes
│  └─Options
├─GameState # 움직임 여부, 화면 잠금 여부 등 게임 상태 전반
├─Interfaces # SOLID를 위한 인터페이스들
├─Inventory # 인벤토리 시스템
│  └─Item
│      ├─InventoryItem
│      └─WorldItem
├─MainMenu # 메인 메뉴 UI
├─NPC # NPC 관리
├─Quest # 퀘스트 시스템
├─Save # 저장 및 복원 시스템
│  └─Data
└─SceneTransition # 차원 변환, scene간 이동
```
## 1. Character System
```
Assets/Scripts/Character/*
```
<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/fb73cf36-7593-4579-9dd8-1a83f4d0a5f8"> <br>
<caption><strong>Character System UML</strong></caption>
</div>

RPG 게임의 특징을 갖는 "용사 어쩌구 게임"의 특성 상, 캐릭터가 움직이고, 게임 내 오브젝트와 상호작용하는 등 "캐릭터"라는 오브젝트가 담당하는 코드가 비대해지기 쉽다고 판단하였습니다. 이에 캐릭터를 제어하는 코드 간의 의존성을 줄이고, 추후 오디오 등의 새로운 기능이 추가되었을 때 확장을 용이하게 하는 데에 초점을 두어 코드를 작성하였습니다.

### 1.1. SOLID - SRP
각 `Character`는 움직임, 상호작용, 애니메이션에 직접적으로 관여하지 않습니다. `Character`는 단지 `inputHandler`로부터 사용자 입력을 받아 `characterMovement`, `characterInteract`, `characterAnimation`의 메소드를 호출함으로써 해당 기능을 위임합니다.

```csharp
// Scripts/Character/Character2D.cs
public class Character2D : MonoBehaviour
{
    private CharacterMovement2D characterMovement;
    private CharacterInteract2D characterInteract;
    private CharacterAnimation2D characterAnimation;
    private IInputHandler inputHandler;
    ...
    void HandleMovement()
    {
        ...
        Vector3 moveInput = inputHandler.GetMoveInput(); // get input from inputHandler
        characterMovement.Move(moveInput); // delegate movement to characterMovement
        characterAnimation.PlayMoveAnimation(moveInput); // delegate animation to characterAnimation
    }
}
```
이를 통해, `Character`는 사용자 입력과 객체 제어를 연결하고, 위임받은 클래스는 실제로 객체를 제어하면서 단일 책임 원칙(SRP)를 지향합니다. 또한, 추가로 `CharacterAudio`와 같은 추가적인 기능이 도입되었을 때, `Character` 클래스는 최소한의 코드 수정만으로 기능을 확장할 수 있습니다.

### 1.2. SOLID - DIP
사용자 입력을 얼마나 정교하게 받는 지는 게임 만족도에 있어서 결정적입니다. 이를 위해선 디테일한 구현이 필요한데, 현재 스프린트 2에서는 필수 기능 구현에 대한 우선순위가 더 높았습니다. 이에, 객체 제어가 `InputHandler`의 구현(concretion)에 영향을 받지 않도록 interface로 추상화하였습니다.

```csharp
// Scripts/Interfaces/IInputHandler.cs
public interface IInputHandler
{
    Vector3 GetMoveInput();
    Quaternion GetViewRot();
    bool IsJumpRequested();
    bool IsInteractRequested();
}
```
2D와 3D 객체의 경우 사용하는 축이 달라 `InputHandler`를 다르게 구현하여야 하는데, 이 과정에서 역시 인터페이스인 `IInputHandler`를 통해 게임 내 환경에 영향을 받지 않고 일관된 방식으로 객체를 제어할 수 있습니다.

<div align="center">
<img width="300" src="https://github.com/user-attachments/assets/4269fc98-bee5-4432-8141-39401d057e71"> <br>
<caption><strong>InputHandler UML</strong></caption>
</div>

### 1.3. 기타 고려 사항
#### `Character2D`와 `Character3D`의 Superclass
위와 같이 클래스를 구성하는 과정에서, `Character2D`와 `Character3D`를 `CharacterBase` 등의 상위 클래스로 묶어 관리하려는 시도가 있었습니다. 하지만 2D 객체의 경우 3D와 달리 점프 기능과 마우스 입력을 통한 시점 변환이 존재하지 않습니다. `HandleMovement`와 같은 공통된 메소드는 하나로 관리할 수 있지만, `Character3D`의 경우 `HandleRotation`, `HandleJump`와 같은 메소드와 다른 계층에 존재하는 것이 어색하게 느껴져 따로 관리하기로 결정하였습니다.

#### ISP 미준수
`IInputHandler`는 3D 환경에서만 사용하는 `GetViewRot`과 `IsJumpRequested` 메소드를 보유하고 있습니다. 이는 ISP(Interface Segregation Principle)에 위배되는 설계입니다. 지금은 2D 화면이 탑다운 뷰로 고정이지만(시점 변환, 점프 불필요), 추후에 미니게임 등의 컨텐츠가 추가되면서 2D 환경에서도 해당 기능이 필요할 수 있다고 판단하여 현 설계를 유지하였습니다.

## 2. Interactable Object
"용사 어쩌구 게임"에는 플레이어가 객체와 상호작용하는 상황이 잦습니다. 아이템을 습득하거나, NPC에게 말을 걸거나, 포탈을 통해 다른 맵으로 이동하는 상황이 대표적인 예시입니다. 해당 상황을 일관성 있게 관리하고, 추후에 상호작용이 필요한 객체를 추가할 때 확장이 편하도록 코드를 설계하였습니다.
### 2.1. SOLID - OCP
```csharp
// Scripts/Interfaces/IInteractable.cs
public interface IInteractable
{
    void Interact();
    void OnFocus();
    void OnDefocus();
}

// Scripts/Character/CharacterInteract3D.cs
public class CharacterInteract3D : MonoBehaviour
{
    private IInteractable currentInteractable;
    ...
    public void TryInteract()
    {
        if (currentInteractable != null)
        {
            currentInteractable.Interact(); // does not depend on which interactable is
        }
    }
}

```
저희 게임에는 `NPC`, `Portal`, `WorldItem` 총 3종류의 상호작용한 객체가 존재합니다. 이 객체를 `IInteractable` 인터페이스로 추상화하여, `CharacterInteract`에서는 상호작용하는 대상의 종류에 의존하지 않고 일관성 있게 상호작용할 수 있습니다. 아직 구현되지 않았지만, 마법진이나 우물 등 상호작용이 필요한 객체는 계속 추가될 예정입니다. 추후 개발 진행에 있어서도 단순히 `IInteractable`을 상속하는 객체를 scene에 배치하면 캐릭터와의 상호작용이 가능하기 때문에, 확장 또한 손쉽게 가능합니다.

<div align="center">
<img width="600" src="https://github.com/user-attachments/assets/c96dff37-a4ab-404f-9286-e6b42d3e51de"> <br>
<caption><strong>Interactable System UML</strong></caption>
</div>

## 3. System Managers - Singleton Pattern
Scene 간 이동 기능이 존재하기 때문에 게임 상태에 대한 일관성이 중요했습니다. 이에 `Manger` class에 Singleton Pattern과 `DontDestroyOnLoad`을 적용하여 centralized system management를 지향하였습니다. 다만 게임 진행에 필요한 시스템이 많아질 수록, 이를 관리하기 위한 `Manager` class 역시 많아졌기에 `SingletonManager<>`로 추상화하여 관리하였습니다.

```csharp
// Scripts/Base/SingletonManager.cs
public abstract class SingletonManager<T> : MonoBehaviour where T : SingletonManager<T>
{
    private static T _instance;
    public static T Instance
    {
        get
        {
            if (_instance == null)
            {
                // create new singleton instance
            }
            return _instance;
        }
    }

    protected virtual void Awake()
    {
        if (_instance == null)
        {
            _instance = this as T;
            DontDestroyOnLoad(gameObject);
        }
        else if (_instance != this)
        {
            Destroy(gameObject);
        }
    }
}

// Singleton Managers Example
public class GameStateManager : SingletonManager<GameStateManager> {...}
public class InventoryManager : SingletonManager<InventoryManager> {...}
...
```
Generic Type을 가진 `SingletonManager<>`을 통해, 기능 추가 시 마다 Singleton Pattern을 위한 인스턴스 설정 과정을 생략하도록 설계하였습니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/496ce7c0-3187-42d5-88ae-831f9facc904"> <br>
<caption><strong>Managers UML</strong> <a href="https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/dev/docs/UML.svg">(Full UML)</a></caption>
</div>

## 4. Dialogue System
대화 시스템을 설계하는 데에 있어서 가장 초점을 둔 것은 **유연함**이었습니다. 대화의 가능한 조합이 방대하고, 기획한 시나리오를 모두 포함함과 동시에 게임 개발을 진행함에 있어서 추가될 수 있는 잠재적인 대화 시나리오들 역시 유연하게 확장할 수 있는 설계가 중요했습니다. 특히, 대화는 퀘스트 시스템과도 밀접하게 연관되어있기 때문에, 상호 의존성을 줄이고 최대한 독립된 모듈로 만드는 것에 집중하였습니다. 

### 4.1. Node-Based Dialogue System - Motivated by Composite Pattern
대화에는 다양한 종류가 있습니다. 단순히 "다음"버튼을 통해 넘어가는 대화, 사용자에게 선택을 묻는 대화, 내부 게임 상태 (플레이어 레벨 등)에 의해 분기하는 대화 등이 그 예시입니다. 유연한 대화 시스템을 위해 Node 기반의 대화 시스템을 설계하였습니다. 대화 시작 노드로부터 이동하는 graph 구조를 띠고 있기 때문에 Composite Pattern에서 착안하여, 모든 Node를 **동일한 인터페이스**로 접근가능하도록 설계하였습니다.

```csharp
// Scripts/Dialogue/Base/*
public class DialogueNode : ScriptableObject
{
    public string nodeID;
    public string dialogueText;
    public List<DialogueOption> options = new List<DialogueOption>();
    ...
}

public class DialogueOption
{
    public string optionText;
    public DialogueNode nextNode;
    public DialogueNode fallbackNode;
    public List<DialogueCondition> conditions;
    public UnityEvent onSelectActions;
    public bool AreConditionsMet() {...}
}

// abstract class, since inteface cannot inherit ScriptableObject
public abstract class DialogueCondition : ScriptableObject 
{
    public abstract bool IsMet();
}
```

대화 시스템을 위해 세 종류의 기본 클래스를 설계하였습니다.
1. `DialogueNode`: 대화를 담은 노드입니다. **사용자 입력**에 의해 `options` 중 하나로 분기합니다.
2. `DialogueOption`: **게임 내부 상태를 테스트**하는 `conditions`에 의해 `nextNode` 또는 `fallbackNode` 중 하나로 분기합니다.
3. `DialogueCondition`: 레벨, 아이템 보유 여부 등 게임 상태를 테스트하는 조건 클래스입니다.

다양한 종류의 노드, 옵션, 조건들은 위의 클래스를 상속받아 각자의 특성에 맞게 메소드를 구현하며 동일한 인터페이스 내에서 동작합니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/c1933b90-593a-4546-a9cd-573eb62e8dd2"> <br>
<caption><strong>Dialogue System UML(DialogueOptions 생략)</strong> <a href="https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/dev/docs/UML.svg">(Full UML)</a></caption>
</div>

### 4.2. SOLID - OCP
유연한 대화 설계를 위해 OCP Principle을 적극 활용하였습니다.

`DialogueManager`는 시작 노드의 종류에 관계없이 `DialogueUI`에게 해당 노드를 전달하여 대화를 시작할 수 있습니다. 또한, 사용자의 입력에 의해 특정 `DialogueOption`이 선택되었을 때에도 ,`DialogueCondition.AreConditionsMet()`이라는 일관된 메소드을 통해 조건에 따라 다음 노드로 옮겨갈 수 있습니다.
```csharp
// Scripts/Dialogue/DialogueManager.cs
public class DialogueManager : SingletonManager<DialogueManager>
{
    ...
    public void SelectOption(DialogueOption selectedOption)
    {
        ...
        if (selectedOption.AreConditionsMet()) // Only call interface
        {
            TransitionToNode(selectedOption.nextNode);
        }
        else
        {
            TransitionToNode(selectedOption.fallbackNode);
        }
        DisplayCurrentDialogueNode();
    }
}

// Scripts/Dialogue/Base/DialogueOption.cs
public class DialogueOption
{
    ...
    public bool AreConditionsMet()
    {
        foreach (DialogueCondition condition in conditions)
        {
            if (!condition.IsMet()) // Only call interface
            {
                return false;
            }
        }

        return true;
    }
}
```

#### 설계에 대한 부가 설명
대화 노드에는 수락/거절과 같은 ***사용자 입력***만 필요한 노드가 있고, 사용자 입력은 필요 없는데 레벨 등의 ***게임 상태***이 필요한 노드 역시 존재합니다. 이들을 동일한 인터페이스로 관리하기 위하여 `AlwaysTrueCondition`과 `AlwaysTrueOption`을 이용하였습니다.
- 사용자 입력만 필요한 노드: 각 `AlwaysTrueOption`을 통해 게임 상태를 확인하지 않고 다음 노드로 전이

```csharp
// Scripts/Dialogue/Nodes/OptionsDialogueNode.cs
// 사용자 입력만 필요한 노드
public class OptionsDialogueNode : QuestDialogueNode
{
    [SerializeField] private List<TextNodePair> textNodePairs = new List<TextNodePair>();

    private void OnEnable()
    {
        options.Clear();

        foreach (TextNodePair pair in textNodePairs)
        {
            DialogueOption option = new AlwaysTrueOption() // 게임 상태를 확인하지 않음 (AlwaysTrueCondition을 내장)
            {
                optionText = pair.optionText,
                nextNode = pair.nextNode
            };

            options.Add(option);
        }
    }
}
```
- 게임 상태만 필요한 노드: 하나의 `DialogueOption`으로 전이하여 `conditions`에 의해 분기
```csharp
// Scripts/Dialogue/Node/ConditionDialogueNode.cs
// 게임 상태 체크만 필요한 노드
public class ConditionsDialogueNode : DialogueNode
{
    public DialogueNode conditionMetNextNode;
    public DialogueNode conditionNotMetNextNode;
    public List<DialogueCondition> conditions;

    private void OnEnable()
    {
        options.Clear();

        DialogueOption option = new DialogueOption // 한 개의 노드를 내장. DialogueConditions에만 의존하여 분기
        {
            optionText = "Continue",
            nextNode = conditionMetNextNode,
            fallbackNode = conditionNotMetNextNode,
            conditions = conditions
        };

        options.Add(option);
    }
}
```

## 5. Inventory System
인벤토리 시스템은 Scene에서 아이템을 획득하게 되면 해당 아이템이 가지고 있던 ItemData가 InventoryManager에 전달되고, 그 ItemData를 기반으로
데이터의 관리와 UI 렌더링이 이뤄지게 됩니다. 이 때, UI 렌더링 과정에서 InventoryItem 객체를 생성해서 보여주기때문에 사용자 화면에서 아이템이 표시되게 됩니다.
그렇기때문에 이 다량의 AddItem, RemoveItem을 해야하는 상황에서 InventoryItem 객체가 계속 생성/제거되어야 합니다. 특히 전체 InventoryUI를 다시 렌더링해야하는
상황에서 너무 많은 부하가 걸릴 수 있다고 판단했습니다.

```c#
using UnityEngine;

[CreateAssetMenu(fileName = "New Item", menuName ="Item/Create New Item")]
public class ItemData : ScriptableObject
{
    public string itemName;
    public string description;
    public Dimension dimension;
    public Sprite icon;
    public GameObject prefab;
}

```

```c#
using UnityEngine;
using UnityEngine.UI;

public class InventoryItem : MonoBehaviour
{
    public ItemData itemData;
    private Image itemIcon;
    private ItemDragHandler itemdragHandler;
    private ItemPointerHandler itemPointerHandler;

    private void Awake()
    {
        itemIcon = GetComponent<Image>();
        SetupComponents();
    }

    private void SetupComponents()
    {
        itemdragHandler = GetComponent<ItemDragHandler>();
        itemPointerHandler = GetComponent<ItemPointerHandler>();
    }

    public void Initialize(ItemData data)
    {
        SetupComponents();
        itemData = data;
        itemIcon.sprite = data.icon;
        itemdragHandler.itemData = data;
        itemPointerHandler.itemData = data;
    }
}

```

### 5.1 Object Pool Pattern
이렇게 오브젝트가 계속해서 생성 제거되어야하는 상황에서 큰 부하를 막기 위해 저희는 Object Pool Pattern을 적용하기로 하였습니다.
Object Pool Pattern을 적용하게되면 초기에 Instantiate()을 통해서 여러 개의 객체를 생성하지만 RemoveItem이 불리는 것과 같은 상황에서
객체의 자원을 해제하지않고 itemPool에 반환함으로써 추후 다시 Instantiate() 없이 이미 생성된 객체를 사용할 수 있어 효율적인 데이터 관리가 가능합니다.

```c#
using System.Collections.Generic;
using UnityEngine;

public class InventoryItemPool : MonoBehaviour
{
    [SerializeField] private GameObject inventoryItemPrefab;
    private Queue<GameObject> itemPool = new Queue<GameObject>();

    public GameObject GetItem()
    {
        if (itemPool.Count > 0)
        {
            GameObject item = itemPool.Dequeue();
            item.SetActive(true);
            return item;
        }
        return Instantiate(inventoryItemPrefab);
    }

    public void ReturnItem(GameObject item)
    {
        item.SetActive(false);
        itemPool.Enqueue(item);
    }
}

```

## 6. Save System
### 6.1. Observer Pattern
저장 복원을 관리하는 `SaveManager`에서는 `event` 기반의 observer pattern을 활용하였습니다. Status를 persistent하게 관리할 필요가 있는 inventory, quest, scene data 등을 관리하는 Manager object들은 생성 시에 `SaveManger.save`와 `SaveManger.load`를 subscribe하고, `SaveManger`는 주기적으로 해당 `event`들을 invoke함으로써 notify합니다.

```csharp
public class SaveManager : SingletonManager<SaveManager>
{
    public static event System.Action save;
    public static event System.Action load;
    ...
}

public class InventoryManager : SingletonManager<InventoryManager>
{
    ...
    protected override void Awake()
    {
        ...
        SaveManager.save += SaveInventory; // subscribe
        SaveManager.load += async () => await LoadInventoryAsync(); // subscribe
        ...
    }
...
}
```

## 7. Other Features
### 7.1. UI Components - SRP
`SingletonManager`는 게임 상태에 변경에 대한 API만 구현하여 제공하고 (ex. 아이템 습득, 퀘스트 수락 등), 실제 유저가 경험하는 UI와 관련된 부분은 시스템마다 UI Component를 구현하여 해당 객체에게 위임하였습니다.
```csharp
public class InventoryManager : SingletonManager<InventoryManager>
{
    [SerializeField] private InventoryUI inventoryUI;
    ...
    public void AddItem(ItemData item)
    {
        inventoryData.AddItem(item);
        inventoryUI.RefreshInventoryDisplay(); // delegate UI to UI component
    }
}
```
#### 고려 사항
현재는 대화, 퀘스트, 인벤토리 등 시스템마다 UI 구현을 위한 interface가 달라 UI Component를 일관성있게 관리하고 있지 않습니다. 추후 코드 리팩토링을 통해 공통된 interface를 설계하고, DIP를 지향할 예정입니다.

### 7.2. Character Status System - Observer
체력, 돈 등 character status를 관리하는 manager object는 `event`를 정의하여, 해당 값이 바뀔 때마다 UI component에게 notify합니다.
```csharp
public class CharacterStatusManager : SingletonManager<CharacterStatusManager>
{
    public int Health { get; private set; }
    public event Action<int> OnHealthChanged;

    // Money-related variables
    public int Money { get; private set; }
    public event Action<int> OnMoneyChanged;
    ...
}
```

### 7.3. Inventory System
#### InventoryData - Adapter
`InventoryManager`와 `InventoryUI`는 `InventoryData`를 매개로 소통하지만, 실제 아이템인 `ItemData`는 `List`형태로 관리되고 있습니다. `InventoryData`는 둘의 Adapter와 유사한 역할을 합니다. 추후에 시스템 별 데이터를 추상화하는 `Data`와 같은 인터페이스가 설계되었을 때, adapter로서의 역할이 강화될 수 있습니다.
#### InventoryItem DragHandler : SRP & Adapter
현재 인벤토리 안에 존재하는 `InventoryItem`은 더 나은 사용자 경험을 위해 드래그 & 드롭이 가능합니다. 이를 위해 `InventoryItem`은 드래그를 위한 기능 구현을 `dragHandler`로, 마우스 포인터와 관련된 기능은 `itemPointerHandler`로 위임합니다.
```csharp
public class InventoryItem : MonoBehaviour
{
    private ItemDragHandler dragHandler;
    private ItemPointerHandler itemPointerHandler;
    ...
}
```
`ItemDragHandler`와 `ItemPointerHandler`는 `abstract class`인 `DragHandler`와 `PointerHandler`를 구현합니다. 이 두 클래스는 Unity system의 `IPointerEnterHandler`, `IPointerExitHandler` 등 interface와 저희 게임 내 class 간의 adapter 역할을 합니다.

## 7. 추가하고자 하는 설계
### 7.1. NPC와 Quest의 의존성 분리
현재는 `NPC`는 하나의 `QuestNodes` 객체를 가지고 있고, `DialogueManager`는 NPC에 지정된 `QuestNodes.questData`의 `QuestStatus`를 `QuestManager`에게 질의하여, 상태에 맞는 대화 노드에서 대화를 시작합니다.
<div align="center">
<img width="700" src="https://github.com/user-attachments/assets/ed142963-fc6d-484d-ba78-b808c17f09c4"> <br>
<caption><strong>NPC & QuestNodes UML</strong></caption>
</div>
<br>

```csharp
// Scripts/Dialogue/DialogueManager.cs
public class DialogueManager : SingletonManager<DialogueManager>
{
    private DialogueNode GetDialogueNodeFromNPC(NPC npc)
    {
        QuestData relatedQuest = npc.questNodes.questData;
        QuestStatus questStatus = QuestManager.Instance.GetQuestStatus(relatedQuest); // query to QuestManager

        DialogueNode startingNode = npc.questNodes.GetQuestNodeOrDefault(questStatus); // startingNode depends on quest status
        startingNode.conversationNpcName = npc.npcName;
        return startingNode;
    }
}
```

`NPC`와 퀘스트 시스템 간의 의존성을 낮추기 위해 `GetdialogueNodeFromNPC` 메소드를 `GetDialogueNode` 메소드로 추상화하여 오버로딩하고, 적절한 디자인 패턴을 통해 여러 경로에서 오는 `QuestData`를 유연하게 대응하는 퀘스트 시스템을 설계할 예정입니다.

# V. Tests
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

# VI. Refactoring
Team 11의 프로젝트 과정에서 진행한 코드/에셋 리팩토링에 대해 설명합니다.

# 1. 인벤토리 시스템 리팩토링
기존 인벤토리 시스템의 구조와 기능을 개선한 새로운 코드 버전을 분석하고 평가한 결과를 정리한 것입니다.
기존 코드의 한계를 설명하고, 개선된 기능과 새로운 로직을 체계적으로 설명하여 유지보수성과 확장성, 그리고 사용자 경험(UX)에 미치는 영향을 평가합니다.

## 1.1. 기존 코드의 문제점

기존 인벤토리 시스템은 다음과 같은 문제점을 가지고 있었습니다:

- 단순 리스트 의존: 아이템이 리스트에 저장되었기 때문에 위치 관리와 시각적 배치가 복잡하고 비효율적이었습니다.
- 드래그 앤 드롭 기능 부족: 드래그 앤 드롭 시 아이템의 위치 변경이나 교환이 지원되지 않았습니다.
- 퍼포먼스 이슈: 아이템 오브젝트가 계속 생성되고 파괴되어 성능 저하의 원인이 되었습니다.
- 유지보수의 어려움: UI 로직과 데이터 관리 로직이 혼재되어 코드의 가독성이 낮고 수정이 어려웠습니다.

이러한 문제를 해결하기 위해 GridCell 기반의 셀 관리, 드래그 앤 드롭 시스템 강화, 오브젝트 풀링 도입 등의 개선이 이루어졌습니다.

## 1.2. 주요 개선사항 및 새로운 로직

### 1.2.1. GridCell 도입 (셀 기반 관리)

기존의 단순 리스트 기반 관리를 대체하기 위해 GridCell 클래스를 도입했습니다.

기능:

1. AddItem(GameObject obj): 셀에 아이템 추가 및 위치 설정.
2. RemoveItem(): 셀에서 아이템 제거.
3. IsEmpty(): 셀이 비어있는지 확인.

새로운 로직:

셀마다 아이템을 관리하여 드래그 앤 드롭 동작이 셀 단위로 이루어집니다.

빈 셀을 찾아 자동으로 아이템을 배치하거나, 기존 아이템과 교환하는 로직이 추가되었습니다.

```cpp
public void SwapItemsWithTargetCell(GridCell targetCell)
{
	GameObject thatObj = targetCell.inventoryItemObj;
	targetCell.AddItem(this.inventoryItemObj);
	this.AddItem(thatObj);
}
```

장점: 아이템의 위치 관리가 간편해지고, UI와 데이터 로직이 분리되어 유지보수가 쉬워졌습니다.

### 1.2.2. 드래그 앤 드롭 시스템 강화

기존 코드에서는 드래그 앤 드롭 동작이 제한적이었으나, ItemDragHandler에 새로운 로직을 추가하여 기능을 강화했습니다.

새로운 로직:

인벤토리 내부 드래그: 셀 간 아이템 교체.

인벤토리 외부 드롭: 2D와 3D 환경에 따라 아이템을 월드에 배치.

복구 로직: 드래그 실패 시 원래 위치로 아이템을 복원.

```cpp
private void HandleDropOutsideInventory(PointerEventData eventData)
{
	Vector3? spawnPosition = CalculateSpawnPosition(eventData);
	if (spawnPosition.HasValue)
	{
		Instantiate(itemData.prefab, spawnPosition.Value, Quaternion.identity);
		InventoryManager.Instance.RemoveItem(itemData, gameObject);
		Destroy(gameObject);
	}
	else
	{
		ResetToOriginalCell();
	}
}
```

장점: 직관적인 드래그 앤 드롭 경험을 제공하고, 오류를 최소화했습니다.

### 1.2.3. 오브젝트 풀링 도입

아이템 오브젝트를 효율적으로 관리하기 위해 InventoryItemPool 클래스를 도입했습니다.

새로운 로직:

아이템 오브젝트를 미리 생성하고 비활성화하여 재사용.

비활성화된 아이템은 풀에 저장되고 필요 시 재활용됩니다.

```cpp
public GameObject GetItem()
{
	if (itemPool.Count > 0)
	{
		GameObject item = itemPool.Dequeue();
		item.SetActive(true);
		return item;
	}
	return Instantiate(inventoryItemPrefab);
}
```

장점: 아이템 생성 및 파괴 비용이 줄어들어 성능이 크게 향상되었습니다.

### 1.2.4. 사용자 경험(UX) 개선

사용자 경험을 개선하기 위해 다음 기능이 추가되었습니다:

툴팁 시스템: 마우스 오버 시 아이템 정보를 표시하고, 우클릭 시 아이템을 사용할 수 있습니다.

아이템 정렬: InventoryDataContainer에 정렬 기능을 추가하여 아이템을 이름, 타입 등의 기준으로 정렬할 수 있습니다.

```cpp
inventoryDataContainer.SortItems(item => item.itemName, currentDimension);
```

## 1.3. 개선 효과

### 1.3.1. 구조적 개선

GridCell, InventoryItemPool, ItemDragHandler 등으로 역할이 분리되어 코드의 가독성과 유지보수성이 크게 향상되었습니다.

### 1.3.2. 성능 최적화

오브젝트 풀링 도입으로 불필요한 오브젝트 생성/파괴가 최소화되었으며, 시스템의 성능이 최적화되었습니다.

### 1.3.3. 사용자 경험 강화

드래그 앤 드롭, 툴팁 표시, 아이템 교체 등의 기능이 직관적으로 개선되어 사용자 만족도가 높아졌습니다.

# 2. UI/UX 리팩토링

## 2.1. 기존 UI/UX 문제점
- 시각적 일관성 부족: UI 스타일이 서로 다른 두 가지 방향성을 따르고 있었습니다. 일부 UI는 픽셀 아트 스타일을 사용하여 레트로 느낌을 강조하는 반면, 일부 UI는 3D 게임의 메탈릭하고 사실적인 디자인을 따르고 있었습니다.
- 시각적 퀄리티 부족: UI 요소(텍스트, 버튼, 아이콘 등)의 크기와 배치가 일관되지 않았습니다.텍스트는 비율에 맞지 않아 가독성이 떨어졌고,이미지나 그래픽 요소가 UI에 과도하게 크거나 작게 들어가 있어 어색한 레이아웃을 형성.

## 2.2. 주요 개선 목표
- 디자인 통일성 확보: 다양한 UI 요소들을 모두 2D 픽셀 아트의 스타일을 따르도록 변경하여, 디자인의 통일성을 확보하고자 하였습니다.
- 시각적 품질 향상: 요소 크기, 비율, 배치를 조정하여 시각적 매력도와 가독성 강화하고자 하였습니다.

## 2.3. 주요 개선 사항
### 2.3.1. 퀘스트 UI
<img height="240" alt="image" src="https://github.com/user-attachments/assets/e4dcf0e6-34b8-4b6b-91cf-5575e5bdeb91" />
<img height="240" alt="image" src="https://github.com/user-attachments/assets/e8e1b665-272b-4a90-9071-23f3990d5f00" />
(변경 전 / 변경 후)


- 디자인 스타일 통일성 향상: 게임의 전체적인 환경(low-poly 3D 및 2D 픽셀 그래픽)과 잘 어울리는 디자인을 적용하여 시각적 일관성을 강화했습니다. UI 요소(텍스트 상자, 테두리, 제목 배너 등)가 게임 세계의 그래픽 스타일과 조화를 이루어 몰입감을 높였습니다.
- 기능적 명확성 증가: 퀘스트 상단에 배치된 "QUEST" 배너가 퀘스트 화면임을 직관적으로 알리며, UI의 기능을 명확히 했습니다.

### 2.3.2. 설정창 UI
<img height="200" alt="image" src="https://github.com/user-attachments/assets/c226cc2b-2796-4345-98f2-ac54a7246bd2" />
<img height="200" alt="image" src="https://github.com/user-attachments/assets/fd18a5bb-d5fb-4133-8830-87fad25ccebb" />
(변경 전 / 변경 후)


- 디자인 스타일 통일성 향상: 게임의 전체적인 환경(low-poly 3D 및 2D 픽셀 그래픽)과 잘 어울리는 디자인을 적용하여 시각적 일관성을 강화했습니다. 
- 기능적 명확성 증가: 상단에 배치된 "Setting" 배너 및, "Control" 등의 제목을 붙여 UI의 기능을 명확히 했습니다.
- 더 많은 정보 제공: 조작키 설정 정보를 포함하여 사용자에게 명확한 기능 제공했습니다.

### 2.3.3. 상점 UI
<img height="300" alt="image" src="https://github.com/user-attachments/assets/9e3e2230-b562-4f0a-a6ec-3f8b75ffd797" />
<img height="300" alt="image" src="https://github.com/user-attachments/assets/92238ad5-a7bf-4981-94bd-35cce6da6dd1" />

(변경 전 / 변경 후)

- 디자인 스타일 통일성 향상: 게임의 전체적인 환경(low-poly 3D 및 2D 픽셀 그래픽)과 잘 어울리는 디자인을 적용하여 시각적 일관성을 강화했습니다. 
- 배경과 텍스처의 정돈: 첫 번째 UI에서는 텍스처와 아이템 간 여백이 불규칙했지만, 변경된 UI는 각 요소의 배치가 간격과 비율을 유지하여 깔끔합니다.

## 2.4. 개선 효과

**1. 일관된 디자인으로 시각적 몰입감 향상**
- 통일된 픽셀 아트 스타일과 게임 테마와 조화를 이루는 UI 디자인이 적용되어, 사용자에게 시각적으로 더 몰입감 있는 경험을 제공합니다.
- 텍스처와 색상이 정돈되어 UI가 게임 세계의 일부분처럼 느껴지며, 몰입감을 방해하는 요소가 제거되었습니다.

**2. 정보 탐색 및 전달의 명확성 증가**
- **단순화된 레이아웃**과 적절한 여백, 크기 조정을 통해 사용자들이 필요한 정보를 빠르게 찾고 이해할 수 있습니다.
- 텍스트와 아이콘의 크기와 비율이 개선되어 가독성이 높아졌으며, 구매 버튼과 가격 정보가 명확히 드러나 탐색 시간이 줄어들었습니다.

**3. 상호작용의 직관성 개선**
- 구매 버튼과 아이템 정보가 눈에 잘 들어오도록 설계되어 사용자가 클릭해야 할 요소를 직관적으로 파악할 수 있습니다.
- 인터페이스가 단순화되어 사용자 흐름이 매끄럽게 진행되며, 혼란을 줄이고 사용 편의성을 높였습니다.

**4. 시각적 흥미 요소와 장식 추가로 UI의 매력 강화**
- 제목 배너와 테두리 장식이 추가되어 단조로운 UI가 더 매력적이고 흥미롭게 변했습니다.
- 이러한 시각적 디테일은 단순한 정보 전달을 넘어, UI를 게임 세계관에 깊이 연결하는 역할을 했습니다.

**5. 기능성 강화**
- 볼륨 조절, 키 설정, 상점 등의 각 UI가 단순한 기능 제공을 넘어, 직관적이고 빠른 사용자 경험을 제공하도록 개선되었습니다.
- 다양한 설정과 정보를 한눈에 확인할 수 있어 사용자 만족도가 높아졌습니다.


# VII. Sprint Review

# Team 11 스프린트 1 회고 회의

<p align="right">2024.11.04. / 참석자: 전원</p>

## 1. 실제로 작업한 스프린트 백로그

최초 계획한 [스프린트 백로그](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에 더하여 5개의 백로그가 추가되었습니다. Task ID 9, 10, 11은 unexpected task에 대한 ID 컨벤션이 정립되기 전에 작성되어, 예외적으로 task ID가 다른 task와 동일합니다.

<p align="center">
<img width="450" src="https://github.com/user-attachments/assets/ad8e699f-454d-4370-a377-a561a906587d"> <br>
Sprint 1 Backlog
</p>

## 2. 스프린트 백로그 피드백

### 3D 맵 빌딩
예상했던대로 2D 맵 빌딩을 위한 에셋을 찾는 것보다 3D 맵 에셋을 찾는 것이 더 용이했습니다. 다만, 마을 맵에 배치한 건물(용사의 집, 상점, 도서관, 던전)의 외곽과 실제 내부의 분위기를 일치할 필요가 있습니다. 

<div align="center">
<table>
    <tr>
        <td align="center"><img width="300" src="https://github.com/user-attachments/assets/b15fc01a-d264-45db-85b2-15ed2d07a096"></td>
        <td align="center"><img width="270" src="https://github.com/user-attachments/assets/349a5a2e-8cc4-4643-8a11-8398ce6335b0"></td>
    </tr>
    <tr>
        <td align="center">마을</td>
        <td align="center">도서관</td>
    </tr>
    <tr>
        <td align="center"><img width="300" src="https://github.com/user-attachments/assets/1e86e150-2548-4b10-950b-9fd70c4b5448"></td>
        <td align="center"><img width="310" src="https://github.com/user-attachments/assets/b6bc1358-3607-45f1-9bfd-53905462d297"></td>
    </tr>
    <tr>
        <td align="center">상점</td>
        <td align="center">NPC 및 캐릭터</td>
    </tr>
    <tr>
        <td align="center"><img width="300" src="https://github.com/user-attachments/assets/2788d509-422a-44b3-8f63-3dfbf4293f99"></td>
        <td align="center"><img width="310" src="https://github.com/user-attachments/assets/335161ec-9628-426b-b737-48add8199c5b"></td>
    </tr>
    <tr>
        <td align="center">던전</td>
        <td align="center">용사의 집</td>
    </tr>
</table>
</div>

### 2D 맵 빌딩
계획 회의 당시에는 2D 에셋과 3D 에셋을 동시에 찾는 것이 충분히 가능할 것이라고 예상하였으나, 3D 에셋에 대응되는 적절한 2D 에셋을 찾는 것에 어려움을 겪었습니다. 특히, 3D 맵에 대응되는 2D 맵을 만드는 방식이 팀원마다 달라 일치할 필요가 있었습니다. 가장 먼저 시도한 방법은 3D 맵의 카메라 시점을 조정하여 **orthographic view**로 촬영하는 것이었는데 아래와 같은 문제들이 존재하였습니다.
- 카메라 시점 전환만으로는 2D 픽셀 느낌이 나지 않는다.
    - 2D / 3D 전환이 중요한 게임인 만큼, 시점 전환 시 극적인 게임 환경 변화를 주고 싶은데, 단순히 카메라 시점 변환만으로는 2D 맵으로부터 자연스럽게 3D맵을 상상하게 되어 극적인 효과를 줄 수 없다.

<p align="center">
<img width="300" src="https://github.com/user-attachments/assets/ca547f32-7303-4806-bd78-0f055148bf6c"> <br>
단순한 orthographic view의 문제점
</p>

- 시점 전환 후 캡처한 이미지를 픽셀화 도구를 사용하여 변환해도, collider 관련 문제가 존재한다.
    - 맵 내의 오브젝트들의 입체감이 사라져서, 오브젝트 뒤를 지나갈 수 없다.

<p align="center">
<img width="300" src="https://github.com/user-attachments/assets/34d68a24-3074-4142-a84f-29752dc62776"> <br>
단순한 이미지 픽셀화의 문제점
</p>

해당 문제를 해결하기 위해 스프린트 2에서는 [Image-to-Pixel](https://tezumie.github.io/Image-to-Pixel/) 툴을 이용해 2D 에셋을 생성하고, 적절한 위치에 배치하기로 결정하였습니다.

### Merge Scenes & Prefabs
모든 팀원들이 `Assets/`아래에서 바로 작업을 하다보니, 각 팀원이 날린 PR([던전 & 용사의 집](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/10), [상점](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/12), [NPC](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/15), [도서관](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/14))을 모두 `dev` 브랜치에 업로드 하였을 때 문제가 발생하였습니다. 특히, 두 팀원이 같은 에셋을 사용하는 경우 충돌을 해결하는 과정이 매우 까다로웠습니다. 


위 문제를 해결하기 위해 `U-1` task(에셋 수동 병합)을 추가하여 새로운 프로젝트에 팀원들로부터 받은 unitypackage 파일을 import하였습니다([PR](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/pull/19)). 해당 과정에서 [Unity Project를 Github로 협업 시 주의할 점](https://reonji.tistory.com/17)을 참고하여 아래와 같은 team practice를 설정하였습니다.

> - Git Repository 관리를 용이하게 하기 위해 Unity Project 디렉토리를 git repository 내의 subdirectory로 관리한다 (`Rebirth`) 
> - `./Rebirth/Assets`에 `OOO Assets` 형태로 에셋들을 분리한다. `./Rebirth/Assets/Scenes`에 scene 별로 분리한다. 
> - Conflict 방지를 위해서 다른 팀원이 동일한 scene, prefab을 수정하지 않는다. 다른 팀원의 에셋을 수정해야할 경우, 원본 파일은 그대로 두고 복사해서 복사본을 수정한다. 해당 에셋에 대한 병합은 마지막에 한 번만 진행한다.

던전과 용사의 집의 경우, asest dependency의 문제로 단기간 내에 병합이 어려워, 스프린트 2로 작업을 연기하였습니다.

### Project Management
- Fork로 인해 remote repository가 2개가 되면서 git 사용 난이도가 높아졌습니다. 이에 따라, 능률 향상을 위해 [Github 사용 가이드](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Github-Usage-Guide)를 작성하였습니다.
- 스프린트 2에서 본격적으로 코딩을 하기 전에 코드 컨벤션을 일치시키기 위해 pre-commit hook을 도입하였습니다. 다만, 아직 해당 shell script가 충분히 robust하지 않다고 판단하여, 스프린트 2가 본격적으로 시작하기 전에 스크립트를 보수하는 것을 목표로 계획하였습니다.
- PR이 늘어남에 따라, PR과 commit의 컨벤션에 대한 필요성을 느껴 템플릿을 도입하였습니다. ([PR 템플릿](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/main/.github/pull_request_template.md), [commit 템플릿](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/main/.gitmessage.txt))
- 현재 branch name에 대한 컨벤션이 존재하지 않는데, 해당 컨벤션을 만들어 통일할 필요성을 느꼈습니다.

## 3. 백로그 우선순위 조정
High-level에서 기술한 프로덕트 백로그 자체에 대한 우선순위 변화는 없습니다. 다만 기획 당시에는 스프린트 1에서 움직임과 관련된 기본 로직 구현을 완료하기로 계획하였으나, 스프린트 1 계획 회의에서 계획을 수정하여 에셋 개발에 집중하기로 결정하였으므로, 스프린트 2에서 완료해야 할 task의 수가 늘어날 수 있습니다.

스프린트 1 내에서는 project management를 위한 백로그의 우선순위가 변동되었습니다(Task ID U-1, 9, 11). Git repository 설정이 빠르게 완료되어야 개발자들이 혼동 없이 원활하게 개발할 수 있기 때문에, 이를 위한 github 가이드 작성과 github repository 설정을 높은 우선순위를 두고 진행하였습니다.

<p align="center">
<img width="500" src="https://github.com/user-attachments/assets/3590affe-0a71-428d-bf1c-57d0d042087e"> <br>
스프린트 1 & 2에서 완료하기로 계획한 프로덕트 백로그
</p>


## 4. Project Metrics
처음 수합한 가용 시간과 예상 시간, 실제 시간을 고려하여 스프린트 1을 자체 평가하였습니다. 

자세한 내용은 [스프린트 1 Task 진행 요약](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-1-Task-%EC%A7%84%ED%96%89-%EC%9A%94%EC%95%BD)에서 확인할 수 있습니다.
<p align="center">
<img width="700" src="https://github.com/user-attachments/assets/aeef4b50-714d-4f84-95fc-764543309b5e"> <br>
project metrics
</p>


## 5. 기타 논의사항
- 사용한 asset에 대한 레퍼런스를 계속 남겨두어야 합니다(무료 인증을 위해). 현재 찾은 모든 레퍼런스들을 [asset 채널](https://2024fallswppimo.slack.com/archives/C07U5MZV1RN)에 관리하고 있지만, 레퍼런스가 많아질 수록 추후 정리에 어려움이 있을 수 있으므로 선택한 레퍼런스를 관리해야 합니다.

## 6. 인증샷

<p align="center">
<img width="600" src="https://github.com/user-attachments/assets/f10472d7-b6a7-4d4b-87fb-dc441bf03c91"> <br>
</p>


# Team 11 스프린트 2 회고 회의

<p align="right">2024.11.19 / 참석자: 전원</p>

## 1. 실제로 작업한 스프린트 백로그
최초 계획한 [스프린트 백로그](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에 더하여 13개의 unexpected 백로그가 추가되었습니다. 백로그가 많은 관계로, 아래에는 몇 개의 백로그만 첨부합니다. 스프린트 2에 대한 전체 백로그는 위 링크에서 확인할 수 있습니다.

<div align="center">
<img width="800" src="https://github.com/user-attachments/assets/8024a68d-f6be-409c-adac-1a2e34d184c2"> <br>
<caption><strong>Sprint 2 Backlog</strong></caption>
</div><br>

## 2. 스프린트 백로그 피드백

### 2.1. Sprint in Sprint : Per-Scrum Task Allocation
원래 스프린트의 진행 방식은

1. 스프린트 계획 회의에서 모든 스프린트 백로그를 작성
2. 태스크 할당
3. 스크럼을 진행하며 태스크 진행 상황을 공유하고, 동적으로 우선순위 조정

으로 구성되지만, 이번 스프린트 2에서는 다음과 같은 방식으로 진행하였습니다.

1. 3-4일 주기로 스크럼 진행
2. 스크럼에서 다음 스크럼 전까지 완료할 백로그 작성 및 할당
3. 다음 스크럼에서 진행 상황을 공유 & 리뷰하고, 다음 백로그 작성

이와 같이 짧은 주기의 스크럼 기반 스프린트를 진행하게 된 이유에는 크게 두가지가 있습니다. 

먼저  **핵심 기능 간의 의존성이 높았습니다**. 스프린트 2에서는 캐릭터 움직임, 인벤토리, 대화, 퀘스트, 씬 전환 등을 구현하였습니다. 이들은 게임 플레이와 이후 스프린트 3에서 실제 컨텐츠를 구현할 때에 기반이 되는 필수 기능입니다. 하지만 캐릭터 움직임은 모든 기능에 영향을 주고, 인벤토리-대화-퀘스트는 모두 각자의 규모가 작지 않으면서도 서로 간의 의존성이 높았습니다. 백로그 간의 의존성이 낮고 병렬적으로 수행 가능한 일이 많으면 critical path가 짧아 빠르게 진행할 수 있지만, 스프린트 2에서는 그렇지 않았기에, 짧은 주기로 백로그를 재정비하며 개발하는 것이 더 효율적이라고 판단하였습니다.

또한 **태스크 계획 시간 설정에 미숙하였습니다**. 모든 백로그를 작성하고 할당하는 데에는 각 팀원이 맡게 될 태스크의 부하 정도도 고려하여야 합니다. 그러기 위해서는 Planned Hours를 합리적으로 산정하여야 하는데, 모든 팀원이 이 점에 능숙하지 않았습니다. 실제로 태스크 하나를 수행하는 데에 걸린 시간을 분석해보면, 계획한 시간보다 2~3배까지 소요된 태스크도 존재하였습니다. 대체로 태스크 완료까지의 시간을 실제보다 짧게 계획하는 경우가 잦았습니다. 스프린트 진행 도중 이 사실을 발견하고, 전체 백로그를 계획하여 오차를 누적하는 것보다 짧은 주기의 스크럼으로 그때그때 계획과 실제의 간격을 줄여나가는 것이 더 합리적이라고 판단하였습니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/1266ad7e-60b9-47bd-88b0-52d1d9983846"> <br>
<caption><strong>계획 시간과 실제 시간의 간격</strong></caption>
</div><br>

스프린트 3에서는 기본 기능 구현이 완료된 채로 컨텐츠 개발에 집중하기 때문에, 다시 스프린트 계획 시 모든 백로그를 작성 및 할당한 후, 스크럼에서는 우선순위 변경 정도의 조정만 진행할 예정입니다.

### 2.2. Development Process & Team Convention
#### Development Process
코드 규모가 커지면서 다른 팀원이 작성한 코드를 이해하는 데에 걸리는 시간이 많아지고 있습니다. 실제 개발보다 코드를 읽는 시간이 많아지는 상황을 해결하기 위해서, 스크럼 때 코드 설명을 함께 진행하자는 의견이 제안되었습니다. 스프린트 3부터는 한 태스크가 종료되면 다음 스크럼에서 해당 팀원이 간단한 코드 설명을 진행하여, 스프린트 도중 구현된 기능에 대한 팀 전체적인 이해도를 높이자는 의견이 있었고, 채택되어 다음 스프린트 때 진행하기로 결정하였습니다.

PR 당 commit 빈도에 대한 논의가 있었습니다. 여러 기능이 한 PR에 담기게 되는 경우에는, 리뷰어의 판단에 따라 일부 commit만 채택하여 병합하는 상황이 생길 수 있기 때문에, 지금보다 commit 빈도를 더 높이자는 의견이 제시되었습니다.

Scene과 Prefab을 개발할 때, 아직 해당 scene이나 prefab을 복사하지 않고 그대로 작업하는 경우가 존재하였는데, 이후 스프린트에서는 특히 작업 scene이 겹치는 경우가 잦아질 예정이므로 해당 컨벤션을 더 잘 지키자는 의견이 제시되었습니다.

#### Team Convention
[Pull Request](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/blob/dev/.github/pull_request_template.md)와 Commit template을 적용한 이후로 매 PR에 상세한 정보를 담게 되어 팀원 간 리뷰가 용이해졌습니다. 또한 태스크로 할당하기에는 규모가 작은 버그들을 [Github Issues](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/issues)에 관리하면서 태스크와 스크럼 사이 남은 시간을 효율적으로 활용하였습니다.

### 2.3. 프로젝트 에셋 & 스크립트 구조
프로젝트 구조 리팩토링을 통해 repository의 구조가 거의 확정되었습니다. 
```
├─.githooks
├─.github
├─docs
├─PlantUML
└─Rebirth
  ├─Assets
  │ ├─Item Assets
  │ ├─Scene Assets
  │ ├─ ...
  │ ├─Scripts
  │ ├─Scenes
  │ ├─Prefabs
  │ ├─ScriptableObjects
  │ └─ ...
  └─ ...
```
`.githooks`, `.github` 등 레포 관리를 위한 파일과 실제 Unity Project를 구분하기 위해 `Rebirth/`를 레포지토리 root와 구분하였고, `Assets` 폴더도 실제 에셋과 Prefab, ScriptableObjects 등 팀에서 생성한 파일을 구분하여 관리하기로 결정하였습니다.

### 2.4. Design Pattern
싱글톤 패턴 기반의 시스템 매니저들을 활용하고 있지만, 퀘스트, 대화, 인벤토리 등 시스템의 종류가 많아지면서 싱글톤 매니저의 수 역시 증가하게 되었습니다. 싱글톤 매니저를 여러 개 동시에 관리할 때 문제는 없는지, 더 좋은 설계가 있는지 논의할 필요성을 느꼈습니다.

## 3. 백로그 우선순위 조정
퀘스트 시스템과 대화 시스템의 우선순위를 높게 잡고, 스프린트 2가 시작하자마자 개발을 시작하였지만 해당 백로그를 완료하기까지 시간이 계획보다 오래걸렸습니다. 원래는 퀘스트 및 대화 시스템 구현 완료 후 이 시스템에 의존하는 백로그인 실제 퀘스트 컨텐츠 구현을 스프린트 2에서 진행할 계획이었지만, 해당 시스템의 개발 소요 시간이 늘어남에 따라 퀘스트 컨텐츠 개발은 스프린트 3에서 진행하는 것으로 변경하였습니다.

<div align="center">
<img src="https://github.com/user-attachments/assets/826a4413-560d-4e34-8e9c-c980e224154b"> <br>
<caption><strong>스프린트 3으로 연기된 대화 구현 백로그</strong></caption>
</div><br>

해당 백로그들의 스프린트 3으로 연기됨에 따라, 스프린트 3에서 계획했던 일부 백로그를 스프린트 2에서 진행하였습니다. 기본 기능 구현의 완성도가 중요함을 실감하여, 필수적인 기능에 대한 Integration Test를 스프린트 2에서 간략하게 진행하였습니다(32). 또한 게임 진행에 필요한 저장-복원 기능의 기초 구조를 스프린트 2에서 구현하였으며(29), 마을 맵의 상호작용 요소인 마법진(아이템 조합 기능) 역시 이번 스프린트에서 구현하였습니다(33). 메인 UI 구현 역시 일부 완료하였습니다(U-7)

<div align="center">
<img src="https://github.com/user-attachments/assets/aaa47917-111e-44ec-b1a9-c65c872daefa"> <br>
<caption><strong>스프린트 2에서 미리 완료한 스프린트 3 백로그</strong></caption>
</div><br>

## 4. Project Metrics
처음 수합한 가용 시간과 예상 시간, 실제 시간을 고려하여 스프린트 2를 자체 평가하였습니다.

자세한 내용은 [스프린트 2 Task 진행 요약](스프린트-2-Task-진행-요약)에서 확인할 수 있습니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/07339066-0edb-4c55-a659-d0dcdbd7e501"> <br>
<caption><strong>Sprint 2 Metrics</strong></caption>
</div><br>

## 5. 기타 논의 사항
- 에셋 출처를 기록하기 위한 에셋 페이지를 만들 예정입니다.
- 최종 발표 시기에 게임 데모를 어떻게 해야할 지에 대한 논의를 진행하였습니다. RPG 게임 특성 상 짧은 플레이 시간 내에 모든 컨텐츠를 보여줄 수 없기에, 영상으로 촬영하여 핵심 기능을 보여주고, 플레이 가이드라인을 함께 제공하여 빠르게 기능을 체험할 수 있게 하자는 의견이 있었습니다.
- 아이템 드래그 & 드롭 위치 개선이 필요하다는 의견이 있었습니다.

## 6. 개인별 피드백
- 김준서
    - 잘 됐던 점: 업무 분배가 잘 됐다. 다들 열심히 해주셨다.
    - 부족했던 점: 태스크 별로 시간을 너무 과소평가한 것 같다
- 변민규
    - 잘 됐던 점: 모든게 잘 됐다.
    - 부족했던 점: 모든게 잘 됐다(?).
- 김시현
    - 잘 됐던 점: 테스트할 때 문제없이 다 잘 됐다. 일을 많이 끝냈다.
    - 부족했던 점: 처음 계획한 것보다 추가로 해야할 일이 많아서 처음부터 다시한 적이 많았다.
- 안성희
    - 잘 됐던 점: 다들 잘 하셔서 많이 했다. 
    - 부족했던 점: 할게 생각보다 너무 많다.
- 박정훈
    - 잘 됐던 점: 프로젝트 폴더 청소된거 보니까 속이 시원하다.
    - 부족했던 점: 👽

# Team 11 스프린트 3 회고 회의

<p align="right">2024.12.02. / 참석자: 전원</p>

## 1. 실제로 작업한 스프린트 백로그
최초 계획한 [스프린트 백로그](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에 더하여 6개의 백로그가 추가되었습니다. 백로그가 많은 관계로, 아래에는 몇 개의 백로그만 첨부합니다. 스프린트 3에 대한 전체 백로그는 위 링크에서 확인할 수 있습니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/31a2a96f-1c3f-4996-b436-cb3ef40a0393"> <br>
<caption><strong>Sprint 3 Backlog</strong></caption>
</div><br>

## 2. 스프린트 백로그 피드백
### 2.1. 잘 된 부분
#### 백로그 할당
각 팀원이 하나의 시스템이나 카테고리를 전담하여 작업을 진행하였고, 높은 효율을 보였습니다.

#### 원활한 의사소통
작업 과정에 있어서 팀원들 간의 의사소통이 빠르고 빈번하였습니다. 다른 시스템에 대한 정보가 필요하여 답변을 기다리다가 작업이 지연되는 일이 적었습니다.

#### Backlog Sheet의 Description 칸 활용
기존에 백로그 태스크 제목만으로는 작업에 대한 구체적인 맥락과 내용을 파악하기 힘들었습니다. 스프린트 3에서 도입한 Task Description 칸을 적극 활용하여, 할당된 작업을 이해하고 수행하는 데에 도움을 얻었습니다.

#### 여유 시간 활용
큰 task들 간에 남는 여유 시간을 적극 활용하여, 우선순위가 낮은 메인 메뉴, 엔딩 씬 등의 task들을 추가로 완료하였습니다.

### 2.2. 잘 안된 부분
#### 구체적인 기획 문서 부족
기획 단계에서 게임에 대한 상세 사항이 명확하게 정해지지 않아, 스프린트가 진행될 수록 이로 인한 혼란이 발생하였습니다. 예를 들어, 상점에서 2D/3D 차원 별로 구매할 수 있는 아이템 목록이 문서화되지 않아, 개발자와 PM, 기획자 사이에서 의사소통 간에 혼선이 있었습니다. 또한 인벤토리 내에 동일한 아이템을 여러 개 가지고 있을 수 있는지에 대한 스펙이 정해지지 않아, 인벤토리 담당자와 상점 담당자의 아이템 구현이 서로 다른 일이 존재하였습니다.

#### 개발된 코드에 대한 공유 부족
팀원이 어떤 기능을 개발하고 `dev`에 병합할 때, 슬랙에 개발한 기능에 대한 간단한 설명과 사용법이 공지되었으면 좋겠다는 의견이 있었습니다. 계획 회의에서 스크럼 때 코드 설명 시간을 갖자고 하였지만, 실제로 제대로 실행되지 못했습니다. 

#### 테스트 부족
핵심 기능 구현이라는 태스크들의 우선순위에 밀려, 테스트와 관련된 작업이 많이 진행되지 않았습니다. 테스트 자동화까지 계획에 있었지만, 테스트 케이스 작성 및 스프린트 마감 직전 수동 테스트에 그쳤습니다.

#### PR 리뷰 지연 및 기능 간 의존성 증가
개발이 진행됨에 따라, regression test에 걸리는 시간이 길어졌고, 따라서 한 PR 당 리뷰에 걸리는 시간이 늘어났습니다. 특정 기능이 다른 기능 구현에 필요한 경우, 전체 일정이 밀리는 현상이 발생하였습니다.

#### 초기 개발로 인해 낮은 완성도
핵심 기능 구현에 집중하여, UI 크기, UX 등 불편하지만 게임 진행 자체에는 문제가 없는 요소를 미루려는 경향이 있었습니다. 스프린트 4에서 해당 작업들을 모두 진행할 예정입니다.

#### 태스트 난이도 과소평가
사운드 레퍼런스 찾기, NPC 퀘스트 작업 등이 예상한 시간보다 훨씬 오래 걸려, 태스크 할당에 지장이 있었습니다.


## 3. 백로그 우선순위 조정
#### 빠른 개발로 인한 우선순위 변동
게임 상태(퀘스트, 인벤토리, 씬 내 데이터 등) 저장 및 복원 기능이 예상보다 빨리 완료되었습니다. 이에 따라, 기존에 스프린트 중후반에 진행하는 것으로 계획하였던 NPC(47-53)나 상점(41) 등 다른 시스템 개발의 우선순위를 높여 먼저 진행할 수 있었습니다.

#### 개발 지연으로 인한 우선순위 변동
2D scene에서의 핵심 기능인 인벤토리, 아이템 습득을 스프린트 2에서 계획하였지만, 우선순위가 밀려 스프린트 3에서 진행하였습니다(41). 이에 따라 관련 2D 기능 개발이 다같이 지연되었습니다. 또한 NPC 대화 작업(47-53)이 예상보다 오래걸렸습니다. 이에 NPC 대화에 대한 전체 테스트가 스프린트 3에 수행되지 못하였습니다. 대신, 엔딩 씬 제작(71), 사운드 에셋 찾기(66) 등 3D 환경에서 독립적으로 진행할 수 있는 우선순위가 낮은 작업을 먼저 수행하였습니다.

#### 에셋 문서 우선순위 변동
개발 진행 도중에, 기능과 게임 상세 사항을 기술하는 문서의 필요성을 느꼈습니다. 따라서, 스프린트 4에서 마무리 단계에 진행하기로 계획하였던 [에셋 문서](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-11/wiki/Assets) 작성의 일부를 우선순위를 변동하여 스프린트 3 초반에 진행하였습니다. 

#### 인벤토리 리팩토링 우선순위 변동
기존에 구현되어 있던 아이템 습득에 추가하여, 아이템 사용 기능을 도입하게 되었습니다. 이에 기능 추가를 용이하게 하기 위해서 인벤토리 전체 구조를 리팩토링할 필요성을 느껴, 스프린트 4에서 계획하였던 인벤토리 시스템 리팩토링(41-43)을 스프린트 3에서 진행하였습니다.

#### UI/UX 우선순위 변동
퀘스트, 인벤토리, 대화 등 UI가 필요한 시스템에서 핵심 기능 구현에 집중하고, UI 크기, ESC키 바인딩 등 UX 개선을 위한 부분은 우선순위를 하향조정하여 스프린트 4에서 진행하는 것으로 결정하였습니다.

# Team 11 스프린트 4 회고 회의

<p align="right">2024.12.19. / 참석자: 전원</p>

## 1. 실제로 작업한 스프린트 백로그
최초 계획한 [스프린트 백로그](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에서 *용사 에셋 리팩토링*(102)을 제외한 모든 백로그를 완료하였습니다. 백로그가 많은 관계로, 아래에는 몇 개의 백로그만 첨부합니다. 스프린트 4에 대한 전체 백로그는 위 링크에서 확인할 수 있습니다.

<div align="center">
<img width="1000" src="https://github.com/user-attachments/assets/51b7ecda-cfff-45bd-a100-20bda2ee400f"> <br>
<caption><strong>Sprint 4 Backlog</strong></caption>
</div><br>

## 2. 스프린트 백로그 피드백

### 2.1. 잘 된 부분

#### 페어 프로그래밍
모든 팀원이 의견 피력에 적극적이었기 때문에, 이 장점을 극대화하기 위하여 스프린트 후반부에 모든 팀원이 한 공간에 모여 개발을 진행하였습니다. 개발하다 막히는 부분에 실시간으로 페어를 지정하면서 많은 태스크를 여러 페어가 병렬적으로 진행하였습니다. 프로그래밍 태스크에 대해서는 프로젝트의 코드 전반에 대한 지식이 많은 팀원이 조언하고, 에셋 태스크에 대해서는 에셋을 개발한 팀원이 조언하며 효율적으로 스프린트를 진행하였습니다.

#### 빠르고 유기적인 의사소통
한 공간에서 개발을 진행하여 실시간으로 의사소통이 진행되었기 때문에, 코드 간의 의존성을 빠르게 확인할 수 있었고 의사소통의 지연으로 인한 개발 지연을 최소화할 수 있었습니다.


#### 테스트 분담
스프린트 3에서 테스트가 부실하였기 때문에, 스프린트 4에서는 많은 시간을 테스트에 할애하였습니다. 시간 관계상 대부분을 End-to-end, E2E 테스트로 진행하였습니다. 이 과정에서 엣지 케이스 없이 게임 진행을 위한 happy path에 대한 테스트, 게임 플레이 도중 일어날 수 있는 엣지 케이스에 대한 테스트 등으로 테스트를 세분화하였고, 팀원 별로 분담하여 진행하였습니다.

#### 백로그 우선순위 동적 조정
스프린트 4의 백로그는 모두 필요한 내용이었지만, 우선순위는 달랐습니다. 
1. 게임 플레이 자체를 위해 필수적인 기능 구현
2. 게임 클리어를 위한 힌트, 조작 방법 툴팁 등 게임성 개선
3. UI 개선
4. 게임 플레이에 지장이 없거나, 우회하여 해결 가능한 마이너 버그 해결

위 순서로 백로그의 우선순위를 구분하였고, 해당 카테고리 내에서도 필요에 따라 우선순위를 동적으로 변경하면서 유기적으로 개발을 진행하였습니다.

### 2.2. 잘 안된 부분

#### 태스크 PR 별 코드 리뷰 부족
스프린트 후반부에 대부분의 개발을 진행하였다보니, E2E 테스트 위주로 테스팅을 진행하였습니다. 따라서 각 태스크를 `dev`에 머지하는 PR에 대해서는 회귀 테스트를 진행하지 않고, 해당 기능이 구현되었는지에 대한 기능 테스트만 진행하였습니다. 해당 기능이 `dev`에 추가됨에 따라 발생할 수 있는 기존 기능에 대한 오류는 E2E 테스트를 진행하며 해결하는 것으로 결정하고 개발을 진행하였습니다. 이는 새로운 기능이 추가될 때마다 다른 형태의 버그들을 일으켰으며, 결과적으로 개발 비용이 증가하는 결과를 낳았습니다.

#### 마이너 버그 수정 미흡
3D-2D-3D 전환 시 원래 자리로 돌아오지 않거나, 종종 맵에 끼어서 캐릭터가 탈출하지 못하는 등의 마이너한 버그가 존재하였습니다. 다만 해당 류의 버그들은 게임 플레이에 영향을 주지 않거나(전자), 우회하여 해결 가능한 버그(후자; T키를 눌러 시점 전환으로 탈출)들이었기 때문에 낮은 우선순위를 부여하였습니다. 결과적으로 스프린트 기간 내에 해결하지 못한 버그들이 존재하게 되었습니다.

## 3. 백로그 우선순위 조정
백로그의 ID는 [스프린트 백로그](https://docs.google.com/spreadsheets/d/1-_pVbyEfGjM-JUC4j-jYQNady4EYxyELXO9fU0Pp_v4/edit?gid=1533464390#gid=1533464390)에서 확인할 수 있습니다.

#### 버그 수정 태스크(105) 우선순위 변동
E2E 테스트(84)를 진행하는 도중, 예상보다 게임 플레이에 지장을 주는 오류들이 많다는 것을 확인하였습니다. 원래는 모든 기능 개발을 완료한 후 모든 팀원이 함께 E2E 테스트를 진행하려 하였으나, 해당 방법으로는 게임 진행 자체가 불가능한 상황이었습니다. 따라서 버그 수정의 우선순위를 높여 개발하였습니다. 결과적으로는 **E2E 담당**, **버그 수정 담당**, **백로그 기능 개발 담당**으로 나뉘어 병렬적으로 개발을 진행하였습니다.

#### 아이템 한글화(94)와 UI 개선(101) 간 우선순위 변동
UI를 개선하기 전에, 기존에 영어로 표시된 에셋을 한글화하는 것이 필요하다는 것을 확인하였습니다. 아이템/NPC의 텍스트가 영어일 때와 한글일 때 폰트의 분위기, 텍스트 길이 등이 달랐기 때문에, UI를 개선하기 전에 해당 사항을 먼저 반영해야했기 때문입니다. 따라서 에셋 한글화의 우선순위를 높여 먼저 진행하였습니다.

#### 백업 태스크 우선순위 변동
버그 수정(105)가 길어짐에 따라, 1~2명의 팀원이 버그 수정을 전담하게 되었습니다. 해당 태스크가 진행되는 동안, 다른 팀원들은 우선순위에 상관 없이 남은 백로그를 완료하고, 테스트를 진행하였습니다.