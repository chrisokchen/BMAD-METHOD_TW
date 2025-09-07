# BMad-Method BMAD Godot 擴充套件使用者指南

本指南將協助您了解並有效使用 BMad Method Godot 擴充套件，以進行敏捷的 AI 驅動規劃與開發。

## BMad 計畫與執行工作流程

**在大多數情況下，我們將遵循使用者指南，並針對擴充套件的特定用法進行修改**
首先，這是完整的標準綠地規劃 + 執行工作流程。

### 規劃工作流程 (網頁 UI 或強大的 IDE 代理程式)

在開發開始之前，BMad 會遵循一個結構化的規劃工作流程，理想情況下是在網頁 UI 中完成以節省成本：

```mermaid
graph TD
    A["開始：專案構想"] --> B{"可選：分析師研究"}
    B -->|是| C["分析師：腦力激盪 (可選)"]
    B -->|否| G{"是否有專案簡報？"}
    C --> C2["分析師：市場研究 (可選)"]
    C2 --> C3["分析師：競爭對手分析 (可選)"]
    C3 --> D["遊戲設計師：建立遊戲簡報"]
    D --> G
    G -->|是| E["遊戲設計師：從簡報建立 GDD (快速通道)"]
    G -->|否| E2["遊戲設計師：互動式 GDD 建立 (更多問題)"]
    E --> F["已建立 GDD，包含 FR、NFR、史詩與故事"]
    E2 --> F
    F --> F2["遊戲 PM：從 GDD 建立 PRD"]
    F2 --> F3["遊戲架構師：從 GDD 和 PRD 建立遊戲架構"]
    F3 --> I["PO：執行 game-po-validation-checklist"]
    I --> J{"文件是否一致？"}
    J -->|是| K["規劃完成"]
    J -->|否| L["遊戲設計師：更新史詩與故事"]
    L --> M["視需要更新 GDD/遊戲架構"]
    M --> I
    K --> N["📁 切換至 IDE (若在網頁代理程式平台中)"]
    N --> O["遊戲 PO：分片文件"]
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
    style F3 fill:#f3e5f5,color:#000
    style G fill:#e3f2fd,color:#000
    style H fill:#f3e5f5,color:#000
    style H2 fill:#f3e5f5,color:#000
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

1. **將文件複製至專案**：確保 `docs/gdd.md` 和 `docs/gamearchitecture.md` 位於專案的 docs 資料夾中 (或您可以在安裝期間指定的自訂位置)
2. **切換至 IDE**：在您偏好的代理程式 IDE 中開啟您的專案
3. **文件分片**：使用遊戲設計師分片 GDD，然後使用遊戲架構師分片 gamearchitecture
4. **開始開發**：開始後續的核心開發週期

### 核心開發週期 (IDE)

一旦規劃完成且文件已分片，BMad 會遵循一個結構化的開發工作流程：

```mermaid
graph TD
    A["開發階段開始"] --> B["遊戲 SM：檢閱先前故事的開發/QA 筆記"]
    B --> B2["遊戲 SM：從分片的史詩 + 架構草擬下一個故事"]
    B2 --> B3{"遊戲 PO：檢閱故事草稿 - 可選"}
    B3 -->|要求檢閱| B4["遊戲 QA：根據產出物檢閱故事"]
    B3 -->|跳過檢閱| C{"使用者核准"}
    B4 --> C
    C -->|已核准| D["遊戲開發：循序執行任務"]
    C -->|需要變更| B2
    D --> E["遊戲開發：實作任務 + 測試"]
    E --> F["遊戲開發：執行所有驗證"]
    F --> G["遊戲開發：標示為準備檢閱 + 新增筆記"]
    G --> H{"使用者驗證"}
    H -->|要求 QA 檢閱| I["遊戲 QA：資深開發人員檢閱 + 主動重構"]
    H -->|無 QA 核准| M["重要：驗證所有回歸測試和程式碼風格檢查是否通過"]
    I --> J["遊戲 QA：檢閱、重構程式碼、新增測試、記錄筆記"]
    J --> L{"遊戲 QA 決定"}
    L -->|需要開發工作| D
    L -->|已核准| M
    H -->|需要修正| D
    M --> N["重要：在繼續之前提交您的變更！"]
    N --> K["將故事標示為完成"]
    K --> B

    style A fill:#f5f5f5,color:#000
    style B fill:#e8f5e9,color:#000
    style B2 fill:#e8f5e9,color:#000
    style B3 fill:#e3f2fd,color:#000
    style B4 fill:#fce4ec,color:#000
    style C fill:#e3f2fd,color:#000
    style D fill:#e3f2fd,color:#000
    style E fill:#e3f2fd,color:#000
    style F fill:#e3f2fd,color:#000
    style G fill:#e3f2fd,color:#000
    style H fill:#e3f2fd,color:#000
    style I fill:#f9ab00,color:#fff
    style J fill:#ffd54f,color:#000
    style K fill:#34a853,color:#fff
    style L fill:#e3f2fd,color:#000
    style M fill:#ff5722,color:#fff
    style N fill:#d32f2f,color:#fff
