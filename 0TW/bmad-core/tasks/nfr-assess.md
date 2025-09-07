<!-- 由 BMAD™ Core 提供支援 -->

# nfr-assess

快速 NFR 驗證，著重於四大核心：安全性、效能、可靠性、可維護性。

## 輸入

```yaml
required:
  - story_id: '{epic}.{story}' # 例如："1.3"
  - story_path: `bmad-core/core-config.yaml` for the `devStoryLocation`

optional:
  - architecture_refs: `bmad-core/core-config.yaml` for the `architecture.architectureFile`
  - technical_preferences: `bmad-core/core-config.yaml` for the `technicalPreferences`
  - acceptance_criteria: From story file
```

## 目的

評估故事的非功能性需求並產生：

1. 用於閘門檔案 `nfr_validation` 區段的 YAML 區塊
2. 儲存至 `qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md` 的簡要 markdown 評估

## 流程

### 0. 缺少輸入的故障安全機制

如果找不到 story_path 或故事檔案：

- 仍然建立評估檔案並附註：「找不到來源故事」
- 將所有選定的 NFR 設定為「疑慮」，並附註：「目標未知/缺少證據」
- 繼續評估以提供價值

### 1. 引出範圍

**互動模式：** 詢問要評估哪些 NFR
**非互動模式：** 預設為四大核心 (安全性、效能、可靠性、可維護性)

```text
我應該評估哪些 NFR？(輸入數字或按 Enter 使用預設值)
[1] 安全性 (預設)
[2] 效能 (預設)
[3] 可靠性 (預設)
[4] 可維護性 (預設)
[5] 可用性
[6] 相容性
[7] 可攜性
[8] 功能適用性

> [Enter for 1-4]
```

### 2. 檢查閾值

在下列位置尋找 NFR 需求：

- 故事驗收標準
- `docs/architecture/*.md` 檔案
- `docs/technical-preferences.md`

**互動模式：** 詢問缺少的閾值
**非互動模式：** 標示為「疑慮」，並附註：「目標未知」

```text
找不到效能需求。您的目標回應時間是多少？
> API 呼叫 200 毫秒

找不到安全性需求。必要的驗證方法為何？
> 使用更新權杖的 JWT
```

**未知目標政策：** 如果目標遺失且未提供，則將狀態標示為「疑慮」，並附註：「目標未知」

### 3. 快速評估

對於每個選定的 NFR，檢查：

- 是否有證據證明已實作？
- 我們可以驗證它嗎？
- 是否有明顯的差距？

### 4. 產生輸出

## 輸出 1：閘道 YAML 區塊

僅為實際評估的 NFR 產生 (無預留位置)：

```yaml
# 閘門 YAML (複製/貼上)：
nfr_validation:
  _assessed: [security, performance, reliability, maintainability]
  security:
    status: CONCERNS
    notes: '驗證端點上沒有速率限制'
  performance:
    status: PASS
    notes: '已驗證回應時間 < 200 毫秒'
  reliability:
    status: PASS
    notes: '已實作錯誤處理和重試'
  maintainability:
    status: CONCERNS
    notes: '測試涵蓋率為 65%，目標為 80%'
```

## 確定性狀態規則

- **失敗**：任何選定的 NFR 有嚴重差距或目標明顯未達成
- **疑慮**：沒有失敗，但任何 NFR 未知/部分/缺少證據
- **通過**：所有選定的 NFR 皆符合目標並有證據

## 品質分數計算

```
quality_score = 100
- 每個失敗屬性扣 20 分
- 每個疑慮屬性扣 10 分
下限為 0，上限為 100
```

如果 `technical-preferences.md` 定義了自訂權重，則改用那些權重。

## 輸出 2：簡要評估報告

**一律儲存至：** `qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`

