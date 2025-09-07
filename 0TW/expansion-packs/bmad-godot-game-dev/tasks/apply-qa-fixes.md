<!-- 由 BMAD™ Core 提供支援 -->

# 套用品質保證修正

根據特定 Godot 遊戲故事的品質保證結果 (閘門和評估) 來實作修正。此任務是讓遊戲開發者代理程式系統性地取用品質保證輸出，並套用遊戲程式碼/測試變更，同時僅更新故事檔案中允許的區段。

## 目的

- 讀取遊戲故事的品質保證輸出 (閘門 YAML + 評估 markdown)
- 為遊戲功能建立一個具優先順序、確定性的修正計畫
- 套用遊戲程式碼和測試變更以彌補差距並解決問題
- 僅更新遊戲開發者代理程式允許的故事區段

## 輸入

```yaml
required:
  - story_id: '{epic}.{story}' # 例如："2.2"
  - qa_root: from `.bmad-godot-game-dev/config.yaml` key `qa.qaLocation` (例如：`docs/project/qa`)
  - story_root: from `.bmad-godot-game-dev/config.yaml` key `devStoryLocation` (例如：`docs/project/stories`)
  - project_root: Godot 專案根目錄 (包含 project.godot)

optional:
  - story_title: '{title}' # 若缺少則從故事 H1 推導
  - story_slug: '{slug}' # 若缺少則從標題推導 (小寫，以連字號分隔)
```

## 要讀取的品質保證來源

- 閘門 (YAML)：`{qa_root}/gates/{epic}.{story}-*.yml`
  - 若有多個，則使用修改時間最新的
- 評估 (Markdown)：
  - 測試設計：`{qa_root}/assessments/{epic}.{story}-test-design-*.md`
  - 可追溯性：`{qa_root}/assessments/{epic}.{story}-trace-*.md`
  - 風險設定檔：`{qa_root}/assessments/{epic}.{story}-risk-*.md`
  - 非功能性需求評估：`{qa_root}/assessments/{epic}.{story}-nfr-*.md`

## 先決條件

- 已安裝並設定 Godot 4.x
- 已安裝測試框架：
  - **GDScript**：已安裝 GUT (Godot 單元測試) 框架作為附加元件
  - **C#**：已安裝 GoDotTest 或 GodotTestDriver NuGet 套件
- 專案在 Godot 編輯器中成功建置
- 可用的測試指令：
  - GDScript：`godot --headless --script res://addons/gut/gut_cmdln.gd`
  - C#：`dotnet test` 或 `godot --headless --run-tests`

## 流程 (請勿跳過步驟)

### 0) 載入核心組態並定位故事

- 讀取 `bmad-core/core-config.yaml` 並解析 `qa_root`、`story_root` 和 `project_root`
- 在 `{story_root}/{epic}.{story}.*.md` 中定位故事檔案
  - 若缺少則停止並要求正確的故事 ID/路徑

### 1) 收集品質保證發現

- 解析最新的閘門 YAML：
  - `gate` (PASS|CONCERNS|FAIL|WAIVED)
  - `top_issues[]` 包含 `id`、`severity`、`finding`、`suggested_action`
  - `nfr_validation.*.status` 和附註
  - `trace` 涵蓋範圍摘要/差距
  - `test_design.coverage_gaps[]`
  - `risk_summary.recommendations.must_fix[]` (若存在)
- 讀取任何存在的評估 markdown 並擷取明確的差距/建議

### 2) 建立確定性修正計畫 (優先順序)

依序套用，優先順序最高者優先：

1. `top_issues` 中的高嚴重性項目 (遊戲玩法/效能/穩定性/可維護性)
2. 非功能性需求狀態：所有 FAIL 都必須修正 → 然後是 CONCERNS
3. 測試設計 `coverage_gaps` (優先處理 P0 遊戲玩法情境)
4. 追蹤未涵蓋的需求 (AC 層級，特別是遊戲玩法機制)
5. 風險 `must_fix` 建議
6. 中等嚴重性問題，然後是低嚴重性問題

指引：

- 偏好在程式碼變更之前/同時進行彌補涵蓋範圍差距的測試
- 保持變更最小化且具針對性；遵循 Godot 最佳實務和專案架構
- 尊重場景組織和節點階層
- 適當地遵循 GDScript 樣式指南或 C# 慣例

### 3) 套用變更

- 根據計畫實作遊戲程式碼修正：
  - GDScript：遵循 Godot 樣式指南，使用訊號進行解耦
  - C#：遵循 .NET 慣例，適當地使用事件/委派
- 新增缺少的測試以彌補涵蓋範圍差距：
  - **GDScript 測試 (GUT)**：
    - `test/unit/` 中的單元測試用於遊戲邏輯
    - `test/integration/` 中的整合測試用於場景互動
    - 使用 `gut.p()` 進行參數化測試
    - 使用 `double()` 和 `stub()` 模擬節點
  - **C# 測試 (GoDotTest/GodotTestDriver)**：
    - 使用 xUnit 或 NUnit 模式的單元測試
    - 場景和節點互動的整合測試
    - 使用測試裝置進行遊戲狀態設定
