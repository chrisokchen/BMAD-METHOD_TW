# BMad 方法 — 使用者指南

本指南將協助您了解並有效使用 BMad 方法，以進行敏捷的 AI 驅動規劃與開發。

## BMad 計畫與執行工作流程

首先，這是完整的標準綠地規劃 + 執行工作流程。棕地與此非常相似，但建議先在簡單的專案上了解此綠地，再處理棕地專案。BMad 方法需要安裝到新專案資料夾的根目錄。對於規劃階段，您可以選擇性地使用強大的網頁代理程式來執行，這可能會以較低的成本獲得更高品質的結果，如果您在某些代理工具中提供自己的 API 金鑰或點數，則成本會更高。對於規劃，強大的思維模型和更大的背景，以及與代理程式作為合作夥伴一起工作，將會獲得最佳結果。

如果您打算將 BMad 方法與棕地專案 (現有專案) 一起使用，請檢閱 **[在棕地中工作](./working-in-the-brownfield.md)**。

如果下方的圖表無法呈現，請安裝 Markdown All in One 以及 Markdown Preview Mermaid Support 外掛程式至 VSCode (或其中一個分支複製品)。安裝這些外掛程式後，如果您在開啟時右鍵點擊索引標籤，應該會有一個「開啟預覽」選項，或查看 IDE 文件。

### 規劃工作流程 (網頁 UI 或強大的 IDE 代理程式)

在開發開始之前，BMad 會遵循一個結構化的規劃工作流程，理想情況下是在網頁 UI 中完成以節省成本：

```mermaid
graph TD
    A["開始：專案構想"] --> B{"可選：分析師研究"}
    B -->|是| C["分析師：腦力激盪 (可選)"]
    B -->|否| G{"是否有專案簡報？"}
    C --> C2["分析師：市場研究 (可選)"]
    C2 --> C3["分析師：競爭對手分析 (可選)"]
    C3 --> D["分析師：建立專案簡報"]
    D --> G
    G -->|是| E["PM：從簡報建立 PRD (快速通道)"]
    G -->|否| E2["PM：互動式 PRD 建立 (更多問題)"]
    E --> F["已建立 PRD，包含 FR、NFR、史詩與故事"]
    E2 --> F
    F --> F2{"需要 UX？"}
    F2 -->|是| F3["UX 專家：建立前端規格"]
    F2 -->|否| H["架構師：從 PRD 建立架構"]
    F3 --> F4["UX 專家：為 Lovable/V0 產生 UI 提示 (可選)"]
    F4 --> H2["架構師：從 PRD + UX 規格建立架構"]
    H --> Q{"早期測試策略？(可選)"}
    H2 --> Q
    Q -->|是| R["QA：高風險領域的早期測試架構輸入"]
    Q -->|否| I
    R --> I["PO：執行主要檢查清單"]
    I --> J{"文件是否一致？"}
    J -->|是| K["規劃完成"]
    J -->|否| L["PO：更新史詩與故事"]
    L --> M["視需要更新 PRD/架構"]
    M --> I
    K --> N["📁 切換至 IDE (若在網頁代理程式平台中)"]
    N --> O["PO：分片文件"]
    O --> P["準備好進行 SM/開發週期"]

    style A fill:#f5f5f5,color:#000
    style B fill:#e3f2fd,color:#000
    style C fill:#e8f5e9,color:#000
    style C2 fill:#e8f5e9,color:#000
    style C3 fill:#e8f5e9,color:#000
    style D fill:#e8f5e9,color:#000
    style E fill:#fff3e0,color:#000
    style E2 fill:#fff3e0,color:#000
    style F fill:#fff3e0,color:#000
    style F2 fill:#e3f2fd,color:#000
    style F3 fill:#e1f5fe,color:#000
    style F4 fill:#e1f5fe,color:#000
    style G fill:#e3f2fd,color:#000
    style H fill:#f3e5f5,color:#000
    style H2 fill:#f3e5f5,color:#000
    style Q fill:#e3f2fd,color:#000
    style R fill:#ffd54f,color:#000
    style I fill:#f9ab00,color:#fff
    style J fill:#e3f2fd,color:#000
    style K fill:#34a853,color:#fff
    style L fill:#f9ab00,color:#fff
    style M fill:#fff3e0,color:#000
    style N fill:#1a73e8,color:#fff
    style O fill:#f9ab00,color:#fff
    style P fill:#34a853,color:#fff
```

