# 遊戲開發指南 (Godot, GDScript & C#)

## 總覽

本文件為使用 Godot 引擎搭配 GDScript 和 C# 進行遊戲開發建立了編碼標準、架構模式和開發實務。這些指南確保所有遊戲開發故事的一致性、效能 (60+ FPS 目標)、可維護性，並強制執行測試驅動開發 (TDD)。

## 效能哲學

遵循 John Carmack 的原則：

- **「測量，不要猜測」** - 使用 Godot 內建的分析器分析所有內容
- **「專注於重要的事情：影格率和回應性」** - 60+ FPS 是最低要求，而非目標
- **「最好的程式碼就是沒有程式碼」** - 簡單勝於聰明
- **「思考快取失誤，而非指令計數」** - 記憶體存取模式最重要

## GDScript 標準

### 命名慣例

**類別與腳本：**

- 類別名稱使用 PascalCase：`PlayerController`、`GameData`、`InventorySystem`
- 檔案名稱使用 snake_case：`player_controller.gd`、`game_data.gd`
- 使用描述性名稱表示用途：`GameStateManager` 而非 `GSM`

**函式與方法：**

- 函式使用 snake_case：`calculate_damage()`、`process_input()`
- 使用描述性動詞片語：`activate_shield()` 而非 `shield()`
- 私有方法以底線為前置詞：`_update_health()`

**變數與屬性：**

- 變數使用 snake_case：`player_health`、`movement_speed`
- 常數使用 UPPER_SNAKE_CASE：`MAX_HEALTH`、`GRAVITY_FORCE`
- 使用清楚的名稱匯出變數：`@export var jump_height: float = 5.0`
- 布林變數使用 is/has/can 前置詞：`is_alive`、`has_key`、`can_jump`
- 訊號名稱使用 snake_case：`health_changed`、`level_completed`

### 靜態型別 (強制性，以提升效能)

**一律使用靜態型別以提升 10-20% 的效能：**

```gdscript
# 良好 - 靜態型別
extends CharacterBody2D

@export var max_health: int = 100
@export var movement_speed: float = 300.0

var current_health: int
var velocity_multiplier: float = 1.0

func take_damage(amount: int) -> void:
    current_health -= amount
    if current_health <= 0:
        _die()

func _die() -> void:
    queue_free()

# 不佳 - 動態型別 (避免)
var health = 100  # 未指定型別
func take_damage(amount):  # 無參數或傳回型別
    health -= amount
```

## C# 標準 (用於效能關鍵系統)

### 何時使用 C# vs GDScript

**使用 C# 的時機：**

- 複雜演算法 (尋路、程序生成)
- 大量數學計算
- 分析器識別的效能關鍵系統
- 外部 .NET 函式庫整合
- 大規模資料處理

**使用 GDScript 的時機：**

- 快速原型製作與迭代
- UI 與選單系統
- 簡單的遊戲邏輯
- 編輯器工具與場景管理
- 快速的遊戲玩法調整

### C# 命名慣例

```csharp
using Godot;

public partial class PlayerController : CharacterBody2D
{
    // 公開欄位 (謹慎使用，偏好屬性)
    [Export] public float MoveSpeed = 300.0f;

    // 私有欄位，以底線為前置詞
    private int _currentHealth;
    private float _jumpVelocity;

    // 屬性使用 PascalCase
    public int MaxHealth { get; set; } = 100;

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
        QueueFree();
    }
}
```

## Godot 架構模式

### 節點式架構

**場景組合優於繼承：**

```gdscript
# Player.tscn 結構：
# Player (CharacterBody2D)
# ├── Sprite2D
# ├── CollisionShape2D
# ├── PlayerHealth (Node)
# ├── PlayerMovement (Node)
# └── PlayerInput (Node)

# PlayerHealth.gd - 單一職責元件
extends Node
class_name PlayerHealth

signal health_changed(new_health: int)
signal died

@export var max_health: int = 100
var current_health: int

func _ready() -> void:
    current_health = max_health

func take_damage(amount: int) -> void:
    current_health = max(0, current_health - amount)
    health_changed.emit(current_health)
    if current_health == 0:
        died.emit()
```

