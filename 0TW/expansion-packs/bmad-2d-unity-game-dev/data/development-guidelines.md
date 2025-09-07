# 遊戲開發指南 (Unity, C#)

## 總覽

本文件為使用 Unity 引擎搭配 C# 進行遊戲開發建立了編碼標準、架構模式和開發實務。這些指南確保所有遊戲開發故事的一致性、效能、可維護性，並強制執行測試驅動開發 (TDD)。

## 效能哲學

遵循 Unity 的高效能 C# 指南：

- **「測量，不要猜測」** - 使用 Unity 分析器分析所有內容
- **「專注於重要的事情：影格率和回應性」** - 效能是功能
- **「避免垃圾回收」** - 最小化配置以防止卡頓
- **「資料導向設計」** - 使用結構和 ScriptableObjects 實現快取友善的程式碼

## C# 標準

### 命名慣例

```csharp
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    // 公開欄位 (謹慎使用，偏好屬性)
    [SerializeField] private float _moveSpeed = 5f;

    // 私有欄位，以底線為前置詞
    private int _currentHealth;

    // 屬性使用 PascalCase
    public int MaxHealth { get; private set; } = 100;

    // 方法使用 PascalCase
    public void TakeDamage(int amount)
    {
        _currentHealth -= amount;
        if (_currentHealth <= 0)
        {
            Die();
        }
    }

    private void Die()
    {
        // 死亡邏輯
    }
}
```

### 程式碼風格

- **大括號**：在同一行使用 (Allman 風格)
- **可見性**：明確宣告所有欄位和方法的可見性 (public, private, protected)
- **`this` 關鍵字**：除非需要釐清，否則避免使用
- **`var` 關鍵字**：在型別明顯時使用

## Unity 架構模式

### 元件式架構

**單一職責原則：**

```csharp
// Player.prefab 結構：
// Player (GameObject)
// ├── SpriteRenderer
// ├── Rigidbody2D
// ├── PlayerHealth.cs
// ├── PlayerMovement.cs
// └── PlayerInput.cs

// PlayerHealth.cs - 單一職責元件
public class PlayerHealth : MonoBehaviour
{
    public event Action<int> OnHealthChanged;
    public event Action OnDied;

    [SerializeField] private int _maxHealth = 100;
    private int _currentHealth;

    private void Awake()
    {
        _currentHealth = _maxHealth;
    }

    public void TakeDamage(int amount)
    {
        _currentHealth = Mathf.Max(0, _currentHealth - amount);
        OnHealthChanged?.Invoke(_currentHealth);
        if (_currentHealth == 0)
        {
            OnDied?.Invoke();
        }
    }
}
```

### 事件驅動通訊

**使用 C# 事件或 UnityEvents 解耦系統：**

```csharp
// GameManager.cs - 單例
public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    public event Action OnGameStarted;
    public event Action OnGameOver;

    private void Awake()
    {
        Instance = this;
    }

    public void StartGame()
    {
        OnGameStarted?.Invoke();
        SceneManager.LoadScene("Level_1");
    }
}

// Player.cs - 訂閱事件
public class Player : MonoBehaviour
{
    private void OnEnable()
    {
        GameManager.Instance.OnGameOver += HandleGameOver;
    }

    private void OnDisable()
    {
        GameManager.Instance.OnGameOver -= HandleGameOver;
    }

    private void HandleGameOver()
    {
        // 停用玩家控制
    }
}
```

### 資料導向設計

**使用 ScriptableObjects 管理遊戲資料：**

```csharp
// WeaponData.cs - ScriptableObject
[CreateAssetMenu(fileName = "New Weapon Data", menuName = "Data/Weapon Data")]
public class WeaponData : ScriptableObject
{
    public string weaponName;
    public int damage;
    public float attackSpeed;
    public Sprite sprite;
}

// Weapon.cs - 使用 ScriptableObject
public class Weapon : MonoBehaviour
{
    [SerializeField] private WeaponData _weaponData;

    private void Start()
    {
        GetComponent<SpriteRenderer>().sprite = _weaponData.sprite;
    }

    public int GetDamage()
    {
        return _weaponData.damage;
    }
}
```

## 效能最佳化

### 物件池 (強制性，用於生成的物件)

```csharp
// ObjectPool.cs - 通用池化系統
public class ObjectPool : MonoBehaviour
{
    [SerializeField] private GameObject _prefab;
    [SerializeField] private int _initialSize = 20;

    private Queue<GameObject> _pool = new Queue<GameObject>();

    private void Awake()
    {
        for (int i = 0; i < _initialSize; i++)
        {
            GameObject obj = Instantiate(_prefab);
            obj.SetActive(false);
            _pool.Enqueue(obj);
        }
    }

    public GameObject GetObject()
    {
        if (_pool.Count > 0)
        {
            GameObject obj = _pool.Dequeue();
            obj.SetActive(true);
            return obj;
        }
        return Instantiate(_prefab);
    }

    public void ReturnObject(GameObject obj)
    {
        obj.SetActive(false);
        _pool.Enqueue(obj);
    }
}
```

### 更新循環最佳化

**使用適當的更新方法：**