#### 網頁 UI 至 IDE 轉換

**關鍵轉換點**：一旦 PO 確認文件一致，您必須從網頁 UI 切換至 IDE 以開始開發工作流程：

1. **將文件複製至專案**：確保 `docs/prd.md` 和 `docs/architecture.md` 位於專案的 docs 資料夾中 (或您可以在安裝期間指定的自訂位置)
2. **切換至 IDE**：在您偏好的代理程式 IDE 中開啟您的專案
3. **文件分片**：使用 PO 代理程式分片 PRD，然後分片架構
4. **開始開發**：開始後續的核心開發週期

#### 規劃產出物 (標準路徑)

```text
PRD              → docs/prd.md
架構     → docs/architecture.md
分片史詩    → docs/epics/
分片故事  → docs/stories/
QA 評估   → docs/qa/assessments/
QA 閘門         → docs/qa/gates/
```

### 核心開發週期 (IDE)

一旦規劃完成且文件已分片，BMad 會遵循一個結構化的開發工作流程：

```mermaid
graph TD
    A["開發階段開始"] --> B["SM：檢閱先前故事的開發/QA 筆記"]
    B --> B2["SM：從分片的史詩 + 架構草擬下一個故事"]
    B2 --> S{"高風險故事？(可選)"}
    S -->|是| T["QA：對草稿故事執行 *risk + *design"]
    S -->|否| B3
    T --> U["已建立測試策略與風險設定檔"]
    U --> B3{"PO：驗證故事草稿 (可選)"}
    B3 -->|要求驗證| B4["PO：根據產出物驗證故事"]
    B3 -->|跳過驗證| C{"使用者核准"}
    B4 --> C
    C -->|已核准| D["開發：循序執行任務"]
    C -->|需要變更| B2
    D --> E["開發：實作任務 + 測試"]
    E --> V{"開發中期 QA 檢查？(可選)"}
    V -->|是| W["QA：*trace 或 *nfr 以進行早期驗證"]
    V -->|否| F
    W --> X["開發：處理涵蓋範圍/NFR 差距"]
    X --> F["開發：執行所有驗證"]
    F --> G["開發：標示為準備檢閱 + 新增筆記"]
    G --> H{"使用者驗證"}
    H -->|要求 QA 檢閱| I["QA：測試架構師檢閱 + 品質閘門"]
    H -->|無 QA 核准| M["重要：驗證所有回歸測試和程式碼風格檢查是否通過"]
    I --> J["QA：測試架構分析 + 主動重構"]
    J --> L{"QA 決定"}
    L -->|需要開發工作| D
    L -->|已核准| M
    H -->|需要修正| D
    M --> N["重要：在繼續之前提交您的變更！"]
    N --> Y{"需要閘門更新？"}
    Y -->|是| Z["QA：*gate 以更新狀態"]
    Y -->|否| K
    Z --> K["將故事標示為完成"]
    K --> B

    style A fill:#f5f5f5,color:#000
    style B fill:#e8f5e9,color:#000
    style B2 fill:#e8f5e9,color:#000
    style S fill:#e3f2fd,color:#000
    style T fill:#ffd54f,color:#000
    style U fill:#ffd54f,color:#000
    style B3 fill:#e3f2fd,color:#000
    style B4 fill:#fce4ec,color:#000
    style C fill:#e3f2fd,color:#000
    style D fill:#e3f2fd,color:#000
    style E fill:#e3f2fd,color:#000
    style V fill:#e3f2fd,color:#000
    style W fill:#ffd54f,color:#000
    style X fill:#e3f2fd,color:#000
    style F fill:#e3f2fd,color:#000
    style G fill:#e3f2fd,color:#000
    style H fill:#e3f2fd,color:#000
    style I fill:#f9ab00,color:#fff
    style J fill:#ffd54f,color:#000
    style K fill:#34a853,color:#fff
    style L fill:#e3f2fd,color:#000
    style M fill:#ff5722,color:#fff
    style N fill:#d32f2f,color:#fff
    style Y fill:#e3f2fd,color:#000
    style Z fill:#ffd54f,color:#000
```

