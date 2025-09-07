<!-- 由 BMAD™ Core 提供支援 -->

# qa-gate

根據審查結果，為故事建立或更新品質閘門決策檔案。

## 目的

產生一個獨立的品質閘門檔案，提供明確的通過/不通過決策以及可行的回饋。此閘門可作為團隊了解品質狀態的諮詢檢查點。

## 先決條件

- 故事已審查 (手動或透過 review-story 任務)
- 審查結果可用
- 了解故事需求和實作

## 閘門檔案位置

**一律**檢查 `bmad-core/core-config.yaml` 中的 `qa.qaLocation/gates`

Slug 規則：

- 轉換為小寫
- 將空格替換為連字號
- 去除標點符號
- 範例：「使用者驗證 - 登入！」變成「user-auth-login」

## 最低必要結構描述

```yaml
schema: 1
story: '{epic}.{story}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2 句閘門決策說明'
reviewer: 'Quinn'
updated: '{ISO-8601 時間戳記}'
top_issues: [] # 若無問題則為空陣列
waiver: { active: false } # 僅在 WAIVED 時設定 active: true
```

## 包含問題的結構描述

```yaml
schema: 1
story: '1.3'
gate: CONCERNS
status_reason: '驗證端點上缺少速率限制會造成安全性風險。'
reviewer: 'Quinn'
updated: '2025-01-12T10:15:00Z'
top_issues:
  - id: 'SEC-001'
    severity: high # 僅限：low|medium|high
    finding: '登入端點上沒有速率限制'
    suggested_action: '在生產前新增速率限制中介軟體'
  - id: 'TEST-001'
    severity: medium
    finding: '沒有驗證流程的整合測試'
    suggested_action: '新增整合測試涵蓋範圍'
waiver: { active: false }
```

## 豁免時的結構描述

```yaml
schema: 1
story: '1.3'
gate: WAIVED
status_reason: '為 MVP 版本接受已知問題。'
reviewer: 'Quinn'
updated: '2025-01-12T10:15:00Z'
top_issues:
  - id: 'PERF-001'
    severity: low
    finding: '儀表板在有 1000 個以上項目時載入緩慢'
    suggested_action: '在下一個衝刺中實作分頁'
waiver:
  active: true
  reason: 'MVP 版本 - 效能最佳化已延後'
  approved_by: '產品負責人'
```

## 閘門決策標準

### 通過

- 所有驗收標準皆符合
- 沒有高嚴重性問題
- 測試涵蓋範圍符合專案標準

### 疑慮

- 存在非阻礙性問題
- 應追蹤並排程
- 可在知情的情況下繼續

### 失敗

- 驗收標準未符合
- 存在高嚴重性問題
- 建議退回至進行中

### 豁免

- 問題已明確接受
- 需要核准和理由
- 儘管有已知問題仍繼續

## 嚴重性等級

**固定值 - 無變化：**

- `low`：次要問題、外觀問題
- `medium`：應盡快修正，非阻礙性
- `high`：嚴重問題，應阻擋發行

## 問題 ID 前置詞

- `SEC-`：安全性問題
- `PERF-`：效能問題
- `REL-`：可靠性問題
- `TEST-`：測試差距
- `MNT-`：可維護性疑慮
- `ARCH-`：架構問題
- `DOC-`：文件差距
- `REQ-`：需求問題

## 輸出需求

1. **一律**在 `bmad-core/core-config.yaml` 的 `qa.qaLocation/gates` 建立閘門檔案
2. **一律**將此確切格式附加至故事的 QA 結果區段：

   ```text
   閘門：{STATUS} → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
   ```

3. 將 status_reason 保持在最多 1-2 句話
4. 確切使用嚴重性值：`low`、`medium` 或 `high`

## 範例故事更新

建立閘門檔案後，附加至故事的 QA 結果區段：

```markdown
## QA 結果

### 審查日期：2025-01-12

### 審查者：Quinn (測試架構師)

[... 現有審查內容 ...]

### 閘門狀態

閘門：疑慮 → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
```

## 主要原則

- 保持最小化和可預測性
- 固定的嚴重性等級 (低/中/高)
- 一律寫入標準路徑
- 一律使用閘門參考更新故事
- 清晰、可行的發現