<!-- 由 BMAD™ Core 提供支援 -->

# 遊戲測試設計

使用 GUT (GDScript) 或 GoDotTest/GodotTestDriver (C#) 建立全面的 Godot 遊戲測試情境，並提供適合遊戲功能實作的測試層級建議。

## 輸入

```yaml
required:
  - story_id: '{epic}.{story}' # 例如："1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # 來自 core-config.yaml 的路徑
  - story_title: '{title}' # 若缺少，則從故事檔案 H1 推導
  - story_slug: '{slug}' # 若缺少，則從標題推導 (小寫，以連字號分隔)
```

## 目的

設計一個完整的 Godot 遊戲測試策略，識別要測試的內容、在哪個層級 (單元/整合/遊戲測試) 進行測試，以及使用哪個測試框架 (GUT 用於 GDScript，GoDotTest/GodotTestDriver 用於 C#)。這可確保遊戲機制、系統和玩家體驗的有效測試涵蓋範圍，同時維持適當的測試邊界。

## 相依性

```yaml
data:
  - game-test-levels-framework.md # 單元/整合/遊戲測試決策標準
  - game-test-priorities-matrix.md # 遊戲功能的 P0/P1/P2/P3 分類
frameworks:
  gdscript:
    - GUT (Godot 單元測試) # 原生 GDScript 測試框架
  csharp:
    - GoDotTest # 用於 C# 的 xUnit 型測試
    - GodotTestDriver # UI 自動化與整合測試
```

## Godot 測試框架

### GUT (Godot 單元測試) - GDScript

- **最適用於**：遊戲邏輯、狀態機、物品欄系統、傷害計算
- **設定**：透過 AssetLib 或 GitHub 安裝
- **測試位置**：`res://tests/unit/`
- **範例**：測試玩家生命值系統、武器傷害調整器

### GoDotTest - C#

- **最適用於**：C# 遊戲系統、複雜演算法、資料結構
- **設定**：包含 xUnit 整合的 NuGet 套件
- **測試位置**：專案根目錄中的 `tests/` 目錄
- **範例**：測試程序性生成、AI 決策樹

### GodotTestDriver - C#

- **最適用於**：UI 自動化、整合測試、場景轉換
- **設定**：用於 UI 測試的 NuGet 套件
- **測試位置**：`tests/integration/`
- **範例**：測試選單導覽、儲存/載入流程、多人遊戲大廳

## 流程

### 1. 分析故事需求

將每個驗收標準分解為可測試的遊戲情境。對於每個 AC：

- 識別要測試的核心遊戲機制或系統
- 決定輸入變化 (控制、玩家動作)
- 考量邊界情況 (碰撞邊界、資源限制)
- 注意平台特定行為
- 識別效能需求 (FPS、記憶體)

### 2. 套用遊戲測試層級框架

**參考**：載入 `game-test-levels-framework.md` 以取得詳細標準

Godot 的快速規則：

- **單元測試 (GUT/GoDotTest)**：遊戲邏輯、傷害計算、物品欄系統、狀態機
- **整合測試 (GUT/GodotTestDriver)**：場景互動、訊號連線、儲存/載入、物理
- **遊戲測試**：完整遊戲循環、難度平衡、趣味性、目標硬體效能

### 3. 指派優先順序

**參考**：載入 `test-priorities-matrix.md` 以進行分類

遊戲的快速優先順序指派：

- **P0**：遊戲中斷錯誤、存檔損毀、核心機制、進度阻礙
- **P1**：戰鬥系統、玩家移動、UI 回應性、多人遊戲同步
- **P2**：視覺效果、音效、成就、次要機制
- **P3**：外觀、彩蛋、可選內容

### 4. 設計測試情境

對於每個已識別的測試需求，建立：

```yaml
test_scenario:
  id: '{epic}.{story}-{LEVEL}-{SEQ}'
  requirement: 'AC 參考'
  priority: P0|P1|P2|P3
  level: unit|integration|playtest
  framework: GUT|GoDotTest|GodotTestDriver|Manual
  description: '正在測試哪個遊戲功能/機制'
  justification: '為何選擇此層級與框架'
  test_scene: 'res://tests/{TestSceneName}.tscn' # 用於自動化測試
  mitigates_risks: ['PERF-001', 'GAME-002'] # 來自風險設定檔
```

### 5. 驗證涵蓋範圍

確保：

- 每個 AC 至少有一個測試
- 各層級之間沒有重複的涵蓋範圍
- 關鍵路徑有多個層級
- 已處理風險緩解措施

## 輸出

### 輸出 1：測試設計文件

**儲存至**：`qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md`

```markdown
# 測試設計：故事 {epic}.{story}

日期：{date}
設計師：Quinn (遊戲測試架構師)

## 遊戲測試策略總覽

- 總測試情境：X
- 單元測試 (GUT/GoDotTest)：Y (A%)
- 整合測試 (GodotTestDriver)：Z (B%)
- 遊戲測試情境：W (C%)
- 框架分佈：GUT：X%，GoDotTest：Y%，手動：Z%
- 優先順序分佈：P0：X，P1：Y，P2：Z

## 依驗收標準的測試情境

### AC1：{description}

#### 情境

| ID           | 層級       | 框架 | 優先順序 | 測試                          | 理由                |
| ------------ | ----------- | --------- | -------- | ----------------------------- | ---------------------------- |
| 1.3-UNIT-001 | 單元        | GUT       | P0       | 玩家傷害計算     | 核心戰鬥邏輯            |
| 1.3-INT-001  | 整合 | GoDotTest | P0       | 敵人 AI 尋路          | NavigationAgent2D 行為   |
| 1.3-PLAY-001 | 遊戲測試    | 手動    | P1       | Boss 戰難度平衡 | 玩家體驗驗證 |

[繼續所有 AC...]

## 風險涵蓋範圍

[將測試情境對應至已識別的風險 (若風險設定檔存在)]

## 建議執行順序

1. P0 單元測試 (快速失敗)
2. P0 整合測試
3. P0 E2E 測試
4. 依序進行 P1 測試
5. P2+ (若時間允許)
```

### 輸出 2：閘道 YAML 區塊

產生以包含在品質閘道中：

```yaml
test_design:
  scenarios_total: X
  by_level:
    unit: Y
    integration: Z
    playtest: W
  by_framework:
    gut: A
    godottest: B
    testdriver: C
    manual: D
  by_priority:
    p0: A
    p1: B
    p2: C
  coverage_gaps: [] # 列出任何沒有測試的 AC
  performance_tests: [] # FPS、記憶體、載入時間測試
```

### 輸出 3：追蹤參考

列印以供追蹤需求任務使用：

```text
測試設計矩陣：qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md
P0 測試已識別：{count}
```

## 遊戲測試品質檢查清單

在最終確定之前，驗證：

- [ ] 每個 AC 都有測試涵蓋範圍
- [ ] 測試框架符合語言 (GUT 用於 GDScript，GoDotTest 用于 C#)
- [ ] 物理與碰撞測試使用適當的測試場景
- [ ] 效能測試針對最低規格硬體
- [ ] 多人遊戲測試涵蓋不同步情境
- [ ] 儲存/載入測試驗證資料完整性
- [ ] 每個匯出目標的平台特定測試
- [ ] 測試場景已妥善組織在 res://tests/ 中

## 主要遊戲測試原則

- **左移**：在完整整合之前，使用 GUT/GoDotTest 提早測試遊戲邏輯
- **效能優先**：提早並經常分析，在最低規格上測試
- **玩家體驗**：平衡自動化測試與真人遊戲測試
- **框架選擇**：GUT 用於 GDScript 遊戲邏輯，GoDotTest 用於 C# 系統，GodotTestDriver 用於 UI
- **場景隔離**：在最小場景中測試元件以減少相依性
- **快速回饋**：CI/CD 中的單元測試，夜間整合測試，每個衝刺的遊戲測試
- **平台涵蓋範圍**：定期在所有目標平台上測試匯出