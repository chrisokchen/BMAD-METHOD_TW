<!-- 由 BMAD™ Core 提供支援 -->

# BMad 文件範本規格

## 總覽

BMad 文件範本以 YAML 格式定義，以驅動互動式文件產生和代理程式互動。範本將結構定義與內容產生分開，使其對人類和 LLM 代理程式都友善。

## 範本結構

```yaml
template:
  id: template-identifier
  name: Human Readable Template Name
  version: 1.0
  output:
    format: markdown
    filename: default-path/to/{{filename}}.md
    title: '{{variable}} Document Title'

workflow:
  mode: interactive
  elicitation: advanced-elicitation

sections:
  - id: section-id
    title: Section Title
    instruction: |
      Detailed instructions for the LLM on how to handle this section
    # ... 其他區段屬性
```

## 核心欄位

### 範本中繼資料

- **id**：範本的唯一識別碼
- **name**：顯示在 UI 中的人類可讀名稱
- **version**：用於追蹤變更的範本版本
- **output.format**：文件範本的預設「markdown」
- **output.filename**：預設輸出檔案路徑 (可包含變數)
- **output.title**：文件標題 (在 markdown 中成為 H1)

### 工作流程組態

- **workflow.mode**：預設互動模式 (「interactive」或「yolo」)
- **workflow.elicitation**：要使用的引出任務 (「advanced-elicitation」)

## 區段屬性

### 必要欄位

- **id**：唯一的區段識別碼
- **title**：區段標題文字
- **instruction**：給予 LLM 如何處理此區段的詳細指引

### 選用欄位

#### 內容控制

- **type**：結構化區段的內容類型提示
- **template**：區段內容的固定範本文字
- **item_template**：區段內可重複項目的範本
- **prefix**：編號項目的前置詞 (例如「FR」、「NFR」)

#### 行為旗標

- **elicit**：布林值 - 在區段呈現後套用引出
- **repeatable**：布林值 - 區段可重複多次
- **condition**：字串 - 包含區段的條件 (例如「has ui requirements」)

#### 代理程式權限

- **owner**：字串 - 最初建立/填入此區段的代理程式角色
- **editors**：陣列 - 允許修改此區段的代理程式角色清單
- **readonly**：布林值 - 區段在初次建立後無法修改

#### 內容指引

- **examples**：範例內容陣列 (不包含在輸出中)
- **choices**：包含常見決策選項的物件
- **placeholder**：預設預留位置文字

#### 結構

- **sections**：巢狀子區段陣列

## 支援的類型

### 內容類型

- **bullet-list**：無序清單項目
- **numbered-list**：可選前置詞的有序清單
- **paragraphs**：自由格式段落文字
- **table**：結構化表格資料
- **code-block**：程式碼或組態區塊
- **template-text**：具有變數替換的固定範本
- **mermaid**：具有指定類型和詳細資料的 Mermaid 圖表

### 特殊類型

- **repeatable-container**：多個執行個體的容器
- **conditional-block**：根據條件顯示的內容
- **choice-selector**：向使用者呈現選項

## 進階功能

### 變數替換

在標題、範本和內容中使用 `{{variable_name}}`：

```yaml
title: '史詩 {{epic_number}} {{epic_title}}'
template: '身為 {{user_type}}，我想要 {{action}}，以便 {{benefit}}。'
```

### 條件式區段

```yaml
- id: ui-section
  title: 使用者介面設計
  condition: 專案具有 UX/UI 需求
  instruction: 僅在專案具有 UI 元件時包含
```

### 選項整合

```yaml
choices:
  architecture: [單體式、微服務、無伺服器]
  testing: [僅單元測試、單元 + 整合測試、完整金字塔]
```

### Mermaid 圖表

```yaml
- id: system-architecture
  title: 系統架構圖
  type: mermaid
  instruction: 建立一個顯示關鍵元件和資料流程的系統架構圖
  mermaid_type: flowchart
  details: |
    顯示下列元件：
    - 使用者介面層
    - API 閘道
    - 核心服務
    - 資料庫層
    - 外部整合
```

**支援的 mermaid_type 值：**

**核心圖表類型：**

- `flowchart` - 流程圖和程序圖
- `sequenceDiagram` - 用於互動的循序圖
- `classDiagram` - 類別關係圖 (UML)
- `stateDiagram` - 狀態轉換圖
- `erDiagram` - 實體關係圖
- `gantt` - 用於時間軸的甘特圖
- `pie` - 用於資料視覺化的圓餅圖