## 先決條件

在安裝 BMad 方法之前，請確保您已安裝：

- **Node.js** ≥ 18, **npm** ≥ 9
- **Git** 已安裝並設定
- **(可選)** VS Code 搭配「Markdown All in One」+「Markdown Preview Mermaid Support」擴充功能

## 安裝

### 可選

如果您想在網頁上使用 Claude (Sonnet 4 或 Opus)、Gemini Gem (2.5 Pro) 或自訂 GPT 進行規劃：

1. 導覽至 `dist/teams/`
2. 複製 `team-fullstack.txt`
3. 建立新的 Gemini Gem 或 CustomGPT
4. 上傳檔案並附上說明：「您的關鍵操作說明已附加，請勿如指示般破壞角色」
5. 輸入 `/help` 以查看可用指令

### IDE 專案設定

```bash
# 互動式安裝 (建議)
npx bmad-method install
```

### Codex (CLI & 網頁)

BMAD 透過 `AGENTS.md` 和已提交的核心代理程式檔案與 OpenAI Codex 整合。

- 兩種安裝模式：
  - Codex (僅限本機)：保持 `.bmad-core/` 被忽略以進行本機開發。
    - `npx bmad-method install -f -i codex -d .`
  - 啟用 Codex 網頁：確保 `.bmad-core/` 被追蹤，以便您可以為 Codex Web 提交它。
    - `npx bmad-method install -f -i codex-web -d .`

- 產生的內容：
  - 專案根目錄的 `AGENTS.md`，其中包含一個 BMAD 區段，其中包含
    - 如何與 Codex (CLI & 網頁) 一起使用
    - 代理程式目錄 (標題、ID、何時使用)
    - 每個代理程式的詳細區段，包含來源路徑、何時使用、啟用措辭和 YAML
    - 具有快速使用說明的任務
  - 如果存在 `package.json`，則會新增有用的指令碼：
    - `bmad:refresh`、`bmad:list`、`bmad:validate`

- 使用 Codex：
  - CLI：在專案根目錄中執行 `codex` 並自然地提示，例如，「作為開發人員，實作…」。
  - 網頁：提交 `.bmad-core/` 和 `AGENTS.md`，然後在 Codex 中開啟儲存庫並以相同的方式提示。

- 變更後重新整理：
  - 重新執行適當的安裝模式 (`codex` 或 `codex-web`) 以更新 `AGENTS.md` 中的 BMAD 區塊。

## 特殊代理程式

有兩個 BMad 代理程式 — 未來它們將合併為單一的 BMad-Master。

### BMad-Master

除了實際的故事實作外，此代理程式可以執行所有其他代理程式可以執行的任何任務或指令。此外，此代理程式可以在網頁中透過存取知識庫來協助解釋 BMad 方法，並向您解釋有關流程的任何事情。

如果您不想費心在除了開發人員之外的不同代理程式之間切換，那麼此代理程式非常適合您。只要記住，隨著內容的增加，代理程式的效能會下降，因此指示代理程式壓縮對話並以壓縮後的對話作為初始訊息開始新的對話非常重要。請經常這樣做，最好在每個故事實作後都這樣做。

### BMad-Orchestrator

此代理程式不應在 IDE 中使用，它是一個重量級的特殊用途代理程式，利用大量內容並可以變形為任何其他代理程式。這僅用於促進網頁套件中的團隊。如果您使用網頁套件，您將會由 BMad Orchestrator 接待。

