# BMad 知識庫 - Phaser 2D 遊戲開發

## 總覽

這是 BMad-Method (突破性敏捷 AI 驅動開發方法) 的遊戲開發擴充套件，專門使用 Phaser 引擎搭配 JavaScript/TypeScript 建立 2D 遊戲。該系統導入了模組化架構，具備改良的相依性管理、套件最佳化，並支援網頁和 IDE 環境，特別針對 Phaser 2D 遊戲開發工作流程進行了最佳化。

### 遊戲開發的主要功能

- **遊戲專用代理系統**：針對每個遊戲開發角色 (設計師、開發人員、Scrum Master、品保) 的 AI 代理
- **Phaser 最佳化建置系統**：遊戲資產和場景的自動化相依性解析
- **雙重環境支援**：針對網頁 UI 和遊戲開發 IDE 進行了最佳化
- **遊戲開發資源**：Phaser 2D 遊戲的專用範本、任務和檢查清單
- **效能優先方法**：內建跨平台遊戲部署的最佳化模式 (效能目標)
- **TDD 強制執行**：使用 Jest/Mocha 進行測試驅動開發

### 遊戲開發重點

- **目標引擎**：Phaser (最新穩定版)，使用 JavaScript 或 TypeScript
- **平台策略**：跨平台 (桌上型電腦、行動裝置、網頁)，專注於 2D
- **開發方法**：以 TDD 和效能為重點的敏捷故事驅動開發
- **效能目標**：目標裝置上的高效能 (例如，60+ FPS)
- **架構**：使用 Phaser 的場景和遊戲物件的場景式架構
- **語言策略**：JavaScript 用於快速原型製作，TypeScript 用於大型專案

### 何時使用 BMad 進行遊戲開發

- **新遊戲專案 (綠地)**：從概念到部署的完整端對端遊戲開發
- **現有遊戲專案 (棕地)**：功能新增、關卡擴充和遊戲玩法增強
- **遊戲團隊協作**：多個專業角色共同開發遊戲功能
- **遊戲品質保證**：使用 TDD、效能驗證和遊戲玩法平衡進行結構化測試
- **遊戲文件**：專業的遊戲設計文件、技術架構、使用者故事

## BMad 如何運作於遊戲開發

### 核心方法

BMad 將您轉變為「玩家體驗長」- 透過結構化的工作流程指導一支專業的遊戲開發 AI 代理團隊。運作方式如下：

1. **您指導，AI 執行**：您提供遊戲願景和創意決策；代理處理實作細節
2. **專業遊戲代理**：每個代理都精通一個遊戲開發角色 (設計師、開發人員、Scrum Master、品保)
3. **以遊戲為中心的工作流程**：經過驗證的模式引導您從遊戲概念到已部署的 Phaser 遊戲
4. **乾淨的交接**：全新的內容視窗確保代理專注於遊戲開發並保持高效

### 兩階段遊戲開發方法

#### 階段 1：遊戲設計與規劃 (網頁 UI - 符合成本效益)

- 使用大型內容視窗進行全面的遊戲設計
- 產生完整的遊戲設計文件和技術架構
- 利用多個代理進行創意腦力激盪和機制完善
- 一次建立，在整個遊戲開發過程中使用

#### 階段 2：遊戲開發 (IDE - 實作)

- 將遊戲設計文件分片成易於管理的部分
- 針對遊戲功能執行專注的 SM → 開發週期
- 一次一個遊戲故事，循序漸進
- 即時 Phaser 操作、JavaScript/TypeScript 編碼和遊戲測試

### 遊戲開發循環

```text
1. 遊戲 SM 代理 (新聊天) → 從分片文件建立下一個遊戲故事
2. 您 → 審查並核准遊戲故事
3. 遊戲開發代理 (新聊天) → 在 Phaser 中實作核准的遊戲功能 (TDD 優先)
4. 品保代理 (新聊天) → 審查程式碼、強制執行 TDD、驗證效能
5. 您 → 驗證遊戲功能完成度和效能目標
6. 重複直到遊戲史詩完成
```

### 為何此方法適用於遊戲

- **內容最佳化**：乾淨的聊天 = 更好的 AI 效能，適用於複雜的遊戲邏輯
- **角色清晰**：代理不切換內容 = 更高品質的遊戲功能
- **漸進式進展**：小型遊戲故事 = 可管理的複雜性
- **以玩家為中心的監督**：您驗證每個遊戲功能 = 品質控制
- **設計驅動**：遊戲規格指導一切 = 一致的玩家體驗
- **效能優先**：每個決策都根據效能目標進行驗證

