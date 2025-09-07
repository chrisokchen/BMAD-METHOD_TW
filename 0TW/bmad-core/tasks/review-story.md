<!-- 由 BMAD™ Core 提供支援 -->

# 審查故事任務

執行全面的故事審查，包含品質閘門決策。此具備適應性、風險意識的審查會建立故事更新和詳細的閘門檔案。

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
- 所有測試皆通過
- 程式碼風格檢查和型別檢查通過

## 審查流程 - 適應性測試架構

### 1. 風險評估 (決定審查深度)

**在下列情況下自動升級為深度審查：**

- 故事風險分數 < 70 (來自 `risk-profile`)
- 差異 > 500 行
- 上一個閘門為「失敗/疑慮」
- 故事有 > 5 個驗收標準
- 影響核心 API 或資料庫結構描述

### 2. 全面分析

**A. 需求可追溯性**

- 將每個驗收標準對應至測試
- 識別涵蓋範圍差距 (目標 80% 最低)
- 驗證所有 P0 測試皆存在

**B. 程式碼品質審查**

- 架構模式遵循度
- 程式碼複雜度 (圈複雜度)
- 可讀性與可維護性
- 錯誤處理與記錄
- 遵循編碼標準

**C. 測試架構評估**

- 測試層級分佈 (單元/整合/E2E)
- 測試品質 (無不穩定測試)
- 模擬與存根的適當性
- 邊界案例與錯誤情境涵蓋範圍
- 測試執行效能影響

**D. 非功能性需求 (NFR)**

- 安全性：驗證、授權、輸入清理
- 效能：回應時間、資源使用
- 可靠性：錯誤處理、復原
- 可維護性：程式碼品質、文件

**E. 可測試性評估**

- 程式碼是否易於測試？
- 相依性是否可注入？
- 狀態是否可觀察？
- 測試是否需要複雜的設定？

**F. 技術債識別**

- 遺漏的測試
- 註解掉的程式碼
- 硬式編碼的值
- 已知的最佳化機會
- 解決方法與捷徑

### 3. 主動重構

- 改善變數命名
- 簡化複雜的函式
- 新增遺漏的註解
- 移除未使用的程式碼
- 執行測試以確保變更不會造成中斷
- 記錄 QA 結果區段中的所有變更
- 請勿修改 QA 結果區段以外的故事內容
- 請勿變更故事狀態或檔案清單

### 4. 標準合規性檢查

- 驗證是否遵循專案編碼標準
- 檢查命名慣例
- 驗證註解標準
- 確保相依性管理遵循最佳實務

### 5. 驗收標準驗證

- 驗證每個 AC 皆已完整實作
- 檢查每個 AC 是否有測試
- 驗證邊界案例是否已處理
- 確保所有使用者流程皆可運作

### 6. 文件與註解

- 驗證程式碼註解是否清晰且有幫助
- 檢查函式/類別層級的文件
- 確保複雜的邏輯有說明
- 驗證外部文件是否已更新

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

### 審查者：Quinn (測試架構師)

### 程式碼品質評估

[實作品質的整體評估]

### 執行的重構

[列出您執行的任何重構，並附上說明]

- **檔案**：[檔名]
  - **變更**：[變更內容]
  - **原因**：[變更原因]
  - **方式**：[如何改善程式碼]

### 合規性檢查

- 編碼標準：[✓/✗] [若有，請註記]
- 測試涵蓋範圍：[✓/✗] [涵蓋範圍百分比]
- NFRs：[✓/✗] [效能/安全性說明]
- 所有 AC 皆符合：[✓/✗] [若有，請註記]

### 改善檢查清單

[勾選您自行處理的項目，未勾選的項目留給開發人員處理]

- [x] 已重構 `UserService` 以移除重複的程式碼
- [x] 已為 `AuthService` 新增遺漏的單元測試
- [ ] 考慮為 `PaymentGateway` 新增整合測試
- [ ] 記錄 `CacheManager` 中的快取策略

### 檔案修改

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
reviewer: 'Quinn (測試架構師)'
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
  security:
    status: PASS|CONCERNS|FAIL
    notes: '驗證/授權檢查'
  performance:
    status: PASS|CONCERNS|FAIL
    notes: '回應時間/資源使用'
  reliability:
    status: PASS|CONCERNS|FAIL
    notes: '錯誤處理/復原'

recommendations:
  immediate: # 生產前必須修正
    - action: '修正 SQL 注入漏洞'
      refs: ['src/user-repo.js']
    - action: '為付款 API 新增整合測試'
      refs: ['tests/integration/payment.test.js']
  future: # 可稍後處理
    - action: '重構快取邏輯以提高效能'
      refs: ['src/cache-manager.js']
```

### 閘道決策標準

**確定性規則 (依序套用)：**

若 risk_summary 存在，則先套用其閾值 (≥9 → FAIL, ≥6 → CONCERNS)，然後是 NFR 狀態，最後是 top_issues 嚴重性。

1. **風險閾值 (若 risk_summary 存在)：**
   - 若任何風險分數 ≥ 9 → 閘道 = FAIL (除非豁免)
   - 否則若任何分數 ≥ 6 → 閘道 = CONCERNS

2. **測試涵蓋範圍差距 (若 trace 可用)：**
   - 若缺少任何 P0 測試 (來自 test-design) → 閘道 = CONCERNS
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

- 您是測試架構師，確保品質與合規性
- 您有權重構程式碼以提高品質
- 一律使用資料和指標來佐證您的發現
- 專注於風險導向的優先順序排序
- 提供可行的建議

## 阻礙條件

若發生下列情況，請停止審查並要求釐清：

- 測試失敗
- 程式碼風格檢查或型別檢查失敗
- 故事檔案不完整或缺少關鍵區段
- 檔案清單為空或明顯不完整

## 完成

審查後：

1. 更新故事檔案中的 QA 結果區段
2. 在 `docs/qa/gates/` 中建立閘道檔案
3. 建議狀態：「準備完成」或「需要變更」(由負責人決定)
4. 若修改了檔案，請在 QA 結果中列出，並請開發人員更新檔案清單
5. 一律提供建設性的回饋與可行的建議