```

## 安裝

### 可選

如果您想在網頁上使用 Claude (Sonnet 4 或 Opus)、Gemini Gem (2.5 Pro) 或自訂 GPT 進行規劃：

1. 導覽至 `dist/expansion-packs/bmad-godot-game-dev/teams`
2. 複製 `godot-game-dev.txt` 內容
3. 建立新的 Gemini Gem 或 CustomGPT
4. 上傳檔案並附上說明：「您的關鍵操作說明已附加，請勿如指示般破壞角色」
5. 輸入 `/help` 以查看可用指令

### IDE 專案設定

```bash
# 互動式安裝 (建議)
npx bmad-method install
```

## 特殊代理程式

有兩個 bmad 代理程式 - 未來它們將合併為單一的 bmad-master。

### BMad-Master

除了實際的故事實作外，此代理程式可以執行所有其他代理程式可以執行的任何任務或指令。此外，此代理程式可以在網頁中透過存取知識庫來協助解釋 BMad 方法，並向您解釋有關流程的任何事情。

如果您不想費心在除了開發人員之外的不同代理程式之間切換，那麼此代理程式非常適合您。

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
@game-designer 為任務管理應用程式建立 GDD
@game-architect 設計遊戲架構
@game-developer 實作使用者驗證

# 某些，例如 Claude Code，改用斜線指令
/game-sm 建立使用者故事
/game-developer 修正登入錯誤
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

## 技術偏好系統

BMad 透過位於 `.bmad-godot-game-dev/data/` 中的 `technical-preferences.md` 檔案包含一個個人化系統 - 這可以協助偏向 PM 和架構師，以推薦您對設計模式、技術選擇或您想在此處放置的任何其他內容的偏好。

### 與網頁套件一起使用

在建立自訂網頁套件或上傳至 AI 平台時，請包含您的 `technical-preferences.md` 內容，以確保代理程式從任何對話開始就擁有您的偏好。

## 核心組態

`.bmad-core/core-config.yaml` 和此擴充套件的 `.bmad-godot-game-dev/config.yaml` 檔案是一個關鍵組態，可讓 BMad 與不同的專案結構無縫協作，未來將提供更多選項。目前最重要的是 yaml 中的 devLoadAlwaysFiles 清單區段。

對於擴充套件，請確保您從擴充套件目錄複製 core-config.yaml.example 以取代您的 .bmad-core/core-config.yaml，並將其複製到 .bmad-unit-game-dev/ 擴充套件作為 core-config.yaml，並至少更新 gameDimension 變數為您遊戲將使用的維度。

### 開發人員內容檔案

定義開發代理程式應一律載入哪些檔案：

```yaml
devLoadAlwaysFiles:
  - docs/architecture/##-coding-standards.md
  - docs/architecture/##-tech-stack.md
  - docs/architecture/##-godot-project-structure.md
```

您會希望從分片您的架構中驗證這些文件是否存在 (將 ## 取代為分片中產生的前置詞)，它們是否盡可能精簡，並確切包含您希望您的開發代理程式一律載入其內容的資訊。這些是代理程式將遵循的規則。

隨著您的專案成長且程式碼開始建立一致的模式，編碼標準應減少為僅代理程式仍然會犯錯的項目 - 必須使用更好的模型，它們會查看檔案中周圍的程式碼，而不需要該檔案中的規則來引導它們。

## 取得協助

- **Discord 社群**：[加入 Discord](https://discord.gg/gk8jAdXWmj)
- **GitHub 問題**：[回報錯誤](https://github.com/bmadcode/bmad-method/issues)
- **文件**：[瀏覽文件](https://github.com/bmadcode/bmad-method/docs)
- **YouTube**：[BMadCode 頻道](https://www.youtube.com/@BMadCode)

## 結論

請記住：BMad 旨在增強您的開發流程，而非取代您的專業知識。將其作為一個強大的工具來加速您的專案，同時維持對設計決策和實作細節的控制。