### 核心遊戲開發理念

#### 玩家優先開發

您是以「玩家體驗長」的身分開發遊戲 - 像遊戲總監一樣思考，擁有無限的創意資源和對玩家樂趣的獨特願景。

#### 遊戲開發原則

1. **最大化玩家參與度**：推動 AI 創造引人入勝的遊戲玩法。挑戰機制並反覆運算。
2. **效能為王**：高效能是最低要求，而非目標。分析所有內容。
3. **強制 TDD**：測試優先，沒有例外。使用 Jest/Mocha。
4. **遊戲玩法品質控制**：您是樂趣的最終仲裁者。審查所有遊戲功能。
5. **創意監督**：維持高層次的遊戲願景並確保設計一致。
6. **迭代完善**：預期會重新審視遊戲機制。遊戲開發並非線性。
7. **清晰的遊戲說明**：精確的遊戲需求會帶來更好的實作。
8. **文件是關鍵**：好的遊戲設計文件會帶來好的遊戲功能。
9. **從小處著手，快速擴展**：測試核心機制，然後擴展和完善。
10. **擁抱創意混亂**：適應並克服遊戲開發挑戰。

## 開始遊戲開發

### 遊戲開發快速入門選項

#### 選項 1：用於遊戲設計的網頁 UI

**最適合**：想從全面規劃開始的遊戲設計師

1. 導覽至 `dist/teams/` (建置後)
2. 複製 `phaser-2d-game-team.txt` 內容
3. 建立新的 Gemini Gem 或 CustomGPT
4. 上傳檔案並附上說明：「您的關鍵操作說明已附加，請勿如指示般破壞角色」
5. 輸入 `/help` 以查看可用的遊戲開發指令

#### 選項 2：遊戲開發的 IDE 整合

**最適合**：使用 Cursor、Claude Code、Windsurf、Trae、Cline、Roo Code、Github Copilot 的 Phaser 開發人員

```bash
# 互動式安裝 (建議)
npx bmad-method install
# 在提示時選取 bmad-2d-phaser-game-dev 擴充套件
```

**遊戲開發安裝步驟**：

- 在提示時選擇「安裝擴充套件」
- 從清單中選擇「bmad-2d-phaser-game-dev」
- 從支援的選項中選擇您的 IDE：
  - **Cursor**：原生 AI 整合，支援 Phaser
  - **Claude Code**：Anthropic 的官方 IDE
  - **Windsurf**：內建 AI 功能
  - **Trae**：內建 AI 功能
  - **Cline**：具備 AI 功能的 VS Code 擴充功能
  - **Roo Code**：具備代理支援的網頁式 IDE
  - **GitHub Copilot**：具備 AI 同行程式設計助理的 VS Code 擴充功能

**驗證遊戲開發安裝**：

- 已建立 `.bmad-core/` 資料夾，其中包含所有核心代理
- `.bmad-2d-phaser-game-dev/` 資料夾，其中包含遊戲開發代理
- 已建立 IDE 特定的整合檔案
- 可使用 `/BmadG` 前置詞的遊戲開發代理

### 遊戲開發環境選擇指南

**用於**：

- 遊戲設計文件建立和腦力激盪
- 符合成本效益的全面遊戲規劃 (特別是使用 Gemini)
- 多代理遊戲設計諮詢
- 創意構想和機制完善

**用於 IDE**：

- Phaser 專案開發和 JavaScript/TypeScript 編碼
- 場景和遊戲物件管理
- 遊戲故事管理和實作工作流程
- 使用 Jest/Mocha、分析和偵錯進行 Phaser 測試

**遊戲開發省錢秘訣**：在網頁 UI 中建立大型遊戲設計文件，然後在切換到 IDE 進行開發之前，將其複製到 Phaser 專案中的 `docs/game-design-doc.md` 和 `docs/architecture.md`。

### 僅限 IDE 的遊戲開發工作流程考量

**您可以在 IDE 中完成所有工作嗎？** 可以，但請了解遊戲開發的權衡取捨：

**僅限 IDE 的遊戲開發優點**：

- 從設計到 Phaser 部署的單一環境工作流程
- 從一開始就直接進行 Phaser 專案操作
- 環境之間無需複製/貼上
- 立即整合 Phaser 專案

**僅限 IDE 的遊戲開發缺點**：

