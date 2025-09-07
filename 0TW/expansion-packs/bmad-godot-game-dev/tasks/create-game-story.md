# 建立遊戲故事任務

## 目的

根據專案進度和史詩定義，識別下一個合乎邏輯的遊戲故事，然後使用 `遊戲故事範本` 準備一份全面、獨立且可執行的故事檔案。此任務可確保故事充實所有必要的技術背景、Godot 特定需求 (節點架構、GDScript/C# 語言選擇、60+ FPS 效能目標)、TDD 測試需求和驗收標準，使其準備好由遊戲開發者代理程式高效實作，而無需額外研究或尋找自身背景。

## 循序任務執行 (在目前任務完成前請勿繼續)

### 0. 載入核心組態並檢查工作流程

- 從專案根目錄載入 `.bmad-godot-game-dev/config.yaml`
- 如果檔案不存在，請停止並通知使用者：「找不到 core-config.yaml。此檔案為故事建立所需。您可以：1) 從 GITHUB bmad-core/ 複製 core-config.yaml 並為您的遊戲專案進行設定，或 2) 對您的專案執行 BMad 安裝程式以自動升級並新增檔案。請在繼續之前新增並設定。」
- 擷取主要組態：`devStoryLocation`、`prd.*`、`architecture.*`、`workflow.*`

### 1. 識別下一個要準備的故事

#### 1.1 定位史詩檔案並檢閱現有故事