**進階圖表類型：**

- `journey` - 使用者旅程圖
- `mindmap` - 用於腦力激盪的心智圖
- `timeline` - 用於時間順序事件的時間軸圖
- `quadrantChart` - 用於資料分類的象限圖
- `xyChart` - XY 圖 (長條圖、折線圖)
- `sankey` - 用於流程視覺化的桑基圖

**專業類型：**

- `c4Context` - C4 內容圖 (實驗性)
- `requirement` - 需求圖
- `packet` - 網路封包圖
- `block` - 方塊圖
- `kanban` - 看板

### 代理程式權限範例

```yaml
- id: story-details
  title: 故事
  owner: scrum-master
  editors: [scrum-master]
  readonly: false
  sections:
    - id: dev-notes
      title: 開發人員筆記
      owner: dev-agent
      editors: [dev-agent]
      readonly: false
      instruction: 實作筆記和技術細節
    - id: qa-results
      title: QA 結果
      owner: qa-agent
      editors: [qa-agent]
      readonly: true
      instruction: 品質保證測試結果
```

### 可重複區段

```yaml
- id: epic-details
  title: 史詩 {{epic_number}} {{epic_title}}
  repeatable: true
  sections:
    - id: story
      title: 故事 {{epic_number}}.{{story_number}} {{story_title}}
      repeatable: true
      sections:
        - id: criteria
          title: 驗收標準
          type: numbered-list
          item_template: '{{criterion_number}}: {{criteria}}'
          repeatable: true
```

### 程式碼區塊範例

````yaml
examples:
  - 'FR6: 系統必須在 2 秒內驗證使用者'
  - |
    ```mermaid
    sequenceDiagram
        participant User
        participant API
        participant DB
        User->>API: POST /login
        API->>DB: 驗證憑證
        DB-->>API: 使用者資料
        API-->>User: JWT 權杖
    ```
  - |
    **架構決策記錄**

    **決策**：使用 PostgreSQL 作為主要資料庫
    **理由**：需要 ACID 合規性和 JSON 支援
    **後果**：需要資料庫管理專業知識
````

## 區段階層

範本定義了從第一個 H2 開始的完整文件結構 - 每個層級都是下一個 H#：

```yaml
sections:
  - id: overview
    title: 專案總覽
    sections:
      - id: goals
        title: 目標
      - id: scope
        title: 範圍
        sections:
          - id: in-scope
            title: 範圍內
          - id: out-scope
            title: 範圍外
```

## 處理流程

1. **解析範本**：載入並驗證 YAML 結構
2. **初始化工作流程**：設定互動模式和引出
3. **處理區段**：依序處理每個區段：
   - 檢查條件
   - 套用指示
   - 產生內容
   - 處理選項和變數
   - 若有指定則套用引出
   - 處理巢狀區段
4. **產生輸出**：建立乾淨的 markdown 文件

## 最佳實務

### 範本設計

- 保持指示清晰具體
- 對於複雜內容使用範例
- 邏輯地組織區段
- 包含所有必要的 LLM 指引

### 內容指示

- 明確說明預期格式
- 包含決策理由
- 指定互動模式
- 需要時參考其他文件

### 變數命名

- 使用描述性變數名稱
- 遵循一致的命名慣例
- 記錄預期的變數值

### 範例用法

- 為複雜區段提供具體範例
- 包含簡單和複雜的案例
- 使用真實的專案情境
- 在有幫助時包含程式碼區塊和圖表

## 驗證

範本應針對以下項目進行驗證：

- 有效的 YAML 語法
- 必要欄位存在
- 一致的區段 ID
- 適當的巢狀結構
- 有效的變數參考

## 從舊版遷移

從 markdown+frontmatter 範本轉換時：

1. 將內嵌的 `[[LLM:]]` 指示提取到 `instruction` 欄位
2. 將 `<<REPEAT>>` 區塊轉換為 `repeatable: true` 區段
3. 將 `^^CONDITIONS^^` 提取到 `condition` 欄位
4. 將 `@{examples}` 移動到 `examples` 陣列
5. 將 `{{placeholders}}` 轉換為適當的變數語法

此規格確保範本既人類可讀又機器可處理，同時維持複雜文件產生所需的彈性。