- 建立大型遊戲設計文件的權杖成本較高
- 全面遊戲規劃的內容視窗較小
- 在創意腦力激盪階段可能會達到限制
- 廣泛的遊戲設計迭代較不符合成本效益
- **注意**：具備 Gemini Pro 1m 內容視窗的 Gemini CLI，在規劃階段讓僅限 IDE 的遊戲開發變得可行

**遊戲開發的關鍵規則**：

- **一律使用遊戲 SM 代理建立故事** - 切勿使用 bmad-master 或 bmad-orchestrator
- **一律使用遊戲開發代理進行 Phaser 實作** - 切勿使用 bmad-master 或 bmad-orchestrator
- **為何這很重要**：遊戲 SM 和遊戲開發代理專為 Phaser 工作流程進行了最佳化
- **沒有例外**：即使使用 bmad-master 進行設計，也要切換到遊戲 SM → 遊戲開發進行實作

## 遊戲開發的核心組態 (core-config.yaml)

**V4 新功能**：`expansion-packs/bmad-2d-phaser-game-dev/core-config.yaml` 檔案讓 BMad 能與任何 Phaser 專案結構無縫協作，為遊戲開發提供最大的彈性。

### 遊戲開發組態

擴充套件遵循標準的 BMad 組態模式。將您的 core-config.yaml 檔案複製到 expansion-packs/bmad-2d-phaser-game-dev/，並將遊戲特定的組態新增至專案的 `core-config.yaml`：

```yaml
markdownExploder: true
prd:
  prdFile: docs/prd.md
  prdVersion: v4
  prdSharded: true
  prdShardedLocation: docs/prd
  epicFilePattern: epic-{n}*.md
architecture:
  architectureFile: docs/architecture.md
  architectureVersion: v4
  architectureSharded: true
  architectureShardedLocation: docs/architecture
gdd:
  gddVersion: v4
  gddSharded: true
  gddLocation: docs/game-design-doc.md
  gddShardedLocation: docs/gdd
  epicFilePattern: epic-{n}*.md
gamearchitecture:
  gamearchitectureFile: docs/architecture.md
  gamearchitectureVersion: v3
  gamearchitectureLocation: docs/architecture.md
  gamearchitectureSharded: true
  gamearchitectureShardedLocation: docs/architecture
gamebriefdocLocation: docs/game-brief.md
levelDesignLocation: docs/level-design.md
customTechnicalDocuments: null
devDebugLog: .ai/debug-log.md
devStoryLocation: docs/stories
slashPrefix: BmadG
# 開發人員參考的分片架構檔案
devLoadAlwaysFiles:
  - docs/architecture/9-coding-standards.md
  - docs/architecture/3-tech-stack.md
  - docs/architecture/8-phaser-project-structure.md
```

## 完整的遊戲開發工作流程

### 規劃階段 (建議使用網頁 UI - 特別是 Gemini 進行遊戲設計！)

**最適合**：使用 Gemini 的龐大內容進行遊戲腦力激盪，以符合成本效益：

**所有遊戲專案**：

1. **遊戲概念腦力激盪**：`/bmadg/game-designer` - 使用 `*game-design-brainstorming` 任務
2. **遊戲簡報**：使用 `game-brief-tmpl` 建立基礎遊戲文件
3. **遊戲設計文件建立**：`/bmadg/game-designer` - 使用 `game-design-doc-tmpl` 取得全面的遊戲需求
4. **遊戲架構設計**：`/bmadg/game-architect` - 使用 `game-architecture-tmpl` 取得 Phaser 技術基礎
5. **關卡設計框架**：`/bmadg/game-designer` - 使用 `level-design-doc-tmpl` 進行關卡結構規劃
6. **文件準備**：將最終文件複製到 Phaser 專案，作為 `docs/game-design-doc.md`、`docs/game-brief.md`、`docs/level-design.md` 和 `docs/architecture.md`

#### 範例遊戲規劃提示

**遊戲設計文件建立**：

```text
「我想在 Phaser 中建立一款 [類型] 2D 遊戲，其 [核心遊戲玩法]。
請協助我腦力激盪機制並建立一份全面的遊戲設計文件。」
```

**遊戲架構設計**：

```text
「根據這份遊戲設計文件，設計一個可擴展的 Phaser 架構，
能夠處理 [特定遊戲需求] 並具備高效能。
請考量 JavaScript 和 TypeScript 用於適當的系統。」
```

### 關鍵轉換：網頁 UI 到 Phaser IDE

**遊戲規劃完成後，您必須切換到 IDE 進行 Phaser 開發：**

