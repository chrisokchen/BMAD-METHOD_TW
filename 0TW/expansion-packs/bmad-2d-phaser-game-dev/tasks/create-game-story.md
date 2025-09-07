# 建立遊戲故事任務

## 目的

根據專案進度和史詩定義，識別下一個合乎邏輯的遊戲故事，然後使用 `遊戲故事範本` 準備一份全面、獨立且可執行的故事檔案。此任務可確保故事充實所有必要的技術背景、Phaser 特定需求 (場景架構、JavaScript/TypeScript 語言選擇、效能目標)、TDD 測試需求和驗收標準，使其準備好由遊戲開發者代理程式高效實作，而無需額外研究或尋找自身背景。

## 循序任務執行 (在目前任務完成前請勿繼續)

### 0. 載入核心組態並檢查工作流程

- 從專案根目錄載入 `{root}/core-config.yaml`
- 如果檔案不存在，請停止並通知使用者：「找不到 core-config.yaml。此檔案為故事建立所需。您可以：1) 從 GITHUB bmad-core/ 複製 core-config.yaml 並為您的遊戲專案進行設定，或 2) 對您的專案執行 BMad 安裝程式以自動升級並新增檔案。請在繼續之前新增並設定。」
- 擷取主要組態：`devStoryLocation`、`prd.*`、`architecture.*`、`workflow.*`

### 1. 識別下一個要準備的故事

#### 1.1 定位史詩檔案並檢閱現有故事

- 根據組態中的 `prdSharded`，定位史詩檔案 (分片位置/模式或單體 PRD 區段)
- 如果 `devStoryLocation` 有故事檔案，請載入最高的 `{epicNum}.{storyNum}.story.md` 檔案
- **如果最高的 story 存在：**
  - 驗證狀態是否為「完成」。如果不是，請提醒使用者：「警示：發現未完成的故事！檔案：{lastEpicNum}.{lastStoryNum}.story.md 狀態：[目前狀態] 檢查 TDD 測試是否通過 (Jest/Mocha)。您應該先修正此故事，但您是否願意承擔風險並覆寫以草稿形式建立下一個故事？」
  - 如果繼續，請在目前的史詩中選取下一個循序故事
  - 如果史詩已完成，請提示使用者：「史詩 {epicNum} 已完成：史詩 {epicNum} 中的所有故事皆已完成。您要：1) 以故事 1 開始史詩 {epicNum + 1} 2) 選取要處理的特定故事 3) 取消故事建立」
  - **關鍵**：切勿自動跳至另一個史詩。使用者必須明確指示要建立哪個故事。
- **如果沒有故事檔案存在：** 下一個故事一律為 1.1 (第一個史詩的第一個故事)
- 向使用者宣布已識別的故事：「已識別下一個要準備的故事：{epicNum}.{storyNum} - {Story Title}」

### 2. 收集故事需求和先前故事背景

- 從已識別的史詩檔案或 PRD 區段擷取故事需求
- 如果存在先前故事，請檢閱開發代理程式記錄區段以取得：
  - 完成說明和偵錯記錄參考
  - 實作偏差和技術決策
  - Phaser 特定挑戰 (場景結構、事件處理、效能違規)
  - 語言決策 (JavaScript vs TypeScript 選擇和理由)
  - 資產載入和物件池實作
  - TDD 測試涵蓋範圍和任何失敗的測試
- 擷取為目前故事準備提供資訊的相關見解

### 3. 收集架構背景

#### 3.1 決定架構讀取策略

- **如果 `architectureVersion: >= v3` 且 `architectureSharded: true`**：讀取 `{architectureShardedLocation}/index.md`，然後遵循下方的結構化讀取順序
- **否則**：使用單體 `architectureFile` 以取得類似區段

#### 3.2 根據故事類型讀取架構文件

**所有遊戲故事：** tech-stack.md、phaser-project-structure.md、coding-standards.md、test-strategy-and-standards.md、language-strategy.md

**遊戲玩法/機制故事，另外：** gameplay-systems-architecture.md、scene-architecture-details.md、physics-configuration.md、input-system-architecture.md、state-machine-architecture.md、asset-management-architecture.md

**UI/UX 故事，另外：** scene-architecture-details.md、ui-architecture.md、ui-component-system.md、ui-state-management.md、scene-management-architecture.md

**後端/服務故事，另外：** asset-management-architecture.md、data-persistence-architecture.md、save-system-implementation.md、analytics-integration.md、multiplayer-architecture.md

**圖形/渲染故事，另外：** rendering-pipeline-settings.md、shader-guidelines.md、sprite-management.md、particle-systems.md

**音訊故事，另外：** audio-architecture.md、audio-mixing-configuration.md、sound-bank-management.md

#### 3.3 擷取故事特定技術細節

僅擷取與實作目前故事直接相關的資訊。請勿發明來源文件中沒有的新模式、系統或標準。

擷取：

- 特定的 Phaser 場景和遊戲物件
- 語言選擇理由 (JavaScript vs TypeScript)
- 場景組合模式和事件處理
- 資產組織需求
- 輸入處理組態
- 2D 物理設定和碰撞層
- UI 元素和場景圖
- 資產命名慣例和資料夾結構
- 效能預算 (目標影格率、影格時間、繪製呼叫)
- 平台建置設定 (桌上型電腦、行動裝置、網頁)
- 使用 Jest/Mocha 的 TDD 需求

一律引用來源文件：`[來源：architecture/{filename}.md#{section}]`

### 4. Phaser 特定技術分析

#### 4.1 語言策略分析

- 根據下列項目決定每個系統的 JavaScript vs TypeScript 選擇：
  - 專案複雜性 (TypeScript 用於大型專案)
  - 團隊熟悉度
  - 現有程式碼庫模式