```csharp
public class MyComponent : MonoBehaviour
{
    // 用於物理計算 (固定時間步長)
    private void FixedUpdate()
    {
        // 移動、碰撞偵測
    }

    // 用於視覺更新與輸入
    private void Update()
    {
        // 動畫、UI 更新
    }

    // 用於延遲或重複動作
    private IEnumerator MyCoroutine()
    {
        while (true)
        {
            yield return new WaitForSeconds(1f);
            // 每秒執行一次
        }
    }
}
```

### 記憶體管理

**避免垃圾回收 (GC) 尖峰：**

- 在 `Update()` 中快取 `GetComponent<T>()` 的結果
- 避免在 `Update()` 中配置記憶體 (例如，`new` 關鍵字)
- 使用結構而非類別來處理小型資料容器
- 重複使用集合 (List, Dictionary) 而非重新建立它們
- 使用 `StringBuilder` 進行字串操作

## 測試驅動開發 (強制性)

### Unity 測試框架

**先寫測試：**

```csharp
// Tests/Editor/PlayerHealthTests.cs
using NUnit.Framework;

public class PlayerHealthTests
{
    [Test]
    public void TakeDamage_ReducesHealth()
    {
        // 安排
        var playerHealth = new PlayerHealth();
        playerHealth.Initialize(100);

        // 執行
        playerHealth.TakeDamage(30);

        // 斷言
        Assert.AreEqual(70, playerHealth.CurrentHealth);
    }

    [Test]
    public void OnDiedEvent_FiresAtZeroHealth()
    {
        // 安排
        var playerHealth = new PlayerHealth();
        playerHealth.Initialize(10);
        bool died = false;
        playerHealth.OnDied += () => died = true;

        // 執行
        playerHealth.TakeDamage(10);

        // 斷言
        Assert.IsTrue(died);
    }
}
```

## 輸入處理

### Unity 輸入系統

**輸入動作組態：**

```csharp
// 使用新的輸入系統
using UnityEngine.InputSystem;

public class PlayerInput : MonoBehaviour
{
    private PlayerControls _controls;
    private Vector2 _moveInput;

    private void Awake()
    {
        _controls = new PlayerControls();
    }

    private void OnEnable()
    {
        _controls.Gameplay.Enable();
        _controls.Gameplay.Move.performed += OnMovePerformed;
        _controls.Gameplay.Jump.performed += OnJumpPerformed;
    }

    private void OnMovePerformed(InputAction.CallbackContext context)
    {
        _moveInput = context.ReadValue<Vector2>();
    }

    // ...
}
```

## 場景管理

### 場景載入與轉換

```csharp
using UnityEngine.SceneManagement;

public class SceneLoader : MonoBehaviour
{
    public void LoadScene(string sceneName)
    {
        SceneManager.LoadScene(sceneName);
    }

    public void LoadSceneAsync(string sceneName)
    {
        StartCoroutine(LoadSceneAsyncCoroutine(sceneName));
    }

    private IEnumerator LoadSceneAsyncCoroutine(string sceneName)
    {
        AsyncOperation asyncLoad = SceneManager.LoadSceneAsync(sceneName);
        while (!asyncLoad.isDone)
        {
            // 更新載入畫面
            yield return null;
        }
    }
}
```

## 專案結構

```
Assets/
├── Scenes/
│   ├── MainMenu.unity
│   └── Level_01.unity
├── Scripts/
│   ├── Player/
│   ├── Enemies/
│   └── Systems/
├── Prefabs/
│   ├── Player.prefab
│   └── Enemy.prefab
├── Sprites/
├── Audio/
├── Animations/
├── Materials/
├── Shaders/
├── Fonts/
└── Tests/
    ├── EditMode/
    └── PlayMode/
```

## 開發工作流程

### TDD 故事實作流程

1. **閱讀故事需求：**
   - 了解驗收標準
   - 識別效能需求
   - 決定 C# 實作細節

2. **先寫測試 (紅色階段)：**
   - 在 Unity 測試框架中寫失敗的單元測試
   - 定義預期行為
   - 執行測試以確認它們失敗

3. **實作功能 (綠色階段)：**
   - 寫最少的程式碼以通過測試
   - 遵循 Unity 模式與慣例
   - 專注於乾淨、可讀的 C# 程式碼

4. **重構 (重構階段)：**
   - 最佳化效能
   - 清理程式碼結構
   - 確保維持目標影格率
   - 執行分析器以驗證

5. **整合測試：**
   - 測試場景互動
   - 驗證效能目標
   - 在所有平台上測試

6. **更新文件：**
   - 將故事核取方塊標示為完成
   - 記錄效能指標
   - 更新檔案清單

### 效能檢查清單

- [ ] 已達成穩定的目標影格率
- [ ] 已為生成的實體實作物件池
- [ ] 未偵測到記憶體洩漏
- [ ] 已最佳化繪製呼叫
- [ ] 已使用適當的更新方法
- [ ] 已正確使用事件/委派
- [ ] 已先寫測試 (TDD)
- [ ] 80%+ 測試涵蓋率

這些指南確保一致、高品質的 Unity 遊戲開發，滿足效能目標、維持程式碼品質，並在所有實作故事中遵循 TDD 實務。