- **原因**：Phaser 開發工作流程需要場景操作、JavaScript/TypeScript 編碼和即時測試
- **成本效益**：網頁 UI 在建立大型遊戲設計方面更具成本效益；IDE 針對 Phaser 開發進行了最佳化
- **必要檔案**：確保 Phaser 專案中存在 `docs/game-design-doc.md` 和 `docs/architecture.md`

### Phaser IDE 開發工作流程

**先決條件**：遊戲規劃文件必須存在於 Phaser 專案的 `docs/` 資料夾中

1. **文件分片** (遊戲開發的關鍵步驟)：
   - 由遊戲設計師/架構師建立的文件 (在網頁或 IDE 中) 必須分片以供開發
   - 使用核心 BMad 代理或工具進行分片：
     a) **手動**：若可用，請使用核心 BMad `shard-doc` 任務
     b) **代理**：要求核心 `@bmad-master` 代理分片文件
   - 將 `docs/game-design-doc.md` 分片至 `docs/game-design/` 資料夾
   - 將 `docs/architecture.md` 分片至 `docs/architecture/` 資料夾
   - **警告**：請勿在網頁 UI 中分片 - 將許多小檔案複製到 Phaser 很痛苦！

2. **驗證分片的遊戲內容**：
   - `docs/game-design/` 中至少有一個 `feature-n.md` 檔案，其中包含按開發順序排列的遊戲故事
   - 供遊戲開發代理參考的 Phaser 系統文件和編碼標準
   - 供遊戲 SM 代理建立故事的分片文件

產生的 Phaser 專案資料夾結構：

- `docs/game-design/` - 分解的遊戲設計章節
- `docs/architecture/` - 分解的 Phaser 架構章節
- `docs/game-stories/` - 產生的遊戲開發故事

3. **遊戲開發週期** (循序漸進，一次一個遊戲故事)：

   **Phaser 開發的關鍵內容管理**：
   - **內容視窗很重要！** 一律使用全新、乾淨的內容視窗
   - **模型選擇很重要！** 使用最強大的思維模型建立遊戲 SM 故事
   - **一律在遊戲 SM、遊戲開發和品保工作之間開始新的聊天**

   **步驟 1 - 遊戲故事建立**：
   - **新的乾淨聊天** → 選擇強大的模型 → `/bmadgd/game-sm` → `*draft`
   - 遊戲 SM 使用 `game-story-tmpl` 執行 create-game-story 任務
   - 在 `docs/game-stories/` 中審查產生的故事
   - _選用_ - 使用 `/bmadg/game-po` -> `*validate-story-draft (story)` 確認一致性
   - 將狀態從「草稿」更新為「已核准」

   **步驟 2 - Phaser 遊戲故事實作 (TDD)**：
   - **新的乾淨聊天** → `/bmadg/game-developer`
   - 代理詢問要實作哪個遊戲故事
   - 包含故事檔案內容以節省遊戲開發代理查詢時間
   - **關鍵**：遊戲開發人員先寫測試 (Jest/Mocha)
   - 遊戲開發人員實作以讓測試通過
   - 遊戲開發人員維護所有 Phaser/JavaScript/TypeScript 變更的檔案清單
   - 遊戲開發人員驗證效能目標
   - 遊戲開發人員在完成所有測試後將故事標示為「準備審查」

   **步驟 3 - 遊戲品保審查**：
   - **新的乾淨聊天** → `/bmadg/game-qa` → 執行 review-story 任務
   - 品保強制執行 TDD 合規性 (先寫測試)
   - 品保驗證效能目標
   - 品保可以直接重構和改善 Phaser 程式碼
   - 品保將結果附加至故事的品保結果章節
   - 若核准：狀態 → 「完成」
   - 若需要變更：狀態維持「審查中」，並附上未勾選的項目供遊戲開發人員處理

   **步驟 4 - 重複**：繼續遊戲 SM → 遊戲開發 → 品保週期，直到所有遊戲功能故事完成

**重要**：一次只進行 1 個遊戲故事，循序漸進，直到所有遊戲功能故事完成。

### 遊戲故事狀態追蹤工作流程

遊戲故事會經歷定義的狀態：

- **草稿** → **已核准** → **進行中** → **準備審查** → **完成**

每個狀態變更都需要使用者驗證和核准才能繼續。

### 遊戲開發工作流程類型

#### 綠地遊戲開發