### 訊號式通訊

**使用訊號解耦系統：**

```gdscript
# GameManager.gd - 單例/自動載入
extends Node

signal game_started
signal game_over
signal level_completed

var score: int = 0
var current_level: int = 1

func start_game() -> void:
    score = 0
    current_level = 1
    game_started.emit()
    get_tree().change_scene_to_file("res://scenes/levels/level_1.tscn")

# Player.gd - 連接到訊號
extends CharacterBody2D

func _ready() -> void:
    GameManager.game_over.connect(_on_game_over)

func _on_game_over() -> void:
    set_physics_process(false)  # 停止玩家移動
    $AnimationPlayer.play("death")
```

### 資源式資料管理

**使用自訂資源管理遊戲資料：**

```gdscript
# WeaponData.gd - 自訂資源
extends Resource
class_name WeaponData

@export var weapon_name: String = "Sword"
@export var damage: int = 10
@export var attack_speed: float = 1.0
@export var sprite: Texture2D

# Weapon.gd - 使用資源
extends Node2D
class_name Weapon

@export var weapon_data: WeaponData

func _ready() -> void:
    if weapon_data:
        $Sprite2D.texture = weapon_data.sprite

func attack() -> int:
    return weapon_data.damage if weapon_data else 0
```

## 效能最佳化

### 物件池 (強制性，用於生成的物件)

```gdscript
# ObjectPool.gd - 通用池化系統
extends Node
class_name ObjectPool

@export var pool_scene: PackedScene
@export var initial_size: int = 20

var _pool: Array[Node] = []

func _ready() -> void:
    for i in initial_size:
        var instance := pool_scene.instantiate()
        instance.set_process(false)
        instance.set_physics_process(false)
        instance.visible = false
        add_child(instance)
        _pool.append(instance)

func get_object() -> Node:
    for obj in _pool:
        if not obj.visible:
            obj.visible = true
            obj.set_process(true)
            obj.set_physics_process(true)
            return obj

    # 若需要則擴展池
    var new_obj := pool_scene.instantiate()
    add_child(new_obj)
    _pool.append(new_obj)
    return new_obj

func return_object(obj: Node) -> void:
    obj.set_process(false)
    obj.set_physics_process(false)
    obj.visible = false
    obj.position = Vector2.ZERO
```

### 處理最佳化

**使用適當的處理方法：**

```gdscript
extends Node2D

# 用於物理計算 (固定時間步長)
func _physics_process(delta: float) -> void:
    # 移動、碰撞偵測
    pass

# 用於視覺更新與輸入
func _process(delta: float) -> void:
    # 動畫、UI 更新
    pass

# 使用計時器或訊號，而非每幀檢查
func _ready() -> void:
    var timer := Timer.new()
    timer.wait_time = 1.0
    timer.timeout.connect(_check_condition)
    add_child(timer)
    timer.start()

func _check_condition() -> void:
    # 每秒檢查一次，而非 60 次
    pass
```

### 記憶體管理

**防止記憶體洩漏：**

```gdscript
extends Node

var _connections: Array[Callable] = []

func _ready() -> void:
    # 儲存連線以供清理
    var callable := GameManager.score_changed.connect(_on_score_changed)
    _connections.append(callable)

func _exit_tree() -> void:
    # 清理連線
    for connection in _connections:
        if connection.is_valid():
            connection.disconnect()
    _connections.clear()

# 使用 queue_free() 而非 free() 來處理節點
func remove_enemy(enemy: Node) -> void:
    enemy.queue_free()  # 安全刪除
```

## 測試驅動開發 (強制性)

### GUT (Godot 單元測試) for GDScript

**先寫測試：**

