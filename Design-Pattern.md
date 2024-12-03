# Design Pattern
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