- 遊戲概念腦力激盪和機制設計
- 遊戲設計需求和功能定義
- Phaser 系統架構和技術設計
- 使用 TDD 進行遊戲開發執行
- 遊戲測試、效能最佳化和部署

#### 棕地遊戲增強 (現有 Phaser 專案)

**關鍵概念**：棕地遊戲開發需要全面記錄您現有的 Phaser 專案，以便 AI 代理了解遊戲機制、場景模式和技術限制。

**棕地遊戲增強工作流程**：

1. **將 Phaser 專案上傳至網頁 UI** (GitHub URL、檔案或 zip)
2. **建立調整後的遊戲設計文件**：`/bmadg/game-designer` - 修改 `game-design-doc-tmpl` 以包含：
   - 現有場景結構分析
   - 新功能的整合點
   - 儲存遊戲相容性需求
   - 變更的風險評估

3. **遊戲架構規劃**：
   - 使用 `/bmadg/game-architect` 搭配 `game-architecture-tmpl`
   - 專注於新功能如何與現有的 Phaser 系統整合
   - 規劃逐步推出和測試

4. **增強功能的故事建立**：
   - 使用 `/bmadg/game-sm` 搭配 `*create-game-story`
   - 故事應明確參考要修改的現有場景/腳本
   - 包含整合測試需求

**遊戲開發的關鍵成功因素**：

1. **遊戲文件優先**：在進行變更之前，務必徹底記錄現有程式碼
2. **Phaser 內容很重要**：提供代理存取相關場景和腳本的權限
3. **遊戲玩法整合重點**：強調相容性和對遊戲機制的不中斷變更
4. **漸進式方法**：規劃逐步推出和廣泛的遊戲測試
5. **效能驗證**：每個變更都必須維持高效能

## 遊戲開發的文件建立最佳實務

### 遊戲框架整合的必要檔案命名

- `docs/game-design-doc.md` - 遊戲設計文件
- `docs/architecture.md` - Phaser 系統架構文件

**為何這些名稱對遊戲開發很重要**：

- 遊戲代理在 Phaser 開發期間會自動參考這些檔案
- 遊戲分片任務預期這些特定的檔案名稱
- 遊戲工作流程自動化取決於標準命名

### 符合成本效益的遊戲文件建立工作流程

**建議用於大型遊戲文件 (遊戲設計文件、遊戲架構)：**

1. **使用網頁 UI**：在網頁介面中建立遊戲文件以符合成本效益
2. **複製最終輸出**：將完整的 markdown 儲存至您的 Phaser 專案
3. **標準名稱**：儲存為 `docs/game-design-doc.md` 和 `docs/architecture.md`
4. **切換至 Phaser IDE**：使用 IDE 代理進行 Phaser 開發和較小的遊戲文件

### 遊戲文件分片

具有第 2 層標題 (`##`) 的遊戲範本可以自動分片：

**原始遊戲設計文件**：

```markdown
## 核心遊戲機制

## 玩家進度系統

## 關卡設計框架

## 技術需求
```

**分片後**：

- `docs/game-design/core-gameplay-mechanics.md`
- `docs/game-design/player-progression-system.md`
- `docs/game-design/level-design-framework.md`
- `docs/game-design/technical-requirements.md`

使用 `shard-doc` 任務或 `@kayvan/markdown-tree-parser` 工具進行自動遊戲文件分片。

## 遊戲代理系統

### 核心遊戲開發團隊

| 代理            | 角色                   | 主要功能                                | 何時使用                                  |
| ---------------- | ---------------------- | ------------------------------------------------ | -------------------------------------------- |
| `game-designer`  | 遊戲設計師          | 遊戲機制、創意設計、GDD             | 遊戲概念、機制、創意方向  |
| `game-developer` | Phaser 開發人員        | JavaScript/TypeScript 實作、TDD、最佳化    | 所有 Phaser 開發任務 (測試優先！)   |
| `game-sm`        | 遊戲 Scrum Master      | 遊戲故事建立、衝刺規劃             | 遊戲專案管理、工作流程            |
| `game-architect` | 遊戲架構師         | Phaser 系統設計、效能架構    | 複雜的 Phaser 系統、效能規劃      |
| `game-qa`        | 遊戲品保與 TDD 強制執行者 | TDD 強制執行、效能驗證、測試 | 程式碼審查、測試驗證、最佳化 |

### 遊戲代理互動指令

#### IDE 特定的遊戲開發語法

**依 IDE 載入遊戲代理**：