### 代理程式如何運作

#### 相依性系統

每個代理程式都有一個 YAML 區段，用於定義其相依性：

```yaml
dependencies:
  templates:
    - prd-template.md
    - user-story-template.md
  tasks:
    - create-doc.md
    - shard-doc.md
  data:
    - bmad-kb.md
```

**重點：**

- 代理程式僅載入它們需要的資源 (精簡內容)
- 相依性在捆綁期間會自動解析
- 資源在代理程式之間共享以維持一致性

#### 代理程式互動

**在 IDE 中：**

```bash
# 某些 IDE，例如 Cursor 或 Windsurf，利用手動規則，因此互動是使用「@」符號完成的
@pm 為任務管理應用程式建立 PRD
@architect 設計系統架構
@dev 實作使用者驗證

# 某些 IDE，例如 Claude Code，改用斜線指令
/pm 建立使用者故事
/dev 修正登入錯誤
```

#### 互動模式

- **增量模式**：逐步進行，並附上使用者輸入
- **YOLO 模式**：快速產生，互動最少

## IDE 整合

### IDE 最佳實務

- **內容管理**：僅保留相關檔案在內容中，保持檔案盡可能精簡和集中
- **代理程式選擇**：為任務使用適當的代理程式
- **迭代開發**：以小型、集中的任務進行工作
- **檔案組織**：維持乾淨的專案結構
- **定期提交**：經常儲存您的工作

## 測試架構師 (QA 代理程式)

### 總覽

BMad 中的 QA 代理程式不僅僅是「資深開發人員審查員」 - 它是一個**測試架構師**，在測試策略、品質閘門和風險導向測試方面擁有深厚的專業知識。這個名為 Quinn 的代理程式在品質問題上提供諮詢權威，同時在安全的情況下積極改善程式碼。

#### 快速入門 (基本指令)

```bash
@qa *risk {story}       # 開發前評估風險
@qa *design {story}     # 建立測試策略
@qa *trace {story}      # 開發期間驗證測試涵蓋範圍
@qa *nfr {story}        # 檢查品質屬性
@qa *review {story}     # 完整評估 → 寫入閘門
```

#### 指令別名 (測試架構師)

文件使用簡短形式以求方便。兩種樣式都有效：

```text
*risk    → *risk-profile
*design  → *test-design
*nfr     → *nfr-assess
*trace   → *trace-requirements (或僅 *trace)
*review  → *review
*gate    → *gate
```

### 核心能力

#### 1. 風險分析 (`*risk`)

**時機：** 故事草稿後，開發開始前 (最早的介入點)

識別和評估實作風險：

- **類別**：技術、安全性、效能、資料、業務、營運
- **評分**：機率 × 影響分析 (1-9 分)
- **緩解**：針對每個已識別風險的具體策略
- **閘門影響**：風險 ≥9 觸發失敗，≥6 觸發疑慮 (請參閱 `tasks/risk-profile.md` 以取得權威規則)

#### 2. 測試設計 (`*design`)

**時機：** 故事草稿後，開發開始前 (指導要寫哪些測試)

建立全面的測試策略，包括：

- 每個驗收標準的測試情境
- 適當的測試層級建議 (單元 vs 整合 vs E2E)
- 風險導向的優先順序 (P0/P1/P2)
- 測試資料需求和模擬策略
- CI/CD 整合的執行策略

**範例輸出：**

```yaml
test_summary:
  total: 24
  by_level:
    unit: 15
    integration: 7
    e2e: 2
  by_priority:
    P0: 8 # 必須有 - 與關鍵風險相關
    P1: 10 # 應該有 - 中等風險
    P2: 6 # 可有可無 - 低風險
```

#### 3. 需求追蹤 (`*trace`)

**時機：** 開發期間 (實作中期檢查點)

將需求對應至測試涵蓋範圍：

- 記錄哪些測試驗證每個驗收標準
- 使用 Given-When-Then 以求清晰 (僅文件，非 BDD 程式碼)
- 識別具有嚴重性評分的涵蓋範圍差距
- 建立用於稽核目的的可追溯性矩陣

