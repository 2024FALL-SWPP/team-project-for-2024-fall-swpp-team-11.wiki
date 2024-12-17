인벤토리 시스템 리팩토링 분석 및 평가 보고서

1. 개요

본 보고서는 기존 인벤토리 시스템의 구조와 기능을 개선한 새로운 코드 버전을 분석하고 평가한 결과를 정리한 것입니다. 기존 코드의 한계를 설명하고, 개선된 기능과 새로운 로직을 체계적으로 설명하여 유지보수성과 확장성, 그리고 사용자 경험(UX)에 미치는 영향을 평가합니다.

2. 기존 코드의 문제점

기존 인벤토리 시스템은 다음과 같은 문제점을 가지고 있었습니다:

단순 리스트 의존: 아이템이 리스트에 저장되었기 때문에 위치 관리와 시각적 배치가 복잡하고 비효율적이었습니다.

드래그 앤 드롭 기능 부족: 드래그 앤 드롭 시 아이템의 위치 변경이나 교환이 지원되지 않았습니다.

퍼포먼스 이슈: 아이템 오브젝트가 계속 생성되고 파괴되어 성능 저하의 원인이 되었습니다.

유지보수의 어려움: UI 로직과 데이터 관리 로직이 혼재되어 코드의 가독성이 낮고 수정이 어려웠습니다.

이러한 문제를 해결하기 위해 GridCell 기반의 셀 관리, 드래그 앤 드롭 시스템 강화, 오브젝트 풀링 도입 등의 개선이 이루어졌습니다.

3. 주요 개선사항 및 새로운 로직

3.1 GridCell 도입 (셀 기반 관리)

기존의 단순 리스트 기반 관리를 대체하기 위해 GridCell 클래스를 도입했습니다.

기능:

AddItem(GameObject obj): 셀에 아이템 추가 및 위치 설정.

RemoveItem(): 셀에서 아이템 제거.

IsEmpty(): 셀이 비어있는지 확인.

새로운 로직:

셀마다 아이템을 관리하여 드래그 앤 드롭 동작이 셀 단위로 이루어집니다.

빈 셀을 찾아 자동으로 아이템을 배치하거나, 기존 아이템과 교환하는 로직이 추가되었습니다.

public void SwapItemsWithTargetCell(GridCell targetCell)
{
    GameObject thatObj = targetCell.inventoryItemObj;
    targetCell.AddItem(this.inventoryItemObj);
    this.AddItem(thatObj);
}

장점: 아이템의 위치 관리가 간편해지고, UI와 데이터 로직이 분리되어 유지보수가 쉬워졌습니다.

3.2 드래그 앤 드롭 시스템 강화

기존 코드에서는 드래그 앤 드롭 동작이 제한적이었으나, ItemDragHandler에 새로운 로직을 추가하여 기능을 강화했습니다.

새로운 로직:

인벤토리 내부 드래그: 셀 간 아이템 교체.

인벤토리 외부 드롭: 2D와 3D 환경에 따라 아이템을 월드에 배치.

복구 로직: 드래그 실패 시 원래 위치로 아이템을 복원.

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

장점: 직관적인 드래그 앤 드롭 경험을 제공하고, 오류를 최소화했습니다.

3.3 오브젝트 풀링 도입

아이템 오브젝트를 효율적으로 관리하기 위해 InventoryItemPool 클래스를 도입했습니다.

새로운 로직:

아이템 오브젝트를 미리 생성하고 비활성화하여 재사용.

비활성화된 아이템은 풀에 저장되고 필요 시 재활용됩니다.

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

장점: 아이템 생성 및 파괴 비용이 줄어들어 성능이 크게 향상되었습니다.

3.4 사용자 경험(UX) 개선

사용자 경험을 개선하기 위해 다음 기능이 추가되었습니다:

툴팁 시스템: 마우스 오버 시 아이템 정보를 표시하고, 우클릭 시 아이템을 사용할 수 있습니다.

아이템 정렬: InventoryDataContainer에 정렬 기능을 추가하여 아이템을 이름, 타입 등의 기준으로 정렬할 수 있습니다.

inventoryDataContainer.SortItems(item => item.itemName, currentDimension);

4. 평가 및 결론

4.1 구조적 개선

GridCell, InventoryItemPool, ItemDragHandler 등으로 역할이 분리되어 코드의 가독성과 유지보수성이 크게 향상되었습니다.

4.2 성능 최적화

오브젝트 풀링 도입으로 불필요한 오브젝트 생성/파괴가 최소화되었으며, 시스템의 성능이 최적화되었습니다.

4.3 사용자 경험 강화

드래그 앤 드롭, 툴팁 표시, 아이템 교체 등의 기능이 직관적으로 개선되어 사용자 만족도가 높아졌습니다.

5. 결론

본 리팩토링을 통해 기존 코드의 한계를 극복하고, 유지보수와 확장성이 뛰어난 시스템을 구현했습니다. 특히 GridCell 기반 관리, 오브젝트 풀링, 강화된 드래그 앤 드롭 기능은 핵심적인 개선점으로 평가됩니다. 향후 추가적으로 시각적 효과와 저장 시스템 개선을 고려하면 더욱 완성도 높은 인벤토리 시스템이 될 것으로 기대됩니다.