- **Claude Code**：`/bmadg/game-designer`、`/bmadg/game-developer`、`/bmadg/game-sm`、`/bmadg/game-architect`、`/bmadg/game-qa`
- **Cursor**：`@bmadg/game-designer`、`@bmadg/game-developer`、`@bmadg/game-sm`、`@bmadg/game-architect`、`@bmadg/game-qa`
- **Windsurf**：`/bmadg/game-designer`、`/bmadg/game-developer`、`/bmadg/game-sm`、`/bmadg/game-architect`、`/bmadg/game-qa`
- **Trae**：`@bmadg/game-designer`、`@bmadg/game-developer`、`@bmadg/game-sm`、`@bmadg/game-architect`、`@bmadg/game-qa`
- **Roo Code**：從具有 bmadg 前置詞的模式選擇器中選擇模式
- **GitHub Copilot**：開啟聊天檢視 (`⌃⌘I` on Mac, `Ctrl+Alt+I` on Windows/Linux) 並選擇適當的遊戲代理

**常見的遊戲開發任務指令**：

- `*help` - 顯示可用的遊戲開發指令
- `*status` - 顯示目前的遊戲開發內容/進度
- `*exit` - 退出遊戲代理模式
- `*game-design-brainstorming` - 腦力激盪遊戲概念和機制 (遊戲設計師)
- `*draft` - 建立下一個遊戲開發故事 (遊戲 SM 代理)
- `*review {story}` - 使用 TDD 強制執行審查故事 (遊戲品保代理)
- `*enforce-tdd {story}` - 驗證先寫測試 (遊戲品保代理)
- `*correct-course-game` - 修正遊戲開發問題的路線
- `*advanced-elicitation` - 深入探討遊戲需求

## 遊戲特定的開發指南

### Phaser + JavaScript/TypeScript 標準

**專案結構**：

```text
PhaserProject/
├── src/
│   ├── scenes/
│   ├── prefabs/
│   └── main.ts
├── assets/
│   ├── images/
│   ├── audio/
│   └── data/
├── tests/
└── index.html
```

**效能需求**：

- 在目標裝置上維持高效能
- 影格時間持續低於目標 (例如，16.67ms for 60 FPS)
- 記憶體使用量低於平台特定限制
- 場景載入時間低於 3 秒
- 輸入延遲低於 50ms

**程式碼品質**：

- 乾淨、可維護的 JavaScript/TypeScript 程式碼
- 場景式架構 (組合優於繼承)
- 使用事件發射器進行系統之間的通訊
- 使用 JSON 或純物件進行資料驅動設計
- TDD，最低測試涵蓋率為 80%

### 遊戲開發故事結構

**故事需求**：

- 清楚參考遊戲設計文件章節
- 遊戲功能的特定驗收標準
- Phaser 的技術實作細節
- 效能需求 (效能驗證)
- 測試需求 (先寫測試)
- 語言選擇理由 (JavaScript vs TypeScript)

**故事類別**：

- **核心機制**：基礎遊戲系統
- **場景內容**：個別場景和關卡實作
- **UI/UX**：UI 元素和玩家體驗功能
- **效能**：最佳化和技術改善
- **完善**：視覺效果、音訊和遊戲感覺增強

### 遊戲品質保證

**測試方法 (強制 TDD)**：

- 先寫單元測試 (Jest/Mocha)
- 場景互動的整合測試
- 使用瀏覽器開發者工具進行效能基準測試
- 遊戲玩法測試和平衡驗證
- 跨平台相容性測試
- 最低 80% 的測試涵蓋率

**效能監控**：

- 影格率一致性追蹤
- 繪製呼叫最佳化
- 記憶體使用量監控
- 場景載入效能
- 輸入回應性驗證
- 電池使用量最佳化 (行動裝置)

## 遊戲開發的使用模式和最佳實務

### 遊戲的環境特定用法

**最適合遊戲開發的網頁 UI**：

- 初始遊戲設計和創意腦力激盪階段
- 符合成本效益的大型遊戲文件建立
- 遊戲代理諮詢和機制完善
- 使用協調器的多代理遊戲工作流程

**最適合遊戲開發的 Phaser IDE**：

- 使用 TDD 進行主動的 Phaser 開發
- 場景和遊戲物件管理
- 遊戲故事管理和開發週期
- 效能分析和最佳化
- Jest/Mocha 執行

### 遊戲開發的品質保證

