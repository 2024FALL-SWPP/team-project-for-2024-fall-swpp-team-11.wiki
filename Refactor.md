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
<img height="220" alt="image" src="https://github.com/user-attachments/assets/c226cc2b-2796-4345-98f2-ac54a7246bd2" />
<img height="220" alt="image" src="https://github.com/user-attachments/assets/fd18a5bb-d5fb-4133-8830-87fad25ccebb" />
(변경 전 / 변경 후)


- 디자인 스타일 통일성 향상: 게임의 전체적인 환경(low-poly 3D 및 2D 픽셀 그래픽)과 잘 어울리는 디자인을 적용하여 시각적 일관성을 강화했습니다. 
- 기능적 명확성 증가: 상단에 배치된 "Setting" 배너 및, "Control" 등의 제목을 붙여 UI의 기능을 명확히 했습니다.
- 더 많은 정보 제공: 조작키 설정 정보를 포함하여 사용자에게 명확한 기능 제공했습니다.

### 2.3.3. 상점 UI
<img height="300" alt="image" src="https://github.com/user-attachments/assets/9e3e2230-b562-4f0a-a6ec-3f8b75ffd797" />
<img height="300" alt="image" src="https://github.com/user-attachments/assets/9a31caff-4316-4688-8c2f-be8283bbfb5b" />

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

