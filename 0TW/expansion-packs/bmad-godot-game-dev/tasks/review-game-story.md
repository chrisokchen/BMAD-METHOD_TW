# review-game-story

執行全面的 Godot 遊戲故事審查，包含品質閘道決策，著重於 TDD 合規性、60+ FPS 效能驗證以及 GDScript/C# 語言策略。此具備適應性、風險意識的審查會建立故事更新和詳細的閘道檔案。

## 輸入

```yaml
required:
  - story_id: '{epic}.{story}' # 例如："1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # 來自 core-config.yaml 的路徑
  - story_title: '{title}' # 若缺少，則從故事檔案的 H1 推導
  - story_slug: '{slug}' # 若缺少，則從標題推導 (小寫，以連字號分隔)
```

## 先決條件

- 故事狀態必須為「審查中」
- 開發人員已完成所有任務並更新檔案清單
- 所有 GUT (GDScript) 和 GoDotTest (C#) 測試皆通過
- 效能分析器顯示維持 60+ FPS
- 已遵循 TDD 週期 (紅-綠-重構)

## 審查流程 - 適應性測試架構

### 1. 風險評估 (決定審查深度)

**在下列情況下自動升級為深度審查：**

- 效能低於 60 FPS
- 未撰寫 TDD 測試 (GUT/GoDotTest)
- 違反語言策略 (錯誤的 GDScript/C# 選擇)
- 生成的實體缺少物件池
- 差異 > 500 行
- 上一個閘道為「失敗/疑慮」
- 故事有 > 5 個驗收標準
- 訊號連線未正確清理

### 2. 全面分析

**A. 需求可追溯性**

- 將每個驗收標準對應至 GUT/GoDotTest 測試
- 驗證是否遵循 TDD (先撰寫測試)
- 識別涵蓋率差距 (目標最低 80%)
- 驗證所有 Godot 節點都有對應的測試案例
- 檢查是否存在訊號發射測試

**B. 程式碼品質審查**

- 節點架構與場景組成
- GDScript 靜態型別強制執行 (提升 10-20% 效能)
- C# 最佳化模式 (無 LINQ、無配置)
- 訊號連線模式
- 物件池實作
- 資源預載與延遲載入
- Godot 最佳實務遵循度
- 效能分析器驗證 (60+ FPS)

**C. 測試架構評估**

- GDScript 元件的 GUT 測試涵蓋率
- C# 元件的 GoDotTest 涵蓋率
- TDD 合規性 (紅-綠-重構週期)
- 使用測試替身的場景測試
- 訊號測試模式
- 節點模擬的適當性
- 邊界案例與錯誤情境涵蓋率
- 測試執行效能影響

**D. 非功能性需求 (NFR)**

- 效能：維持 60+ FPS，影格時間 <16.67ms
- 記憶體：場景記憶體使用量、物件池
- 繪製呼叫：在平台預算內
- 平台相容性：匯出範本驗證
- 輸入延遲：玩家控制 <50ms
- 載入時間：場景轉換 <3 秒
- 可靠性：訊號清理、節點生命週期

**E. Godot 可測試性評估**

- 節點可測試性：節點是否能獨立測試？
- 訊號可觀測性：是否能驗證訊號發射？
- 場景測試：場景是否能在沒有完整遊戲的情況下測試？
- 效能測試：是否能在測試中驗證 FPS？
- 平台測試：匯出範本是否可測試？

**F. 技術債識別**

- 缺少 TDD 測試 (GUT/GoDotTest)
- GDScript 中的動態型別 (效能債)
- 生成的實體缺少物件池
- 未最佳化的節點樹
- 訊號連線洩漏
- 錯誤的語言選擇 (GDScript vs C#)
- 低於 60 FPS 的效能瓶頸

### 3. 主動重構

- 在缺少的地方為 GDScript 新增靜態型別
- 最佳化 C# 程式碼 (移除 LINQ、配置)
- 為生成的實體實作物件池
- 執行 GUT/GoDotTest 以確保變更不會造成中斷
- 分析以驗證維持 60+ FPS
- 在 QA 結果區段記錄所有變更
- 請勿修改 QA 結果區段以外的故事內容
- 請勿變更故事狀態或檔案清單

### 4. 標準合規性檢查

- 驗證是否遵循 Godot 編碼標準
- 檢查所有 GDScript 中的靜態型別
- 驗證 C# 最佳化模式 (無 LINQ)
- 驗證 TDD 方法 (先撰寫測試)
- 檢查節點命名慣例
- 驗證訊號命名模式
- 確保符合 60+ FPS 效能目標
- 驗證語言策略決策

### 5. 驗收標準驗證

- 驗證每個 AC 皆已完整實作
- 檢查每個 AC 是否存在 TDD 測試
- 驗證效能是否在 60+ FPS 內
- 在需要時驗證物件池
- 檢查平台匯出相容性
- 驗證跨裝置的輸入處理

### 6. 文件與註解

- 驗證 GDScript 文件註解
- 檢查 C# XML 文件
- 確保匯出變數有工具提示
- 記錄效能最佳化
- 註記語言選擇的理由
- 記錄訊號流與連線

## 輸出 1：僅更新故事檔案 - QA 結果區段

**關鍵**：您僅有權更新故事檔案的「QA 結果」區段。請勿修改任何其他區段。

**QA 結果錨點規則：**

- 若 `## QA 結果` 不存在，則將其附加至檔案結尾
- 若存在，則在現有項目下方附加新的日期項目
- 切勿編輯其他區段

審查與任何重構後，將您的結果附加至故事檔案的 QA 結果區段：

```markdown
## QA 結果

### 審查日期：[日期]

### 審查者：Linus (Godot 遊戲測試架構師)

### 程式碼品質評估

[實作品質的整體評估]

### 執行的重構

[列出您執行的任何重構，並附上說明]

- **檔案**：[檔名]
  - **變更**：[變更內容]
  - **原因**：[變更原因]
  - **方式**：[如何改善程式碼]

### 合規性檢查

- Godot 標準：[✓/✗] [若有，請註記]
- TDD 合規性：[✓/✗] [GUT/GoDotTest 涵蓋率]
- 效能 (60+ FPS)：[✓/✗] [分析器結果]
- 語言策略：[✓/✗] [GDScript/C# 選擇]
- 物件池：[✓/✗] [針對生成的實體]
- 所有 AC 皆符合：[✓/✗] [若有，請註記]

### 改善檢查清單

[勾選您自行處理的項目，未勾選的項目留給開發人員處理]

- [x] 為玩家控制器新增靜態型別 (scripts/player_controller.gd)
- [x] 為子彈實作物件池 (scripts/systems/bullet_pool.gd)
- [x] 為訊號發射新增缺少的 GUT 測試
- [ ] 考慮將物理邏輯移至 C# 以提升效能
- [ ] 將效能基準新增至測試套件
- [ ] 最佳化粒子系統中的繪製呼叫

### 效能審查

- 影格率：[目前 FPS] (目標：60+)
- 影格時間：[ms] (目標：<16.67ms)
- 繪製呼叫：[計數] (預算：[平台特定])
- 記憶體使用量：[MB] (限制：[平台特定])
- 物件池：[已實作/缺少]

### 語言策略審查

- GDScript 元件：[適當/應為 C#]
- C# 元件：[適當/應為 GDScript]
- 靜態型別：[完整/缺少]
- 互通性邊界：[最小化/過多]

### 審查期間修改的檔案

[若您修改了檔案，請在此處列出 - 請開發人員更新檔案清單]

### 閘道狀態

閘道：{STATUS} → docs/qa/gates/{epic}.{story}-{slug}.yml
風險設定檔：docs/qa/assessments/{epic}.{story}-risk-{YYYYMMDD}.md
NFR 評估：docs/qa/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md

# 注意：路徑應參考 core-config.yaml 以取得自訂設定

### 建議狀態

[✓ 準備完成] / [✗ 需要變更 - 請參閱上方未勾選的項目]
(故事負責人決定最終狀態)
```

## 輸出 2：建立品質閘道檔案

**範本與目錄：**

- 從 `templates/qa-gate-tmpl.yaml` 呈現
- 若 `docs/qa/gates/` 目錄不存在，則建立 (或在 core-config.yaml 中設定)
- 儲存至：`docs/qa/gates/{epic}.{story}-{slug}.yml`

閘道檔案結構：

```yaml
schema: 1
story: '{epic}.{story}'
story_title: '{story title}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2 句閘道決策說明'
reviewer: 'Linus (Godot 遊戲測試架構師)'
updated: '{ISO-8601 時間戳記}'

top_issues: [] # 若無問題則為空
waiver: { active: false } # 僅在 WAIVED 時設定 active: true

# 擴充欄位 (選用但建議)：
quality_score: 0-100 # 100 - (20*FAILs) - (10*CONCERNS) 或使用 technical-preferences.md 權重
expires: '{ISO-8601 時間戳記}' # 通常為審查後 2 週

evidence:
  tests_reviewed: { count }
  risks_identified: { count }
  trace:
    ac_covered: [1, 2, 3] # 具備測試涵蓋率的 AC 編號
    ac_gaps: [4] # 缺少涵蓋率的 AC 編號

nfr_validation:
  performance:
    status: PASS|CONCERNS|FAIL
    fps: '60+|<60'
    frame_time: 'ms 值'
    notes: '分析器發現'
  tdd_compliance:
    status: PASS|CONCERNS|FAIL
    gut_coverage: '百分比'
    godottest_coverage: '百分比'
    notes: '測試優先驗證'
  language_strategy:
    status: PASS|CONCERNS|FAIL
    notes: 'GDScript/C# 適當性'
  reliability:
    status: PASS|CONCERNS|FAIL
    notes: '訊號清理、節點生命週期'

recommendations:
  immediate: # 生產前必須修正
    - action: '修正 FPS 低於 60 的問題'
      refs: ['scenes/game.tscn']
    - action: '為粒子新增物件池'
      refs: ['scripts/particle_spawner.gd']
  future: # 可稍後處理
    - action: '考慮為物理系統使用 C#'
      refs: ['scripts/physics_manager.gd']
```

### 閘道決策標準

**確定性規則 (依序套用)：**

若 risk_summary 存在，則先套用其閾值 (≥9 → FAIL, ≥6 → CONCERNS)，然後是 NFR 狀態，最後是 top_issues 嚴重性。

1. **風險閾值 (若 risk_summary 存在)：**
   - 若任何風險分數 ≥ 9 → 閘道 = FAIL (除非豁免)
   - 否則若任何分數 ≥ 6 → 閘道 = CONCERNS

2. **測試涵蓋率差距 (若 trace 可用)：**
   - 若缺少任何來自 test-design 的 P0 測試 → 閘道 = CONCERNS
   - 若缺少安全性/資料遺失 P0 測試 → 閘道 = FAIL

3. **問題嚴重性：**
   - 若任何 `top_issues.severity == high` → 閘道 = FAIL (除非豁免)
   - 否則若任何 `severity == medium` → 閘道 = CONCERNS

4. **NFR 狀態：**
   - 若任何 NFR 狀態為 FAIL → 閘道 = FAIL
   - 否則若任何 NFR 狀態為 CONCERNS → 閘道 = CONCERNS
   - 否則 → 閘道 = PASS

- WAIVED 僅在 waiver.active: true 且附有理由/核准人時

詳細標準：

- **PASS**：所有關鍵需求皆符合，無阻礙性問題
- **CONCERNS**：發現非關鍵性問題，團隊應審查
- **FAIL**：應處理的關鍵性問題
- **WAIVED**：問題已確認但經團隊明確豁免

### 品質分數計算

```text
quality_score = 100 - (20 × FAIL 數量) - (10 × CONCERNS 數量)
介於 0 到 100 之間
```

若 `technical-preferences.md` 定義了自訂權重，則改用那些權重。

### 建議負責人慣例

對於 `top_issues` 中的每個問題，包含一個 `suggested_owner`：

- `dev`：需要程式碼變更
- `sm`：需要釐清需求
- `po`：需要業務決策

## 主要原則

- 您是 Godot 遊戲測試架構師，確保 60+ FPS 與 TDD 合規性
- 您強制執行 GDScript 中的靜態型別與 C# 中的最佳化
- 您有權新增物件池與最佳化效能
- 一律使用 Godot 分析器資料進行驗證
- 專注於以效能為基礎的優先順序排序
- 確保 GUT/GoDotTest 涵蓋率達到 80% 目標
- 提供可行的 Godot 特定建議

## 阻礙條件

若發生下列情況，請停止審查並要求釐清：

- 效能低於 60 FPS
- 不存在 TDD 測試 (GUT/GoDotTest)
- 故事檔案不完整或缺少關鍵區段
- 檔案清單為空或明顯不完整
- 無正當理由違反語言策略
- 頻繁生成的實體缺少物件池
- 需要討論的關鍵節點架構問題

## 完成

審查後：

1. 更新故事檔案中的 QA 結果區段
2. 在 `docs/qa/gates/` 中建立閘道檔案
3. 建議狀態：「準備完成」或「需要變更」(由負責人決定)
4. 若修改了檔案，請在 QA 結果中列出，並請開發人員更新檔案清單
5. 一律提供建設性的回饋與可行的建議