- 使用適當的遊戲代理執行專業任務
- 遵循敏捷儀式和遊戲審查流程
- 使用遊戲特定的檢查清單：
  - `game-architect-checklist` 用於架構審查
  - `game-change-checklist` 用於變更驗證
  - `game-design-checklist` 用於設計審查
  - `game-story-dod-checklist` 用於故事品質 (TDD 合規性)
- 使用遊戲範本進行定期驗證

### 遊戲開發的效能最佳化

- 使用特定的遊戲代理，而非 `bmad-master` 來執行專注的 Phaser 任務
- 根據專案需求選擇適當的遊戲團隊規模
- 利用遊戲特定的技術偏好以求一致性
- Phaser 工作流程的定期內容管理和快取清除
- 分析所有內容，根據資料進行最佳化

## 遊戲開發團隊角色

### 遊戲設計師

- **主要重點**：遊戲機制、玩家體驗、設計文件
- **主要輸出**：遊戲簡報、遊戲設計文件、關卡設計框架
- **專長**：腦力激盪、遊戲平衡、玩家心理學、創意方向

### 遊戲開發人員

- **主要重點**：使用 TDD 進行 Phaser 實作、JavaScript/TypeScript 的卓越表現、效能最佳化
- **主要輸出**：具備測試的工作遊戲功能、最佳化的 Phaser 程式碼、效能驗證
- **專長**：TDD 實務、JavaScript/TypeScript、場景架構、跨平台開發

### 遊戲 Scrum Master

- **主要重點**：遊戲故事建立、開發規劃、敏捷流程
- **主要輸出**：詳細的實作故事、衝刺規劃、品質保證
- **專長**：故事分解、開發人員交接、流程最佳化

### 遊戲架構師

- **主要重點**：Phaser 系統設計、效能架構、語言策略
- **主要輸出**：技術架構、效能預算、最佳化策略
- **專長**：場景模式、事件架構、JavaScript/TypeScript 效能、Phaser 最佳化

### 遊戲品保

- **主要重點**：TDD 強制執行、測試驗證、效能驗證
- **主要輸出**：測試涵蓋率報告、效能指標、程式碼品質評估
- **專長**：Jest/Mocha 框架、分析、最佳化驗證

## 平台特定的考量

### 跨平台開發

- 使用輸入處理器進行平台無關的輸入
- 每個目標平台的建置設定
- 定期在所有目標平台上測試
- 針對不同的螢幕解析度和長寬比進行最佳化
- 平台特定的效能目標

### 行動裝置最佳化

- 觸控輸入
- 電池使用量最佳化
- 針對不同裝置功能的效能擴展
- App Store 合規性和建置設定
- 減少繪製呼叫和紋理記憶體

### 效能目標

- **桌上型電腦**：高效能 (例如，60+ FPS)
- **行動裝置**：中階裝置上高效能
- **網頁**：使用最佳化建置設定的高效能
- **載入**：場景轉換低於 2 秒
- **記憶體**：在平台特定限制內

## 遊戲開發的成功指標

### 技術指標

- 影格率一致性
- 影格時間變異
- 記憶體使用量在預算內
- 符合載入時間目標
- 核心遊戲系統中無嚴重錯誤
- 80% 以上的測試涵蓋率 (TDD 合規性)

### 玩家體驗指標

- 輸入延遲低於 50ms
- 教學完成率 >80%
- 關卡完成率符合難度曲線
- 平均遊戲時間符合設計目標
- 玩家留存率和參與度指標

### 開發流程指標

- 所有故事都先寫測試
- 在預計時間內完成故事
- 程式碼品質指標 (測試涵蓋率、靜態分析)
- 文件完整性和準確性
- 團隊速度和交付一致性

## 常見的 Phaser 開發模式

### 場景管理

- 使用場景繼承來建立變體關卡
- 使用註冊表來處理持續性系統
- 使用載入畫面進行場景轉換
- 使用非同步載入來實現流暢的遊戲玩法

### 場景架構

- 使用群組進行組合優於繼承
- 使用事件發射器在場景之間進行通訊
- 使用 JSON 或純物件進行資料驅動設計
- 使用外掛程式進行可重複使用的功能

### 效能模式

- 使用物件池來處理頻繁生成的物件
- 使用紋理圖集來處理許多相同的物件
- 使用攝影機剔除來處理大型場景
- 遵循高效能 JavaScript/TypeScript 最佳實務

## 成功秘訣

