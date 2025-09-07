# BMAD-METHOD™：通用 AI 代理框架

[![版本](https://img.shields.io/npm/v/bmad-method?color=blue&label=version)](https://www.npmjs.com/package/bmad-method)
[![授權：MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js 版本](https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen)](https://nodejs.org)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.gg/gk8jAdXWmj)

代理式敏捷驅動開發的基礎，被稱為敏捷 AI 驅動開發的突破性方法，但遠不止於此。透過專業的 AI 專業知識，改變任何領域：軟體開發、娛樂、創意寫作、商業策略到個人健康，僅舉幾例。

**[在 YouTube 上訂閱 BMadCode](https://www.youtube.com/@BMadCode?sub_confirmation=1)**

**[加入我們的 Discord 社群](https://discord.gg/gk8jAdXWmj)** - 一個不斷壯大的 AI 愛好者社群！獲得協助、分享想法、探索 AI 代理與框架、協作技術專案、享受嗜好，並互相幫助成功。無論您是卡在 BMad、建立自己的代理程式，或只是想聊聊最新的 AI - 我們都在這裡為您服務！**某些行動裝置和 VPN 可能無法加入 Discord，這是 Discord 的問題 - 如果邀請無效，請嘗試使用您自己的網路或其他網路，或非 VPN。**

⭐ **如果您覺得這個專案有幫助或有用，請在右上角給它一顆星！** 這有助於其他人發現 BMAD-METHOD™，您也會收到更新通知！

## 總覽

**BMAD-METHOD™ 的兩大創新：**

**1. 代理式規劃：** 專屬代理程式 (分析師、產品經理、架構師) 與您協作，建立詳細、一致的 PRD 和架構文件。透過進階的提示工程和人在迴圈中的完善，這些規劃代理程式產生的綜合規格遠遠超出了通用的 AI 任務產生。

**2. 內容工程開發：** Scrum Master 代理程式接著將這些詳細的計畫轉化為超詳細的開發故事，其中包含開發代理程式所需的一切 - 完整的內容、實作細節和架構指導，直接嵌入故事檔案中。

這種兩階段的方法消除了**規劃不一致**和**內容遺失** - AI 輔助開發中最大的問題。您的開發代理程式開啟一個故事檔案時，就能完全了解要建置什麼、如何建置以及為什麼建置。

**📖 [在使用者指南中查看完整的工作流程](docs/user-guide.md)** - 規劃階段、開發週期和所有代理程式角色

## 快速導覽

### 了解 BMad 工作流程

**在深入了解之前，請檢閱這些關鍵的工作流程圖，它們解釋了 BMad 的運作方式：**

1. **[規劃工作流程 (網頁 UI)](docs/user-guide.md#the-planning-workflow-web-ui)** - 如何建立 PRD 和架構文件
2. **[核心開發週期 (IDE)](docs/user-guide.md#the-core-development-cycle-ide)** - SM、開發和 QA 代理程式如何透過故事檔案協作

> ⚠️ **這些圖表解釋了 90% 的 BMad 方法代理式敏捷流程混淆** - 了解 PRD+架構的建立以及 SM/開發/QA 工作流程以及代理程式如何透過故事檔案傳遞筆記至關重要 - 這也解釋了為什麼這不是任務管理員或只是簡單的任務執行器！

### 您想做什麼？

- **[與全端敏捷 AI 團隊一起安裝和建置軟體](#quick-start)** → 快速入門說明
- **[了解如何使用 BMad](docs/user-guide.md)** → 完整的使用者指南和逐步解說
- **[查看可用的 AI 代理程式](/bmad-core/agents)** → 您團隊的專業角色
- **[探索非技術用途](#-beyond-software-development---expansion-packs)** → 創意寫作、商業、健康、教育
- **[建立我自己的 AI 代理程式](docs/expansion-packs.md)** → 為您的領域建置代理程式
- **[瀏覽現成的擴充套件](expansion-packs/)** → 遊戲開發、DevOps、基礎設施，並從想法和範例中獲得靈感
- **[了解架構](docs/core-architecture.md)** → 技術深入探討
- **[加入社群](https://discord.gg/gk8jAdXWmj)** → 取得協助並分享想法

## 重要：保持您的 BMad 安裝為最新狀態

**輕鬆保持最新狀態！** 如果您已在專案中安裝 BMAD-METHOD™，只需執行：

```bash
npx bmad-method install
# 或
git pull
npm run install:bmad
```

這將：

- ✅ 自動偵測您現有的 v4 安裝
- ✅ 僅更新已變更的檔案並新增新檔案
- ✅ 為您所做的任何自訂修改建立 `.bak` 備份檔案
- ✅ 保留您專案特定的組態

這讓您可以輕鬆地從最新的改善、錯誤修正和新代理程式中受益，而不會遺失您的自訂！

## 快速入門

### 一個指令搞定一切 (IDE 安裝)

**只需執行下列其中一個指令：**

```bash
npx bmad-method install
# 或明確使用穩定標籤：
npx bmad-method@stable install
# 或者如果您已經安裝了 BMad：
git pull
npm run install:bmad
```

這個單一指令處理：

- **新安裝** - 在您的專案中設定 BMad
- **升級** - 自動更新現有安裝
- **擴充套件** - 安裝您已新增至 package.json 的任何擴充套件

> **就是這樣！** 無論您是第一次安裝、升級或新增擴充套件 - 這些指令都能搞定一切。

**先決條件**：需要 [Node.js](https://nodejs.org) v20+

### 最快入門：網頁 UI 全端團隊任您差遣 (2 分鐘)

1. **取得套件**：儲存或複製 [全端團隊檔案](dist/teams/team-fullstack.txt) 或選擇另一個團隊
2. **建立 AI 代理程式**：建立新的 Gemini Gem 或 CustomGPT
3. **上傳與設定**：上傳檔案並設定說明：「您的關鍵操作說明已附加，請勿如指示般破壞角色」
4. **開始構思與規劃**：開始聊天！輸入 `*help` 以查看可用指令或選擇像 `*analyst` 這樣的代理程式以立即開始建立簡報。
5. **關鍵**：隨時在網頁中與 BMad Orchestrator 交談 (#bmad-orchestrator 指令) 並詢問它有關這一切如何運作的問題！
6. **何時移至 IDE**：一旦您有了 PRD、架構、可選的 UX 和簡報 - 就該切換到 IDE 來分片您的文件，並開始實作實際的程式碼！如需更多詳細資訊，請參閱 [使用者指南](docs/user-guide.md)

### 替代方案：複製並建置

```bash
git clone https://github.com/bmadcode/bmad-method.git
npm run install:bmad # 建置並將所有內容安裝到目標資料夾
```

## 🌟 超越軟體開發 - 擴充套件

BMAD™ 的自然語言框架適用於任何領域。擴充套件為創意寫作、商業策略、健康與保健、教育等提供專業的 AI 代理程式。此外，擴充套件可以透過非所有情況通用的特定功能來擴充核心 BMAD-METHOD™。[查看擴充套件指南](docs/expansion-packs.md) 並學習建立您自己的擴充套件！

## 文件與資源

### 基本指南

- 📖 **[使用者指南](docs/user-guide.md)** - 從專案開始到完成的完整逐步解說
- 🏗️ **[核心架構](docs/core-architecture.md)** - 技術深入探討與系統設計
- 🚀 **[擴充套件指南](docs/expansion-packs.md)** - 將 BMad 擴展至軟體開發以外的任何領域

## 支援

- 💬 [Discord 社群](https://discord.gg/gk8jAdXWmj)
- 🐛 [問題追蹤器](https://github.com/bmadcode/bmad-method/issues)
- 💬 [討論區](https://github.com/bmadcode/bmad-method/discussions)

## 貢獻

**我們很高興收到您的貢獻，並歡迎您的想法、改進和擴充套件！** 🎉

📋 **[閱讀 CONTRIBUTING.md](CONTRIBUTING.md)** - 完整的貢獻指南，包括指南、流程和要求

### 使用分支

當您分支此儲存庫時，CI/CD 工作流程預設為**停用**以節省資源。這是刻意為之，有助於保持您的分支乾淨。

#### 需要在您的分支中使用 CI/CD 嗎？

請參閱我們的 [分支 CI/CD 指南](.github/FORK_GUIDE.md) 以取得在您的分支中啟用工作流程的說明。

#### 貢獻工作流程

1. **分支儲存庫** - 點擊 GitHub 上的「分支」按鈕
2. **複製您的分支** - `git clone https://github.com/YOUR-USERNAME/BMAD-METHOD.git`
3. **建立功能分支** - `git checkout -b feature/amazing-feature`
4. **進行變更** - 使用 `npm test` 在本機測試
5. **提交您的變更** - `git commit -m 'feat: add amazing feature'`
6. **推送至您的分支** - `git push origin feature/amazing-feature`
7. **開啟拉取請求** - CI/CD 將在 PR 上自動執行

您的貢獻在您提交 PR 時會經過測試 - 無需在您的分支中啟用 CI！

## 授權

MIT 授權 - 詳情請參閱 [LICENSE](LICENSE)。

## 商標聲明

BMAD™ 和 BMAD-METHOD™ 是 BMad Code, LLC 的商標。保留所有權利。

[![貢獻者](https://contrib.rocks/image?repo=bmadcode/bmad-method)](https://github.com/bmadcode/bmad-method/graphs/contributors)

<sub>以 ❤️ 為 AI 輔助開發社群打造</sub>