- 記錄 TypeScript 的使用以提升可維護性
- 注意任何必要的 Phaser 外掛程式或函式庫
- 指定生成實體的物件池需求

#### 4.2 場景和遊戲物件規劃

- 識別將修改或建立哪些 Phaser 場景
- 列出場景繼承和組合模式
- 記錄遊戲物件階層結構與父子關係
- 指定場景實例化和池化需求
- 規劃場景之間的事件通訊
- 定義全域狀態管理需求

#### 4.3 場景架構

- 定義所需的自訂場景類別 (擴充 Phaser.Scene)
- 指定用於資料管理的自訂類別
- 記錄事件發射和監聽模式
- 識別 preload vs create vs update 用法
- 注意 UI 元素和場景圖需求
- 規劃用於場景組態的資料傳遞

#### 4.4 資產需求

- 列出具有載入設定的紋理需求
- 定義動畫和影格需求
- 指定音訊資源和標記
- 記錄著色器和材質需求
- 注意字型資源和樣式
- 規劃資產預載 vs 延遲載入策略

### 5. 以完整背景填入故事範本

- 使用遊戲故事範本建立新的故事檔案：`{devStoryLocation}/{epicNum}.{storyNum}.story.md`
- 填寫基本故事資訊：標題、狀態 (草稿)、故事陳述、來自史詩/PRD 的驗收標準
- **`開發人員筆記` 區段 (關鍵)：**
  - 關鍵：此區段必須僅包含從架構文件和 PRD 擷取的資訊。切勿發明或假設技術細節。
  - 包含步驟 2-4 中的所有相關技術細節，按類別組織：
    - **先前故事見解**：先前故事實作的主要學習
    - **語言策略**：JavaScript vs TypeScript 決策 [附來源參考]
    - **場景架構**：特定場景、繼承、事件模式 [附來源參考]
    - **場景規格**：場景修改、遊戲物件階層、實例化 [附來源參考]
    - **輸入組態**：輸入處理、裝置處理 [附來源參考]
    - **UI 實作**：UI 元素、場景圖、樣式 [附來源參考]
    - **資產管線**：資產需求、載入設定、池化策略
    - **效能目標**：影格率需求、影格時間預算、分析器指標
    - **平台考量**：建置設定差異、平台特定程式碼
    - **TDD 需求**：Jest/Mocha 測試、測試優先開發
  - 每個技術細節都必須包含其來源參考：`[Source: architecture/{filename}.md#{section}]`
  - 如果在架構文件中找不到某個類別的資訊，請明確說明：「在架構文件中找不到特定指引」
- **`任務/子任務` 區段：**
  - 僅根據下列項目產生詳細的循序技術任務清單：史詩/PRD 需求、故事 AC、已檢閱的架構資訊
  - 包含 Phaser 特定任務：
    - 先寫失敗的測試 (TDD 紅色階段)
    - 場景設定和遊戲物件階層建立
    - 使用適當的 preload/create/update 方法實作場景
    - 事件連線和處理
    - 輸入處理整合
    - 2D 物理組態
    - 具有回應式設計的 UI
    - 效能分析 (維持目標影格率)
    - 讓測試通過 (TDD 綠色階段)
    - 在保持測試綠色的情況下重構 (TDD 重構階段)
  - 每個任務都必須參考相關的架構文件
  - 包含 Jest/Mocha 測試作為明確的子任務
  - 在適用時將任務連結至 AC (例如，`任務 1 (AC: 1, 3)`)
- 新增關於在步驟 4 中發現的 Phaser 專案結構一致性或差異的說明

### 6. 故事草稿完成與檢閱

- 檢閱所有區段的完整性和準確性
- 驗證技術細節是否包含所有來源參考
- 確保 Phaser 特定需求是全面的：
  - 所有場景和遊戲物件皆已記錄
  - 語言策略 (JavaScript/TypeScript) 已合理化
  - 事件通訊清楚
  - 資產需求已指定
  - 效能目標已定義
  - TDD 測試需求明確
- 將狀態更新為「草稿」並儲存故事檔案
- 執行 `.bmad-2d-phaser-game-dev/tasks/execute-checklist` `.bmad-2d-phaser-game-dev/checklists/game-story-dod-checklist`
- 向使用者提供摘要，包括：
  - 建立的故事：`{devStoryLocation}/{epicNum}.{storyNum}.story.md`
  - 狀態：草稿
  - 語言策略決策 (JavaScript vs TypeScript)
  - 包含的主要 Phaser 場景和系統
  - 需要的場景/遊戲物件修改
  - 已識別的資產需求
  - 已規劃的 TDD 測試涵蓋範圍
  - 效能影響評估 (是否維持目標影格率？)
  - PRD 和架構之間注意到的任何偏差或衝突
  - 檢查清單結果
  - 後續步驟：對於複雜的 Phaser 功能，建議使用者檢閱故事草稿並選擇性地在瀏覽器中測試關鍵假設

### 7. Phaser 特定驗證

在最終確定之前，確保：

- [ ] 已定義語言策略 (JavaScript vs TypeScript)
- [ ] 已指定 TDD 方法 (先寫哪些測試)
- [ ] 所有場景繼承和組合模式皆已記錄
- [ ] 事件通訊和流程已對應
- [ ] 已定義場景實例化和池化策略
- [ ] 已設定輸入處理
- [ ] UI 遵循 Phaser 場景圖最佳實務
- [ ] 已識別效能分析點 (目標影格率驗證)
- [ ] 資產載入設定已記錄
- [ ] 平台建置設定已注意
- [ ] 已為生成實體實作物件池

此任務可確保遊戲開發故事可立即執行，並能有效率地以 AI 驅動開發 Phaser 遊戲功能，並強制執行 TDD 實務和效能目標。