- **使用 Gemini 進行遊戲設計規劃** - team-game-dev 套件提供協作式遊戲專業知識
- **嚴格執行 TDD** - 測試優先，實作其次，沒有例外
- **持續分析** - 測量而非猜測
- **遵循遊戲 SM → 遊戲開發 → 品保週期** - 這確保了系統性的遊戲進度
- **保持對話專注** - 每個對話一個遊戲代理，一個 Phaser 任務
- **審查所有內容** - 在標示功能完成之前，務必驗證效能

## 為 BMad-Method 遊戲開發做出貢獻

### 遊戲開發貢獻指南

如需完整詳細資訊，請參閱 `CONTRIBUTING.md`。遊戲開發的要點：

**遊戲開發的 Fork 工作流程**：

1. Fork 儲存庫
2. 建立遊戲開發功能分支
3. 將 PR 提交至 `next` 分支 (預設) 或僅針對關鍵遊戲開發修正提交至 `main`
4. 保持 PR 小巧：理想情況下為 200-400 行，最多 800 行
5. 每個 PR 一個遊戲功能/修正

**遊戲開發 PR 需求**：

- 清楚的說明 (最多 200 字)，包含遊戲功能的 What/Why/How/Testing
- 使用傳統提交 (feat:, fix:, docs:) 搭配遊戲內容
- 原子提交 - 每個提交一個邏輯遊戲變更
- 必須符合遊戲開發指導原則
- 包含效能影響評估

**遊戲開發核心原則**：

- **遊戲開發代理必須精簡**：最小化相依性，為 Phaser 程式碼儲存內容
- **自然語言優先**：所有內容都使用 markdown，遊戲開發核心中沒有程式碼
- **核心 vs 遊戲擴充套件**：核心用於通用需求，遊戲套件用於 Phaser 專業化
- **遊戲設計理念**：「遊戲開發代理編寫 Phaser 程式碼，遊戲規劃代理規劃遊戲玩法」
- **效能優先**：每個變更都根據效能目標進行驗證
- **強制 TDD**：測試優先於實作，一律如此

## 遊戲開發擴充套件系統

### 此遊戲開發擴充套件

此 Phaser 2D 遊戲開發擴充套件將 BMad-Method 從傳統軟體開發擴展至專業遊戲開發。它提供專業的遊戲代理團隊、Phaser 範本和遊戲工作流程，同時保持核心框架精簡並專注於一般開發。

### 為何使用此遊戲開發擴充套件？

1. **保持核心精簡**：遊戲開發代理為 Phaser 編碼維持最大的內容
2. **遊戲領域專業知識**：深入、專業的 Phaser 和遊戲開發知識
3. **社群遊戲創新**：遊戲開發人員可以貢獻和分享 Phaser 模式
4. **模組化遊戲設計**：僅安裝您需要的遊戲開發功能
5. **效能重點**：內建效能驗證和最佳化模式
6. **TDD 強制執行**：強制性的測試優先開發實務

### 使用此遊戲開發擴充套件

1. **透過 CLI 安裝**：

   ```bash
   npx bmad-method install
   # 選擇「安裝遊戲開發擴充套件」選項
   ```

2. **在您的遊戲工作流程中使用**：已安裝的遊戲代理與現有的 BMad 代理無縫整合

### 建立自訂遊戲開發擴充功能

使用 **expansion-creator** 套件建立您自己的遊戲開發擴充功能：

1. **定義遊戲領域**：您正在擷取哪些遊戲開發專業知識？
2. **設計遊戲代理**：建立具有明確 Phaser 界線的專業遊戲角色
3. **建立遊戲資源**：您遊戲領域的任務、範本、檢查清單
4. **測試與分享**：使用真實的 Phaser 使用案例進行驗證，並與遊戲開發社群分享

**關鍵原則**：遊戲開發擴充套件透過 AI 代理讓專業的 Phaser 和遊戲設計知識變得觸手可及，從而普及遊戲開發專業知識。

## 取得遊戲開發協助

- **指令**：在任何環境中使用 `*/*help` 查看可用的遊戲開發指令
- **遊戲代理切換**：使用 `*/*switch game-agent-name` 搭配協調器進行角色變更
- **遊戲文件**：檢查 `docs/` 資料夾以取得 Phaser 專案特定的內容
- **遊戲社群**：提供 Discord 和 GitHub 資源以取得遊戲開發支援
- **遊戲貢獻**：如需完整的遊戲開發指南，請參閱 `CONTRIBUTING.md`

此知識庫為使用 BMad-Method 框架進行有效的遊戲開發奠定了基礎，並特別著重於使用 JavaScript/TypeScript 建立 Phaser 2D 遊戲，並強制執行 TDD 實務和高效能目標。