- 根據組態中的 `prdSharded`，定位史詩檔案 (分片位置/模式或單體 PRD 區段)
- 如果 `devStoryLocation` 有故事檔案，請載入最高的 `{epicNum}.{storyNum}.story.md` 檔案
- **如果最高的 story 存在：**
  - 驗證狀態是否為「完成」。如果不是，請提醒使用者：「警示：發現未完成的故事！檔案：{lastEpicNum}.{lastStoryNum}.story.md 狀態：[目前狀態] 檢查 TDD 測試是否通過 (GUT/GoDotTest)。您應該先修正此故事，但您是否願意承擔風險並覆寫以草稿形式建立下一個故事？」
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
  - Godot 特定挑戰 (節點結構、訊號連線、60+ FPS 違規)
  - 語言決策 (GDScript vs C# 選擇和理由)
  - 資源載入和物件池實作
  - TDD 測試涵蓋範圍和任何失敗的測試
- 擷取為目前故事準備提供資訊的相關見解

### 3. 收集架構背景

#### 3.1 決定架構讀取策略

- **如果 `architectureVersion: >= v3` 且 `architectureSharded: true`**：讀取 `{architectureShardedLocation}/index.md`，然後遵循下方的結構化讀取順序
- **否則**：使用單體 `architectureFile` 以取得類似區段

#### 3.2 根據故事類型讀取架構文件

**所有遊戲故事：** tech-stack.md、godot-project-structure.md、coding-standards.md、test-strategy and standards.md、language-strategy.md

**遊戲玩法/機制故事，另外：** gameplay-systems-architecture.md、node-architecture-details.md、physics-configuration.md、input-system-architecture.md、state-machine-architecture.md、resource-architecture.md

**UI/UX 故事，另外：** node-architecture-details.md、ui-architecture.md、ui-component-system.md、ui-state-management.md、scene-management-architecture.md

**後端/服務故事，另外：** resource-architecture.md、data-persistence-architecture.md、save-system-implementation.md、analytics-integration.md、multiplayer-architecture.md

**圖形/渲染故事，另外：** rendering-settings.md、shader-guidelines.md、sprite-management.md、particle-systems.md

**音訊故事，另外：** audio-architecture.md、audio-mixing-configuration.md、sound-bank-management.md

#### 3.3 擷取故事特定技術細節

僅擷取與實作目前故事直接相關的資訊。請勿發明來源文件中沒有的新模式、系統或標準。

擷取：

- 特定的 Godot 節點及其繼承階層
- 語言選擇理由 (每個元件的 GDScript vs C#)
- 節點組成模式和訊號連線
- 場景 (.tscn) 和資源 (.tres) 組織需求
- InputMap 動作和裝置處理組態
- Physics2D/3D 設定和碰撞層
- 控制節點錨定和主題規格
- 資源命名慣例和資料夾結構
- 效能預算 (最低 60+ FPS、影格時間 <16.67ms、繪製呼叫)
- 平台匯出設定 (桌上型電腦、行動裝置、網頁)
- 使用 GUT (GDScript) 和 GoDotTest (C#) 的 TDD 需求

一律引用來源文件：`[來源：architecture/{filename}.md#{section}]`

### 4. Godot 特定技術分析

#### 4.1 語言策略分析

- 根據下列項目決定每個系統的 GDScript vs C# 選擇：
  - 效能需求 (C# 用於計算密集型操作)
  - 迭代速度需求 (GDScript 用於快速原型製作)
  - 現有程式碼庫模式
- 在 GDScript 中記錄靜態型別強制執行 (提升 10-20% 效能)
- 識別 GDScript 和 C# 之間的互通性邊界
- 注意任何 GDExtension 或外掛程式需求
- 指定生成實體的物件池需求

#### 4.2 場景和節點規劃

- 識別將修改或建立哪些場景 (.tscn)
- 列出場景繼承和組成模式
- 記錄具有父子關係的節點樹結構
- 指定場景實例化和池化需求
- 規劃節點之間的訊號連線
- 定義 Autoload/單例需求

#### 4.3 節點架構

- 定義所需的自訂節點類別 (擴充 Node2D、Control 等)
- 指定用於資料管理的資源類別
- 記錄訊號發射和連線模式
- 識別 process vs physics_process 用法
- 注意控制節點 UI 元件和主題需求
- 規劃用於偵測器組態的匯出變數

#### 4.4 資源需求

- 列出具有匯入設定的紋理需求
- 定義 AnimationPlayer 和 AnimationTree 需求
- 指定 AudioStream 資源和匯流排路由
- 記錄著色器和材質需求
- 注意字型資源和主題變化
- 規劃資源預載 vs 延遲載入策略

### 5. 以完整背景填入故事範本

- 使用遊戲故事範本建立新的故事檔案：`{devStoryLocation}/{epicNum}.{storyNum}.story.md`
- 填寫基本故事資訊：標題、狀態 (草稿)、故事陳述、來自史詩/PRD 的驗收標準
- **`開發人員筆記` 區段 (關鍵)：**
  - 關鍵：此區段必須僅包含從架構文件和 PRD 擷取的資訊。切勿發明或假設技術細節。
  - 包含步驟 2-4 中的所有相關技術細節，按類別組織：
    - **先前故事見解**：先前故事實作的主要學習
    - **語言策略**：每個元件的 GDScript vs C# 決策 [附來源參考]
    - **節點架構**：特定節點、繼承、訊號模式 [附來源參考]
    - **場景規格**：場景修改、節點樹、實例化 [附來源參考]
    - **輸入組態**：InputMap 動作、裝置處理 [附來源參考]
    - **UI 實作**：控制節點、錨定、主題 [附來源參考]
    - **資源管線**：資源需求、匯入設定、池化策略
    - **效能目標**：60+ FPS 需求、影格時間預算、分析器指標
    - **平台考量**：匯出範本差異、平台特定程式碼
    - **TDD 需求**：GUT 測試 (GDScript)、GoDotTest (C#)、測試優先開發
  - 每個技術細節都必須包含其來源參考：`[來源：architecture/{filename}.md#{section}]`
  - 如果在架構文件中找不到某個類別的資訊，請明確說明：「在架構文件中找不到特定指引」
- **`任務/子任務` 區段：**
  - 僅根據下列項目產生詳細的循序技術任務清單：史詩/PRD 需求、故事 AC、已檢閱的架構資訊
  - 包含 Godot 特定任務：
    - 先寫失敗的測試 (TDD 紅色階段)
    - 場景設定和節點階層建立
    - 使用適當的 \_ready/\_process 方法實作節點
    - 訊號連線和事件處理
    - InputMap 整合
    - Physics2D/3D 組態
    - 具有回應式錨定的控制節點 UI
    - 效能分析 (維持 60+ FPS)
    - 讓測試通過 (TDD 綠色階段)
    - 在保持測試綠色的情況下重構 (TDD 重構階段)
  - 每個任務都必須參考相關的架構文件
  - 包含 GUT/GoDotTest 測試作為明確的子任務
  - 在適用時將任務連結至 AC (例如，`任務 1 (AC: 1, 3)`)
- 新增關於在步驟 4 中發現的 Godot 專案結構一致性或差異的說明

### 6. 故事草稿完成與檢閱

- 檢閱所有區段的完整性和準確性
- 驗證技術細節是否包含所有來源參考
- 確保 Godot 特定需求是全面的：
  - 所有場景和節點樹皆已記錄
  - 語言策略 (GDScript/C#) 已合理化
  - 訊號連線清楚
  - 資源需求已指定
  - 60+ FPS 效能目標已定義
  - TDD 測試需求明確
- 將狀態更新為「草稿」並儲存故事檔案
- 執行 `.bmad-godot-game-dev/tasks/execute-checklist` `.bmad-godot-game-dev/checklists/game-story-dod-checklist`
- 向使用者提供摘要，包括：
  - 建立的故事：`{devStoryLocation}/{epicNum}.{storyNum}.story.md`
  - 狀態：草稿
  - 語言策略決策 (GDScript vs C# 元件)
  - 包含的主要 Godot 節點和系統
  - 需要的場景/節點修改
  - 已識別的資源需求
  - 已規劃的 TDD 測試涵蓋範圍
  - 效能影響評估 (是否維持 60+ FPS？)
  - PRD 和架構之間注意到的任何偏差或衝突
  - 檢查清單結果
  - 後續步驟：對於複雜的 Godot 功能，建議使用者檢閱故事草稿並選擇性地在 Godot 編輯器中測試關鍵假設

### 7. Godot 特定驗證

在最終確定之前，確保：

- [ ] 已定義語言策略 (每個元件的 GDScript vs C#)
- [ ] 已指定 TDD 方法 (先寫哪些測試)
- [ ] 所有節點繼承和組成模式皆已記錄
- [ ] 訊號連線和事件流已對應
- [ ] 已定義場景實例化和池化策略
- [ ] 已設定 InputMap 動作
- [ ] 控制節點 UI 遵循 Godot 錨定最佳實務
- [ ] 已識別效能分析點 (60+ FPS 驗證)
- [ ] 資源匯入設定已記錄
- [ ] 平台匯出設定已注意
- [ ] 已為生成實體實作物件池
- [ ] 所有 GDScript 中皆強制執行靜態型別

此任務可確保遊戲開發故事可立即執行，並能有效率地以 AI 驅動開發 Godot 遊戲功能，並強制執行 TDD 實務和 60+ FPS 效能目標。