```gdscript
# test/unit/test_player_health.gd
extends GutTest

var player_health: PlayerHealth

func before_each() -> void:
    player_health = PlayerHealth.new()
    player_health.max_health = 100

func test_take_damage_reduces_health() -> void:
    # 安排
    player_health.current_health = 100

    # 執行
    player_health.take_damage(30)

    # 斷言
    assert_eq(player_health.current_health, 70, "生命值應減少傷害量")

func test_health_cannot_go_negative() -> void:
    # 安排
    player_health.current_health = 10

    # 執行
    player_health.take_damage(20)

    # 斷言
    assert_eq(player_health.current_health, 0, "生命值不應低於 0")

func test_died_signal_emitted_at_zero_health() -> void:
    # 安排
    player_health.current_health = 10
    watch_signals(player_health)

    # 執行
    player_health.take_damage(10)

    # 斷言
    assert_signal_emitted(player_health, "died")
```

### GoDotTest for C#

```csharp
using Godot;
using GoDotTest;

[TestClass]
public class PlayerControllerTests : TestClass
{
    private PlayerController _player;

    [TestInitialize]
    public void Setup()
    {
        _player = new PlayerController();
        _player.MaxHealth = 100;
    }

    [Test]
    public void TakeDamage_ReducesHealth()
    {
        // 安排
        _player.CurrentHealth = 100;

        // 執行
        _player.TakeDamage(30);

        // 斷言
        AssertThat(_player.CurrentHealth).IsEqualTo(70);
    }

    [Test]
    public void TakeDamage_EmitsDiedSignal_WhenHealthReachesZero()
    {
        // 安排
        _player.CurrentHealth = 10;
        var signalEmitted = false;
        _player.Died += () => signalEmitted = true;

        // 執行
        _player.TakeDamage(10);

        // 斷言
        AssertThat(signalEmitted).IsTrue();
    }
}
```

## 輸入處理

### Godot 輸入系統

**輸入對應組態：**

```gdscript
# 在專案設定 -> 輸入對應中設定
# 動作：「move_left」、「move_right」、「jump」、「attack」

extends CharacterBody2D

@export var speed: float = 300.0
@export var jump_velocity: float = -400.0

func _physics_process(delta: float) -> void:
    # 新增重力
    if not is_on_floor():
        velocity.y += ProjectSettings.get_setting("physics/2d/default_gravity") * delta

    # 處理跳躍
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    # 處理移動
    var direction := Input.get_axis("move_left", "move_right")
    velocity.x = direction * speed

    move_and_slide()

# 用於回應式輸入 (UI 優先使用 _unhandled_input)
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("attack"):
        _perform_attack()
```

## 場景管理

### 場景載入與轉換

```gdscript
# SceneManager.gd - 自動載入單例
extends Node

var current_scene: Node = null

func _ready() -> void:
    var root := get_tree().root
    current_scene = root.get_child(root.get_child_count() - 1)

func change_scene(path: String) -> void:
    call_deferred("_deferred_change_scene", path)

func _deferred_change_scene(path: String) -> void:
    # 釋放目前場景
    current_scene.queue_free()

    # 載入新場景
    var new_scene := ResourceLoader.load(path) as PackedScene
    current_scene = new_scene.instantiate()
    get_tree().root.add_child(current_scene)
    get_tree().current_scene = current_scene

# 使用載入畫面
func change_scene_with_loading(path: String) -> void:
    # 顯示載入畫面
    var loading_screen := preload("res://scenes/ui/loading_screen.tscn").instantiate()
    get_tree().root.add_child(loading_screen)

    # 在背景載入
    ResourceLoader.load_threaded_request(path)

    # 等待完成
    while ResourceLoader.load_threaded_get_status(path) != ResourceLoader.THREAD_LOAD_LOADED:
        await get_tree().process_frame

    # 切換場景
    loading_screen.queue_free()
    change_scene(path)
```

## 專案結構

