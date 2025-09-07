<!-- 由 BMAD™ Core 提供支援 -->

# 套用品質保證修正

根據特定故事的品質保證結果 (閘門和評估) 來實作修正。此任務是讓開發代理程式系統性地取用品質保證輸出，並套用程式碼/測試變更，同時僅更新故事檔案中允許的區段。

## 目的

- 讀取故事的品質保證輸出 (閘門 YAML + 評估 markdown)
- 建立一個具優先順序、確定性的修正計畫
- 套用程式碼和測試變更以彌補差距並解決問題
- 僅更新開發代理程式允許的故事區段

## 輸入

```yaml
required:
  - story_id: '{epic}.{story}' # 例如："2.2"
  - qa_root: from `bmad-core/core-config.yaml` key `qa.qaLocation` (例如：`docs/project/qa`)
  - story_root: from `bmad-core/core-config.yaml` key `devStoryLocation` (例如：`docs/project/stories`)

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

- 儲存庫在本機建置和測試 (Deno 2)
- 可用的程式碼風格檢查和測試指令：
  - `deno lint`
  - `deno test -A`

## 流程 (請勿跳過步驟)

### 0) 載入核心組態並定位故事

- 讀取 `bmad-core/core-config.yaml` 並解析 `qa_root` 和 `story_root`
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

1. `top_issues` 中的高嚴重性項目 (安全性/效能/可靠性/可維護性)
2. 非功能性需求狀態：所有 FAIL 都必須修正 → 然後是 CONCERNS
3. 測試設計 `coverage_gaps` (若有指定，則優先處理 P0 情境)
4. 追蹤未涵蓋的需求 (AC 層級)
5. 風險 `must_fix` 建議
6. 中等嚴重性問題，然後是低嚴重性問題

指引：

- 偏好在程式碼變更之前/同時進行彌補涵蓋範圍差距的測試
- 保持變更最小化且具針對性；遵循專案架構和 TS/Deno 規則

### 3) 套用變更

- 根據計畫實作程式碼修正
- 新增缺少的測試以彌補涵蓋範圍差距 (單元優先；整合測試則依 AC 要求)
- 透過 `deps.ts` 保持匯入集中 (請參閱 `docs/project/typescript-rules.md`)
- 遵循 `src/core/di.ts` 中的 DI 邊界和現有模式

### 4) 驗證

- 執行 `deno lint` 並修正問題
- 執行 `deno test -A` 直到所有測試通過
- 反覆運算直到乾淨為止

### 5) 更新故事 (僅限允許的區段)

關鍵：開發代理程式僅有權更新故事檔案的這些區段。請勿修改任何其他區段 (例如，品質保證結果、故事、驗收標準、開發人員附註、測試)：

- 任務/子任務核取方塊 (將您新增的任何修正子任務標示為完成)
- 開發代理程式記錄 →
  - 使用的代理程式模型 (若有變更)
  - 偵錯記錄參考 (指令/結果，例如程式碼風格檢查/測試)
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

## 完成檢查清單

- deno lint：0 個問題
- deno test -A：所有測試通過
- 所有高嚴重性 `top_issues` 皆已處理
- 非功能性需求 FAIL → 已解決；CONCERNS 已最小化或記錄
- 涵蓋範圍差距已彌補或已明確記錄並附上理由
- 故事已更新 (僅限允許的區段)，包含檔案清單和變更記錄
- 狀態已根據狀態規則設定

## 範例：故事 2.2

假設閘門 `docs/project/qa/gates/2.2-*.yml` 顯示

- `coverage_gaps`：返回動作行為未測試 (AC2)
- `coverage_gaps`：集中式相依性強制執行未測試 (AC4)

修正計畫：

- 新增一個測試，確保工具組選單的「返回」動作會返回主選單
- 新增一個靜態測試，驗證服務/檢視的匯入是否透過 `deps.ts`
- 重新執行程式碼風格檢查/測試並相應地更新開發代理程式記錄 + 檔案清單

## 主要原則

- 確定性、風險優先的優先順序排序
- 最小、可維護的變更
- 測試驗證行為並彌補差距
- 嚴格遵守允許的故事更新區域
- 閘門所有權仍歸品質保證所有；開發人員透過狀態表示準備就緒