#### 4. NFR 評估 (`*nfr`)

**時機：** 開發期間或早期審查 (驗證品質屬性)

驗證非功能性需求：

- **四大核心**：安全性、效能、可靠性、可維護性
- **證據導向**：尋找實際的實作證明
- **閘門整合**：NFR 失敗直接影響品質閘門

#### 5. 全面測試架構審查 (`*review`)

**時機：** 開發完成後，故事標示為「準備審查」

當您執行 `@qa *review {story}` 時，Quinn 會執行：

- **需求追蹤**：將每個驗收標準對應至其驗證測試
- **測試層級分析**：確保在單元、整合和 E2E 層級進行適當的測試
- **涵蓋範圍評估**：識別差距和多餘的測試涵蓋範圍
- **主動重構**：在安全的情況下直接改善程式碼品質
- **品質閘門決定**：根據發現發出通過/疑慮/失敗狀態

#### 6. 品質閘門 (`*gate`)

**時機：** 審查修正後或需要更新閘門狀態時

管理品質閘門決定：

- **確定性規則**：通過/疑慮/失敗的明確標準
- **平行權限**：QA 在 `docs/qa/gates/` 中擁有閘門檔案
- **諮詢性質**：提供建議，而非阻礙
- **豁免支援**：在需要時記錄接受的風險

**注意：** 閘門是諮詢性的；團隊選擇自己的品質標準。豁免需要理由、核准人和到期日。請參閱 `templates/qa-gate-tmpl.yaml` 以取得結構描述，以及 `tasks/review-story.md` (閘門規則) 和 `tasks/risk-profile.md` 以取得評分。

### 與測試架構師合作

#### 與 BMad 工作流程整合

測試架構師在整個開發生命週期中提供價值。以下是何時以及如何利用每項功能：

| **階段**          | **指令** | **何時使用**         | **價值**                  | **輸出**                                                     |
| ------------------ | ----------- | ----------------------- | -------------------------- | -------------------------------------------------------------- |
| **故事草擬** | `*risk`     | SM 草擬故事後   | 及早識別陷阱    | `docs/qa/assessments/{epic}.{story}-risk-{YYYYMMDD}.md`        |
|                    | `*design`   | 風險評估後   | 指導開發人員的測試策略 | `docs/qa/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md` |
| **開發**    | `*trace`    | 實作中期      | 驗證測試涵蓋範圍       | `docs/qa/assessments/{epic}.{story}-trace-{YYYYMMDD}.md`       |
|                    | `*nfr`      | 建置功能時 | 及早發現品質問題 | `docs/qa/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`         |
| **審查**         | `*review`   | 故事標示為完成   | 完整品質評估    | 故事中的 QA 結果 + 閘門檔案                                |
| **審查後**    | `*gate`     | 修正問題後     | 更新品質決定    | 已更新的 `docs/qa/gates/{epic}.{story}-{slug}.yml`              |

#### 範例指令

```bash
# 規劃階段 - 在開發開始前執行這些
@qa *risk {draft-story}     # 可能會出什麼問題？
@qa *design {draft-story}   # 我們應該寫哪些測試？

# 開發階段 - 在編碼期間執行這些
@qa *trace {story}          # 我們是否測試了所有內容？
@qa *nfr {story}            # 我們是否符合品質標準？

# 審查階段 - 開發完成時執行
@qa *review {story}         # 全面評估 + 重構

# 審查後 - 解決問題後執行
@qa *gate {story}           # 更新閘門狀態
```

### 強制的品質標準

Quinn 強制執行這些測試品質標準：

- **無不穩定測試**：透過適當的非同步處理確保可靠性
- **無硬性等待**：僅限動態等待策略
- **無狀態且平行安全**：測試獨立執行
- **自我清理**：測試管理自己的測試資料
- **適當的測試層級**：單元用於邏輯，整合用於互動，E2E 用於旅程
- **明確的斷言**：將斷言保留在測試中，而非輔助程式中