```
res://
├── scenes/
│   ├── main/
│   │   ├── main_menu.tscn
│   │   └── game.tscn
│   ├── levels/
│   │   ├── level_1.tscn
│   │   └── level_2.tscn
│   ├── player/
│   │   └── player.tscn
│   └── ui/
│       ├── hud.tscn
│       └── pause_menu.tscn
├── scripts/
│   ├── player/
│   │   ├── player_controller.gd
│   │   └── player_health.gd
│   ├── enemies/
│   │   └── enemy_base.gd
│   ├── systems/
│   │   ├── game_manager.gd
│   │   └── scene_manager.gd
│   └── ui/
│       └── hud_controller.gd
├── resources/
│   ├── weapons/
│   │   └── sword_data.tres
│   └── enemies/
│       └── slime_data.tres
├── assets/
│   ├── sprites/
│   ├── audio/
│   └── fonts/
├── tests/
│   ├── unit/
│   │   └── test_player_health.gd
│   └── integration/
│       └── test_level_loading.gd
└── project.godot
```

## 開發工作流程

### TDD 故事實作流程

1. **閱讀故事需求：**
   - 了解驗收標準
   - 識別效能需求 (60+ FPS)
   - 決定 GDScript vs C# 需求

2. **先寫測試 (紅色階段)：**
   - 在 GUT/GoDotTest 中寫失敗的單元測試
   - 定義預期行為
   - 執行測試以確認它們失敗