- 遵循 Godot 模式：
  - 全域遊戲狀態的自動載入/單例模式
  - 節點之間的訊號式通訊
  - 資料管理的資源檔案 (.tres/.res)
  - 可重複使用元件的場景繼承

### 4) 驗證

**對於 GDScript 專案：**

- 執行 GUT 測試：`godot --headless --script res://addons/gut/gut_cmdln.gd -gselect=test/ -gexit`
- 在 Godot 編輯器中檢查指令碼錯誤 (指令碼編輯器面板)
- 驗證場景參考和節點路徑
- 在編輯器中執行遊戲以驗證沒有執行階段錯誤

**對於 C# 專案：**

- 建置解決方案：`dotnet build`
- 執行測試：`dotnet test` 或 `godot --headless --run-tests`
- 檢查編譯錯誤
- 驗證遊戲玩法中沒有空參考例外

**對於兩者：**

- 若需要，手動測試遊戲玩法機制
- 驗證效能 (檢查 FPS、記憶體使用量)
- 反覆運算直到所有測試通過且沒有錯誤

### 5) 更新故事 (僅限允許的區段)

關鍵：開發代理程式僅有權更新故事檔案的這些區段。請勿修改任何其他區段 (例如，品質保證結果、故事、驗收標準、開發人員附註、測試)：

- 任務/子任務核取方塊 (將您新增的任何修正子任務標示為完成)
- 開發代理程式記錄 →
  - 使用的代理程式模型 (若有變更)
  - 偵錯記錄參考 (測試結果、Godot 主控台輸出)
  - 完成附註清單 (變更了什麼、原因、方式)
  - 檔案清單 (所有新增/修改/刪除的檔案)
- 變更記錄 (描述套用修正的新日期項目)
- 狀態 (請參閱下方規則)

狀態規則：

- 若閘門為 PASS 且所有已識別的差距皆已彌補 → 設定 `Status: Ready for Done`
- 否則 → 設定 `Status: Ready for Review` 並通知品質保證重新執行審查

### 6) 請勿編輯閘門檔案

- 開發人員不修改閘門 YAML。若修正解決了問題，請要求品質保證重新執行 `review-story` 以更新閘門

## 阻擋條件

- 缺少 `bmad-core/core-config.yaml`
- 找不到 `story_id` 的故事檔案
- 找不到品質保證產出物 (閘門或評估皆無)
  - 停止並要求品質保證至少產生一個閘門檔案 (或僅在有明確的開發人員提供的修正清單時繼續)
- 找不到 Godot 專案檔案 (`project.godot`)
- 未正確安裝測試框架 (缺少 GUT 附加元件或未還原 NuGet 套件)

## 完成檢查清單

- Godot 專案建置無誤
- 所有測試通過：
  - GDScript：GUT 測試通過
  - C#：dotnet 測試成功
- Godot 編輯器中無指令碼錯誤
- 所有高嚴重性 `top_issues` 皆已處理
- 非功能性需求 FAIL → 已解決；CONCERNS 已最小化或記錄
- 涵蓋範圍差距已彌補或已明確記錄並附上理由
- 遊戲玩法功能已測試且可運作
- 故事已更新 (僅限允許的區段)，包含檔案清單和變更記錄
- 狀態已根據狀態規則設定

## 範例：故事 2.2 - 玩家移動系統

假設閘門 `docs/project/qa/gates/2.2-*.yml` 顯示

- `coverage_gaps`：跳躍機制邊界案例未測試 (AC2)
- `coverage_gaps`：輸入緩衝未測試 (AC4)
- `top_issues`：多個玩家同時活動時效能下降

修正計畫：

**GDScript 範例：**

- 新增 GUT 測試，用於根據按鈕按住時間變化的跳躍高度
- 新增測試，用於狀態轉換期間的輸入緩衝
- 使用物件池最佳化玩家移動指令碼以產生效果
- 使用 `gut.p()` 參數化測試，測試不同玩家數量

**C# 範例：**

- 新增 GoDotTest 單元測試，用於跳躍物理計算
- 使用 GodotTestDriver 新增輸入系統的整合測試
- 重構移動系統以使用 Jobs/Tasks 進行平行處理
- 使用效能分析器進行驗證

- 重新執行測試並相應地更新開發代理程式記錄 + 檔案清單

## 主要原則

- 確定性、風險優先的優先順序排序
- 遵循 Godot 最佳實務的最小、可維護的變更
- 測試驗證遊戲玩法行為並彌補差距å
- 尊重 Godot 的節點式架構和訊號系統
- 維持遊戲邏輯和呈現之間的明確分離
- 嚴格遵守允許的故事更新區域
- 閘門所有權仍歸品質保證所有；遊戲開發者透過狀態表示準備就緒

## 測試框架參考

### GUT (GDScript)

- 文件：https://github.com/bitwes/Gut/wiki
- 測試結構：`extends GutTest`
- 斷言：`assert_eq()`、`assert_true()`、`assert_has_signal()`
- 模擬：`double()`、`stub()`、`spy_on()`

### GoDotTest/GodotTestDriver (C#)

- GoDotTest：Godot C# 的 xUnit 風格測試
- GodotTestDriver：使用場景操作的整合測試
- 測試屬性：`[Fact]`、`[Theory]`、`[InlineData]`
- 場景測試：載入場景、與節點互動、驗證狀態