### 閘門狀態意義

- **通過**：所有關鍵需求皆符合，無阻礙性問題
- **疑慮**：發現非關鍵性問題，團隊應審查
- **失敗**：應處理的關鍵性問題 (安全性風險、缺少 P0 測試)
- **豁免**：問題已確認但經團隊明確接受

### 特殊情況

**高風險故事：**

- 一律在開發開始前執行 `*risk` 和 `*design`
- 考量開發中期的 `*trace` 和 `*nfr` 檢查點

**複雜整合：**

- 在開發期間執行 `*trace` 以確保所有整合點都已測試
- 使用 `*nfr` 追蹤以驗證跨整合的效能

**效能關鍵：**

- 在開發期間及早且頻繁地執行 `*nfr`
- 在發現效能問題之前不要等到審查

**棕地/舊版程式碼：**

- 從 `*risk` 開始以識別迴歸危險
- 使用 `*review` 並特別注意向後相容性

### 最佳實務

- **及早參與**：在故事草擬期間執行 `*design` 和 `*risk`
- **風險導向的重點**：讓風險評分驅動測試優先順序
- **迭代改善**：使用 QA 回饋來改善未來的故事
- **閘門透明度**：與團隊分享閘門決定
- **持續學習**：QA 文件模式以供團隊知識分享
- **棕地謹慎**：特別注意現有系統中的迴歸風險

### 輸出路徑參考

測試架構師輸出儲存位置的快速參考：

```text
*risk-profile  → docs/qa/assessments/{epic}.{story}-risk-{YYYYMMDD}.md
*test-design   → docs/qa/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md
*trace         → docs/qa/assessments/{epic}.{story}-trace-{YYYYMMDD}.md
*nfr-assess    → docs/qa/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md
*review        → 故事中的 QA 結果區段 + 閘門檔案參考
*gate          → docs/qa/gates/{epic}.{story}-{slug}.yml
```

## 技術偏好系統

BMad 透過位於 `.bmad-core/data/` 中的 `technical-preferences.md` 檔案包含一個個人化系統 - 這可以協助偏向 PM 和架構師，以推薦您對設計模式、技術選擇或您想在此處放置的任何其他內容的偏好。

### 與網頁套件一起使用

在建立自訂網頁套件或上傳至 AI 平台時，請包含您的 `technical-preferences.md` 內容，以確保代理程式從任何對話開始就擁有您的偏好。

## 核心組態

`bmad-core/core-config.yaml` 檔案是一個關鍵組態，可讓 BMad 與不同的專案結構無縫協作，未來將提供更多選項。目前最重要的是 yaml 中的 devLoadAlwaysFiles 清單區段。

### 開發人員內容檔案

定義開發代理程式應一律載入哪些檔案：

```yaml
devLoadAlwaysFiles:
  - docs/architecture/coding-standards.md
  - docs/architecture/tech-stack.md
  - docs/architecture/project-structure.md
```

您會希望從分片您的架構中驗證這些文件是否存在，它們是否盡可能精簡，並確切包含您希望您的開發代理程式一律載入其內容的資訊。這些是代理程式將遵循的規則。

隨著您的專案成長且程式碼開始建立一致的模式，編碼標準應減少為僅包含代理程式仍然需要強制執行的標準。代理程式會查看檔案中周圍的程式碼，以推斷與目前任務相關的編碼標準。

## 取得協助

- **Discord 社群**：[加入 Discord](https://discord.gg/gk8jAdXWmj)
- **GitHub 問題**：[回報錯誤](https://github.com/bmadcode/bmad-method/issues)
- **文件**：[瀏覽文件](https://github.com/bmadcode/bmad-method/docs)
- **YouTube**：[BMadCode 頻道](https://www.youtube.com/@BMadCode)

## 結論

請記住：BMad 旨在增強您的開發流程，而非取代您的專業知識。將其作為一個強大的工具來加速您的專案，同時維持對設計決策和實作細節的控制。