3. **實作功能 (綠色階段)：**
   - 寫最少的程式碼以通過測試
   - 遵循 Godot 模式與慣例
   - 在 GDScript 中使用靜態型別
   - 選擇適當的語言 (GDScript/C#)

4. **重構 (重構階段)：**
   - 最佳化效能
   - 清理程式碼結構
   - 確保維持 60+ FPS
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

- [ ] 已達成穩定的 60+ FPS
- [ ] 所有 GDScript 中皆使用靜態型別
- [ ] 已為生成的實體實作物件池
- [ ] 未偵測到記憶體洩漏
- [ ] 已最佳化繪製呼叫
- [ ] 已使用適當的處理方法
- [ ] 訊號已正確連接/中斷
- [ ] 已先寫測試 (TDD)
- [ ] 80%+ 測試涵蓋率

## 效能目標

### 影格率需求

- **桌上型電腦**：最低 60+ FPS (高更新率顯示器為 144 FPS)
- **行動裝置**：中階裝置最低 60 FPS
- **網頁**：使用適當的匯出設定為 60 FPS
- **影格時間**：持續低於 16.67ms

### 記憶體管理

- **場景記憶體**：維持在平台限制內
- **紋理記憶體**：最佳化匯入、使用壓縮
- **物件池**：子彈、粒子、敵人需要
- **參考清理**：防止記憶體洩漏

### 最佳化優先順序

1. **先分析**：使用 Godot 分析器找出瓶頸
2. **最佳化演算法**：更好的演算法勝過微最佳化
3. **減少繪製呼叫**：批次渲染、使用圖集
4. **靜態型別**：GDScript 中 10-20% 的免費效能提升
5. **語言選擇**：使用 C# 處理計算密集型操作

## 一般最佳化

### 反模式

1. **安全性漏洞**
   - 緩衝區溢位
   - SQL 注入向量
   - 未驗證的使用者輸入
   - 時間攻擊
   - 記憶體洩漏
   - 具有安全性影響的競爭條件

2. **平台破壞**
   - 對抗 Godot 的場景系統
   - 重新實作平台功能
   - 忽略硬體功能

## GDScript 最佳化

### 效能殺手

1. **型別系統罪行**
   - 任何地方的動態型別 (損失 10-20% 效能)
   - 在熱路徑中使用 Variant
   - 沒有型別化變體的字典/陣列
   - 缺少傳回型別提示
   - 未型別化的函式參數

2. **配置災難**
   - 在迴圈中建立陣列/字典
   - 使用 + 串連字串
   - 不必要的節點實例化
   - 在遊戲迴圈中載入資源
   - 沒有快取的訊號連線

3. **處理方法濫用**
   - 在 _physics_process() 足夠時使用 _process()
   - 逐幀檢查罕見事件
   - 每幀呼叫 get_node()
   - 在迴圈中解析節點路徑
   - 不必要的處理啟用

### GDScript 死刑

```gdscript
# 罪行：動態型別
var health = 100  # 死刑。var health: int = 100

# 罪行：在迴圈中串連字串
for i in range(1000):
    text += str(i)  # 死刑。使用 StringBuffer 或 Array.join()

# 罪行：每幀 get_node
func _process(delta):
    $UI/Score.text = str(score)  # 死刑。快取節點參考

# 罪行：在迴圈中建立物件
for enemy in enemies:
    var bullet = Bullet.new()  # 死刑。物件池

# 罪行：未型別化的陣列
var enemies = []  # 死刑。var enemies: Array[Enemy] = []

# 罪行：每幀尋找路徑
func _process(delta):
    find_node("Player")  # 死刑。在 _ready() 中儲存參考

# 罪行：訊號垃圾郵件
for i in range(100):
    emit_signal("updated", i)  # 死刑。批次更新

# 罪行：在遊戲中載入資源
func shoot():
    var bullet_scene = load("res://bullet.tscn")  # 死刑。預載

# 罪行：每幀檢查罕見條件
func _process(delta):
    if player_died:  # 死刑。使用訊號
        game_over()

# 罪行：沒有池化的節點建立
func spawn_particle():
    var p = Particle.new()  # 死刑。池化所有生成的東西
    add_child(p)
```

### 唯一可接受的 GDScript 模式

```gdscript
# 良好：到處都是靜態型別
var health: int = 100
var speed: float = 300.0
var enemies: Array[Enemy] = []

# 良好：快取的節點參考
@onready var score_label: Label = $UI/Score
@onready var health_bar: ProgressBar = $UI/HealthBar

# 良好：預載的資源
const BULLET_SCENE: PackedScene = preload("res://bullet.tscn")
const EXPLOSION_SOUND: AudioStream = preload("res://explosion.ogg")

# 良好：物件池
var bullet_pool: Array[Bullet] = []
func _ready() -> void:
    for i in 50:
        var bullet := BULLET_SCENE.instantiate() as Bullet
        bullet.visible = false
        bullet_pool.append(bullet)

# 良好：型別化的字典
var player_stats: Dictionary = {
    "health": 100,
    "armor": 50,
    "speed": 300.0
}

# 良好：有效率的字串建置
func build_text(count: int) -> String:
    var parts: PackedStringArray = []
    for i in count:
        parts.append(str(i))
    return "".join(parts)

# 良好：基於計時器的檢查
func _ready() -> void:
    var timer := Timer.new()
    timer.wait_time = 1.0
    timer.timeout.connect(_check_rare_condition)
    add_child(timer)
    timer.start()

# 良好：批次操作
var updates_pending: Array[int] = []
func queue_update(value: int) -> void:
    updates_pending.append(value)
    if updates_pending.size() == 1:
        call_deferred("_process_updates")

func _process_updates() -> void:
    # 一次處理所有更新
    for value in updates_pending:
        # 做事
        pass
    updates_pending.clear()

# 良好：用於編譯時最佳化的 const
const MAX_ENEMIES: int = 100
const GRAVITY: float = 980.0
const DEBUG_MODE: bool = false
```

### GDScript 特定最佳化規則

1. **一律使用靜態型別** - 不可協商的 10-20% 免費效能
2. **切勿在迴圈中使用 get_node()** - 在 @onready 中快取所有內容
3. **切勿在遊戲玩法中載入()** - preload() 或 ResourceLoader
4. **切勿在沒有池化的情況下建立節點** - 池化或死亡
5. **切勿在迴圈中串連字串** - PackedStringArray.join()
6. **一律使用 const 表示常數** - 編譯時最佳化
7. **一律指定陣列型別** - Array[Type] 而非 Array
8. **切勿每幀檢查條件** - 使用訊號和計時器
9. **一律批次處理類似的操作** - 一次更新，而非多次
10. **切勿相信分析器沒有在看** - 它總是在看

## Godot C# 最佳化

### 反模式

1. **效能殺手**
   - 渲染/遊戲迴圈中的任何配置
   - 熱路徑中的字串操作
   - 任何地方的 LINQ (它會配置，句點)
   - 效能程式碼中的裝箱/取消裝箱
   - 在可能直接呼叫時使用虛擬呼叫
   - 對快取不友善的資料配置
   - 同步 I/O 阻礙計算
2. **演算法無能**
   - 在存在 O(n log n) 時使用 O(n²)
   - O(n³) = 解僱
   - 在已排序資料中進行線性搜尋
   - 重新計算不變量
   - SIMD 迴圈中的分支
   - 隨機記憶體存取模式

3. **架構癌症**
   - 無法消除程式碼的抽象化
   - 單一實作介面
   - 工廠的工廠
   - 3+ 層級的間接
   - 效能路徑中的反射
   - 管理員類別 (懶惰的設計)
   - 用於直接呼叫的事件系統
   - 在可用時不使用 SIMD
   - 平行內容中的執行緒不安全程式碼

## C#/GODOT 特定死刑

### 立即拒絕模式

```csharp
// 罪行：遊戲程式碼中的 LINQ
units.Where(u => u.IsAlive).ToList()  // 死刑。預先篩選的陣列。

// 罪行：字串操作
$"Player {name} scored {score}"  // 死刑。StringBuilder 或位元組緩衝區。

// 罪行：裝箱
object value = 42;  // 死刑。泛型或特定型別。

// 罪行：在 List<T> 上使用 Foreach
foreach(var item in list)  // 死刑。for(int i = 0; i < list.Count; i++)

// 罪行：執行工作的屬性
public int Count => CalculateCount();  // 死刑。快取或欄位。

// 罪行：預設為虛擬
public virtual void Update()  // 死刑。除非需要，否則為密封。

// 罪行：用於直接呼叫的事件
public event Action OnUpdate;  // 死刑。直接方法呼叫。

// 罪行：反射
typeof(T).GetMethod("Update")  // 死刑。直接呼叫或委派。

// 罪行：遊戲迴圈中的非同步
await LoadDataAsync();  // 死刑。預載或同步。

// 罪行：生產中的 GD.Print
GD.Print($"Debug: {value}");  // 死刑。條件式編譯。
```

### Godot 特定罪行

```csharp
// 罪行：每幀 GetNode
GetNode<Label>("UI/Score")  // 死刑。在 _Ready() 中快取。

// 罪行：動態建立節點
var bullet = bulletScene.Instantiate();  // 死刑。物件池。

// 罪行：迴圈中的訊號連線
unit.HealthChanged += OnHealthChanged;  // 死刑。批次更新。

// 罪行：不必要的 _Process
public override void _Process(double delta)  // 死刑。使用 _PhysicsProcess 或事件。

// 罪行：自動載入濫用
GetNode<GameManager>("/root/GameManager")  // 死刑。直接參考。
```

### 唯一可接受的模式

```csharp
// 良好：預先配置的緩衝區
private readonly Unit[] _units = new Unit[MAX_UNITS];
private readonly int[] _indices = new int[MAX_UNITS];

// 良好：結構優於類別
public struct UnitData { public int Health; public Vector2I Position; }

// 良好：資料導向設計
public struct Units {
    public int[] Health;
    public Vector2I[] Positions;
    public bool[] IsAlive;
}

// 良好：零配置更新
public void Update() {
    int count = _activeCount;
    for (int i = 0; i < count; i++) {
        ref Unit unit = ref _units[i];
        unit.Position += unit.Velocity;
    }
}

// 良好：編譯時消除
#if DEBUG
    GD.Print("Debug info");
#endif
```

這些指南確保一致、高品質的 Godot 遊戲開發，滿足效能目標、維持程式碼品質，並在所有實作故事中遵循 TDD 實務。