```markdown
# NFR 評估：{epic}.{story}

日期：{date}
審查員：Quinn

<!-- 注意：找不到來源故事 (若適用) -->

## 摘要

- 安全性：疑慮 - 缺少速率限制
- 效能：通過 - 符合 <200 毫秒的需求
- 可靠性：通過 - 適當的錯誤處理
- 可維護性：疑慮 - 測試涵蓋率低於目標

## 嚴重問題

1. **沒有速率限制** (安全性)
   - 風險：可能遭受暴力攻擊
   - 修正：在驗證端點新增速率限制中介軟體

2. **測試涵蓋率 65%** (可維護性)
   - 風險：未測試的程式碼路徑
   - 修正：為未涵蓋的分支新增測試

## 快速修正

- 新增速率限制：約 2 小時
- 提高測試涵蓋率：約 4 小時
- 新增效能監控：約 1 小時
```

## 輸出 3：故事更新行

**以此行結尾，供審查任務引用：**

```
NFR 評估：qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md
```

## 輸出 4：閘門整合行

**一律在結尾列印：**

```
閘門 NFR 區塊已準備就緒 → 在 nfr_validation 下貼入 qa.qaLocation/gates/{epic}.{story}-{slug}.yml
```

## 評估標準

### 安全性

**通過條件：**

- 已實作驗證
- 已強制執行授權
- 已存在輸入驗證
- 沒有硬式編碼的密鑰

**疑慮條件：**

- 缺少速率限制
- 加密薄弱
- 授權不完整

**失敗條件：**

- 沒有驗證
- 硬式編碼的憑證
- SQL 注入漏洞

### 效能

**通過條件：**

- 符合回應時間目標
- 沒有明顯的瓶頸
- 合理的資源使用

**疑慮條件：**

- 接近限制
- 缺少索引
- 沒有快取策略

**失敗條件：**

- 超過回應時間限制
- 記憶體洩漏
- 未最佳化的查詢

### 可靠性

**通過條件：**

- 已存在錯誤處理
- 優雅降級
- 需要時重試邏輯

**疑慮條件：**

- 某些錯誤案例未處理
- 沒有斷路器
- 缺少健康狀態檢查

**失敗條件：**

- 沒有錯誤處理
- 發生錯誤時當機
- 沒有復原機制

### 可維護性

**通過條件：**

- 測試涵蓋率符合目標
- 程式碼結構良好
- 已存在文件

**疑慮條件：**

- 測試涵蓋率低於目標
- 某些程式碼重複
- 缺少文件

**失敗條件：**

- 沒有測試
- 高度耦合的程式碼
- 沒有文件

## 快速參考

### 要檢查的內容

```yaml
security:
  - 驗證機制
  - 授權檢查
  - 輸入驗證
  - 密鑰管理
  - 速率限制

performance:
  - 回應時間
  - 資料庫查詢
  - 快取使用
  - 資源消耗

reliability:
  - 錯誤處理
  - 重試邏輯
  - 斷路器
  - 健康狀態檢查
  - 記錄

maintainability:
  - 測試涵蓋率
  - 程式碼結構
  - 文件
  - 相依性
```

## 主要原則

- 預設專注於四大核心 NFR
- 快速評估，而非深度分析
- 閘門就緒的輸出格式
- 簡要、可行的發現
- 略過不適用的部分
- 確定性狀態規則以求一致性
- 未知目標 → 疑慮，而非猜測

---

## 附錄：ISO 25010 參考

<details>
<summary>完整的 ISO 25010 品質模型 (點擊展開)</summary>

### 所有 8 個品質特性

1. **功能適用性**：完整性、正確性、適當性
2. **效能效率**：時間行為、資源使用、容量
3. **相容性**：共存性、互通性
4. **可用性**：可學習性、可操作性、無障礙性
5. **可靠性**：成熟度、可用性、容錯性
6. **安全性**：機密性、完整性、真實性
7. **可維護性**：模組化、可重複使用性、可測試性
8. **可攜性**：適應性、可安裝性

在評估超出四大核心時使用這些。

</details>

<details>
<summary>範例：深度效能分析 (點擊展開)</summary>

```yaml
performance_deep_dive:
  response_times:
    p50: 45ms
    p95: 180ms
    p99: 350ms
  database:
    slow_queries: 2
    missing_indexes: ['users.email', 'orders.user_id']
  caching:
    hit_rate: 0%
    recommendation: '為工作階段資料新增 Redis'
  load_test:
    max_rps: 150
    breaking_point: 200 rps
```

</details>