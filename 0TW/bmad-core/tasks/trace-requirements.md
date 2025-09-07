<!-- 由 BMAD™ Core 提供支援 -->

# 追蹤需求任務

## 目的

建立一份全面的需求可追溯性矩陣，將使用者故事的驗收標準 (AC) 對應至實作的測試案例。此任務可確保所有需求都經過驗證，並提供稽核追蹤以供品質保證。

## 輸入

```yaml
required:
  - story_id: '{epic}.{story}' # 例如："1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # 來自 core-config.yaml 的路徑
  - story_title: '{title}' # 若缺少，則從故事檔案 H1 推導
  - story_slug: '{slug}' # 若缺少，則從標題推導 (小寫，以連字號分隔)

optional:
  - test_design_path: '{qa.qaLocation}/assessments/{epic}.{story}-test-design-*.md' # 若存在，則使用
```

## 流程

### 1. 擷取需求與測試

- 從故事檔案中解析所有驗收標準 (AC)。
- 從故事檔案的「測試」區段或 `test_design_path` (若提供) 中解析所有測試案例。
- 將測試案例分類為單元、整合或端對端 (E2E)。

### 2. 建立可追溯性矩陣

為每個 AC 建立一個矩陣，將其對應至涵蓋它的測試：

```markdown
| 驗收標準 | 測試 ID | 測試層級 | 狀態 |
| :--- | :--- | :--- | :--- |
| AC1: 使用者可以使用有效的憑證登入 | T001 | E2E | 涵蓋 |
| | T002 | 整合 | 涵蓋 |
| | T003 | 單元 | 涵蓋 |
| AC2: 使用者無法使用無效的憑證登入 | T004 | E2E | 涵蓋 |
| | T005 | 單元 | 涵蓋 |
| AC3: 登入後，使用者會被重新導向至儀表板 | T001 | E2E | 涵蓋 |
| AC4: 登入表單會顯示驗證錯誤 | T006 | 單元 | **差距** |
```

### 3. 識別涵蓋範圍差距

- 找出沒有對應測試案例的 AC。
- 識別測試涵蓋範圍不足的 AC (例如，僅有單元測試而沒有 E2E 測試)。
- 評估差距的嚴重性 (嚴重、高、中、低)。

### 4. 記錄 Given-When-Then (GWT) 情境

對於每個 AC，以 GWT 格式記錄測試情境以求清晰：

```markdown
**AC1: 使用者可以使用有效的憑證登入**

- **GIVEN** 使用者在登入頁面上
- **WHEN** 使用者輸入有效的電子郵件和密碼
- **AND** 點擊「登入」按鈕
- **THEN** 使用者已通過驗證
- **AND** 使用者被重新導向至儀表板
```

### 5. 產生報告

**儲存至：** `qa.qaLocation/assessments/{epic}.{story}-trace-{YYYYMMDD}.md`

```markdown
# 需求可追溯性：故事 {epic}.{story}

日期：{date}
審查員：Quinn (測試架構師)

## 總覽

- 總驗收標準：X
- 總測試案例：Y
- 涵蓋範圍：Z%

## 可追溯性矩陣

[在此處插入矩陣]

## 涵蓋範圍差距

| AC ID | 說明 | 嚴重性 | 建議 |
| :--- | :--- | :--- | :--- |
| AC4 | 登入表單會顯示驗證錯誤 | 高 | 新增 E2E 測試 |

## Given-When-Then 情境

[在此處插入 GWT 情境]

## 建議

- **開發人員**：為 AC4 實作 E2E 測試。
- **QA**：在下一個測試週期中驗證 AC4 的涵蓋範圍。
```

### 6. 閘道 YAML 區塊

產生以包含在品質閘道中：

```yaml
traceability:
  requirements_total: X
  tests_total: Y
  coverage_percentage: Z
  gaps_found: A
  gaps_critical: B
```

### 7. 追蹤參考

列印以供 `review-story` 任務使用：

```text
可追溯性矩陣：qa.qaLocation/assessments/{epic}.{story}-trace-{YYYYMMDD}.md
涵蓋範圍差距已識別：{count}
```

## 主要原則

- 每個需求都必須經過測試。
- 測試層級應與需求的風險相稱。
- GWT 情境可釐清預期行為。
- 可追溯性是品質保證的基礎。
