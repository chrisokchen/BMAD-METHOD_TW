# BMAD-METHOD™ AI 助手開發指南

> **注意**：本文件專為 AI 助手（如 Claude、ChatGPT 等）設計，提供協助開發本專案時所需的完整上下文和指南。

## 📋 目錄

- [專案概述](#專案概述)
- [Repository 結構](#repository-結構)
- [核心概念](#核心概念)
- [開發工作流程](#開發工作流程)
- [代碼規範與慣例](#代碼規範與慣例)
- [AI 助手指導原則](#ai-助手指導原則)
- [常用命令](#常用命令)
- [測試與驗證](#測試與驗證)
- [發布流程](#發布流程)
- [疑難排解](#疑難排解)

---

## 專案概述

### 什麼是 BMAD-METHOD™？

BMAD-METHOD™（Breakthrough Method of Agile AI-Driven Development）是一個通用的 AI 代理框架，旨在透過專業化的 AI 代理實現敏捷開發流程。

**兩大核心創新**：

1. **代理式規劃（Agentic Planning）**：專門的代理（Analyst、PM、Architect）協作創建詳細且一致的 PRD 和架構文件
2. **上下文工程開發（Context-Engineered Development）**：Scrum Master 代理將詳細計劃轉換為包含完整上下文的開發 Story

### 技術堆疊

- **執行環境**：Node.js v20.10.0+
- **主要語言**：JavaScript (CommonJS & ESM)、Markdown、YAML
- **代碼品質工具**：ESLint 9.x、Prettier 3.x、Husky、lint-staged
- **測試框架**：Jest 30.x
- **版本控制**：Git + Semantic Versioning
- **發布平台**：npm、GitHub Releases

### 專案目標

- 提供可重複使用的 AI 代理工作流程
- 支援軟體開發完整生命週期（規劃、架構、開發、QA）
- 透過擴展包（Expansion Packs）支援各種領域（遊戲開發、DevOps、創意寫作等）
- 保持代理輕量化，特別是用於 IDE 的開發代理

---

## Repository 結構

### 根目錄結構

```
BMAD-METHOD_TW/
├── bmad-core/              # 核心框架（代理、任務、模板等）
│   ├── agents/            # AI 代理定義（.md 檔案）
│   ├── agent-teams/       # 代理團隊配置（.yaml 檔案）
│   ├── workflows/         # 工作流程定義（.yaml 檔案）
│   ├── templates/         # 文件模板（.yaml 檔案）
│   ├── tasks/             # 可重複使用的任務（.md 檔案）
│   ├── checklists/        # 品質檢查清單（.md 檔案）
│   └── data/              # 知識庫和偏好設定
├── expansion-packs/       # 領域特定擴展
│   ├── bmad-godot-game-dev/
│   ├── bmad-infrastructure-devops/
│   └── ...
├── tools/                 # 建置和工具腳本
│   ├── builders/          # Web bundle 建置工具
│   ├── installer/         # BMad 安裝工具
│   ├── flattener/         # 代碼扁平化工具
│   └── ...
├── dist/                  # 建置輸出（Web UI bundles）
│   ├── agents/            # 單個代理 bundles
│   ├── teams/             # 團隊 bundles
│   └── expansion-packs/   # 擴展包 bundles
├── common/                # 共用工具和任務
│   ├── tasks/             # 跨專案共用任務
│   └── utils/             # 共用工具文件
├── docs/                  # 專案文件
├── .github/               # GitHub Actions 和模板
├── .husky/                # Git hooks
└── package.json           # 專案配置
```

### 關鍵目錄說明

#### `bmad-core/`

這是專案的核心，包含所有代理定義和資源：

- **`agents/`**：每個 `.md` 檔案定義一個 AI 代理（如 `dev.md`、`pm.md`）
  - 包含 YAML 前置資料（角色、依賴項、啟動指令）
  - 以 Markdown 格式描述代理的人格和能力
- **`agent-teams/`**：團隊配置檔案，將多個代理組合成預設團隊
- **`tasks/`**：可重複使用的程序步驟，代理可動態載入
- **`templates/`**：結構化文件模板（PRD、架構規格等）
- **`workflows/`**：定義特定專案類型的步驟序列
- **`data/`**：知識庫（`bmad-kb.md`）和技術偏好（`technical-preferences.md`）

#### `expansion-packs/`

領域特定的代理和資源，不應增加核心代理的上下文負擔。每個擴展包都是獨立的子專案。

#### `tools/`

Node.js 腳本，用於：

- 建置 Web UI bundles（`builders/web-builder.js`）
- 安裝和升級 BMad（`installer/`）
- 驗證代理配置（`cli.js validate`）
- 版本管理（`version-bump.js`）

---

## 核心概念

### 1. 自然語言優先

**重要原則**：BMAD-METHOD™ 的核心框架不包含程式碼，只有自然語言指令。

- 所有內容都是 Markdown 或 YAML
- 代理、任務、模板都用純英文/中文編寫
- 模板是自包含的，嵌入了 LLM 處理指令

### 2. 代理設計哲學

#### 開發代理（Dev Agents）- 用於 IDE

- **必須保持輕量**：最小化上下文開銷
- **專注於編碼**：每一行都應該服務於程式碼生成
- **依賴項要少**：只載入必要的任務和模板
- **小檔案勝於大檔案**：多個專注的小任務優於一個包含多個分支的大任務

#### 規劃代理（Planning Agents）- 用於 Web UI

- 可以有更豐富的上下文
- 可以包含多個任務和模板
- 可以有更複雜的工作流程

### 3. 兩階段工作流程

#### 階段 1：規劃（Web UI）

```mermaid
graph TD
    A[專案構想] --> B[Analyst: 市場研究]
    B --> C[Analyst: 創建專案簡報]
    C --> D[PM: 創建 PRD]
    D --> E[Architect: 創建架構]
    E --> F[PO: 執行主檢查清單]
    F --> G{文件對齊？}
    G -->|是| H[規劃完成]
    G -->|否| I[PO: 更新 Epics & Stories]
    I --> F
```

#### 階段 2：開發（IDE）

```mermaid
graph TD
    A[PO: 分片文件] --> B[SM: 起草下一個 Story]
    B --> C{用戶批准？}
    C -->|是| D[Dev: 實現 Story]
    C -->|否| B
    D --> E[Dev: 完成任務]
    E --> F{用戶驗證？}
    F -->|請求 QA| G[QA: 審查 Story]
    F -->|批准| H[標記完成]
    F -->|需要修復| D
    G --> I{QA 結果？}
    I -->|需要工作| D
    I -->|批准| H
    H --> B
```

### 4. 模板處理系統

模板使用 YAML 格式，包含：

- `template` 區塊：元數據（ID、名稱、版本）
- `workflow` 區塊：互動模式配置
- `sections` 陣列：文件結構，包含嵌套子章節
- 變數替換：使用 `{{variable_name}}` 語法
- 條件章節：使用 `condition` 欄位
- 可重複章節：使用 `repeatable: true`

---

## 開發工作流程

### 分支策略

- **`main` 分支**：穩定版本，用於關鍵修復
  - 🚨 關鍵錯誤修復
  - 🔒 安全補丁
  - 📚 修復嚴重錯誤的文件
- **`next` 分支**：開發分支，用於大多數貢獻
  - ✨ 新功能或代理
  - 🎨 現有功能增強
  - 📚 文件更新
  - ♻️ 代碼重構
  - ⚡ 性能改進
  - 🧪 新測試
  - 🎁 新擴展包

**不確定時，提交到 `next` 分支**。

### 提交訊息慣例

使用 Conventional Commits 格式：

```
feat: 新功能
fix: 錯誤修復
docs: 僅文件變更
refactor: 代碼重構（既不修復錯誤也不添加功能）
test: 添加缺失的測試
chore: 建置流程或輔助工具的變更
```

**提交訊息長度**：保持在 72 個字符以下

**原子性提交**：每個提交應該代表一個邏輯變更

- ✅ 每個提交一個錯誤修復
- ✅ 每個提交一個功能添加
- ❌ 不要混合重構和錯誤修復
- ❌ 不要組合不相關的變更

### Pull Request 指南

#### PR 大小限制

- **理想 PR 大小**：200-400 行代碼變更
- **最大 PR 大小**：800 行（不包括生成的檔案）
- **每個 PR 一個功能/修復**
- **如果變更較大**：拆分成多個較小的 PR

#### PR 描述模板

```markdown
## What

[1-2 句話描述變更內容]

## Why

[1-2 句話解釋為何需要此變更]
Fixes #[issue number] (如適用)

## How

[2-3 個要點列出實現方式]

## Testing

[1-2 句話說明如何測試]
```

**最大 PR 描述長度**：200 字（不包括程式碼範例）

### 本地開發流程

1. **Fork 並 Clone**

   ```bash
   git clone https://github.com/YOUR-USERNAME/BMAD-METHOD_TW.git
   cd BMAD-METHOD_TW
   ```

2. **建立功能分支**

   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **進行變更並測試**

   ```bash
   # 執行所有驗證檢查
   npm run pre-release

   # 或單獨執行
   npm run validate     # 驗證代理/團隊配置
   npm run format:check # 檢查代碼格式
   npm run lint         # 檢查 linting 問題
   ```

4. **修復問題**（如果有）

   ```bash
   # 自動修復所有問題
   npm run fix

   # 或單獨修復
   npm run format      # 修復格式問題
   npm run lint:fix    # 修復 linting 問題
   ```

5. **提交變更**

   ```bash
   git add .
   git commit -m "feat: add amazing feature"
   ```

6. **推送到您的 Fork**

   ```bash
   git push origin feature/amazing-feature
   ```

7. **開啟 Pull Request**
   - CI/CD 會自動在 PR 上執行

---

## 代碼規範與慣例

### ESLint 配置

專案使用 ESLint 9.x 的扁平配置系統（`eslint.config.mjs`）：

- **基礎規則**：`@eslint/js` 推薦配置
- **Node.js 規則**：支援混合 ESM 和 CommonJS
- **現代最佳實踐**：`eslint-plugin-unicorn`
- **YAML Linting**：`eslint-plugin-yml`
- **與 Prettier 整合**：`eslint-config-prettier`

#### 關鍵 ESLint 規則

- 允許 `console` 語句（CLI 工具）
- YAML 檔案必須使用 `.yaml` 副檔名
- YAML 中優先使用雙引號
- 工具腳本放寬某些規則（`tools/**/*.js`）

### Prettier 配置

位置：`prettier.config.mjs`

```javascript
{
  printWidth: 100,
  tabWidth: 2,
  useTabs: false,
  semi: true,
  singleQuote: true,        // JavaScript 使用單引號
  trailingComma: 'all',
  bracketSpacing: true,
  arrowParens: 'always',
  endOfLine: 'lf',
  proseWrap: 'preserve',    // Markdown 保持原樣
}
```

#### 檔案類型特定設定

- **`.md`**：保持散文換行
- **`.yaml`**：使用雙引號
- **`.json`, `.jsonc`**：使用雙引號
- **`.cjs`**：使用 Babel 解析器

### Git Hooks

專案使用 Husky 和 lint-staged：

#### Pre-commit Hook（`.husky/pre-commit`）

```bash
npx --no-install lint-staged
```

#### lint-staged 配置（`package.json`）

```json
{
  "lint-staged": {
    "**/*.{js,cjs,mjs}": [
      "eslint --fix --max-warnings=0",
      "prettier --write"
    ],
    "**/*.yaml": [
      "eslint --fix",
      "prettier --write"
    ],
    "**/*.{json,md}": [
      "prettier --write"
    ]
  }
}
```

### 檔案命名慣例

- **JavaScript**：kebab-case（例如：`web-builder.js`）
- **Markdown**：kebab-case（例如：`core-architecture.md`）
- **YAML**：kebab-case（例如：`team-fullstack.yaml`）
- **代理檔案**：小寫，單字分隔（例如：`dev.md`、`bmad-master.md`）

---

## AI 助手指導原則

### 核心原則（來自 `docs/GUIDING-PRINCIPLES.md`）

#### 1. 開發代理必須保持輕量

- **最小化開發代理依賴項**：在 IDE 中工作的開發代理必須具有最小的上下文開銷
- **為程式碼保留上下文**：每一行都很重要 - 開發代理應專注於編碼，而非文件
- **規劃代理可以更大**：在 Web UI 中使用的規劃代理（PM、Architect）可以有更複雜的任務和依賴項
- **小檔案，按需載入**：多個小型專注檔案優於包含許多分支的大檔案

#### 2. 自然語言優先

- **一切都是 Markdown**：代理、任務、模板 - 都用純英文編寫
- **核心中無程式碼**：框架本身不包含程式碼，只有自然語言指令
- **自包含模板**：模板定義為 YAML 檔案，包含元數據、工作流程配置和詳細的內容生成指令

#### 3. 代理和任務設計

- **代理定義角色**：每個代理都是具有特定專業知識的人格（例如：前端開發者、API 開發者）
- **任務是程序**：代理遵循的分步指令以完成工作
- **模板是輸出**：帶有嵌入式生成指令的結構化文件
- **依賴項很重要**：明確聲明所需內容

### 何時添加到核心 vs. 何時創建擴展包

#### 添加到核心

- 僅限通用軟體開發需求
- 不會增加開發代理上下文
- 遵循現有代理/任務/模板模式

#### 創建擴展包

- 軟體開發以外的領域特定需求
- 非技術領域（商業、健康、教育、創意）
- 專業技術領域（遊戲、基礎設施、移動）
- 大量文件或知識庫
- 任何會增加核心代理負擔的內容

### 任務編寫規則

1. 編寫清晰的分步程序
2. 使用 Markdown 格式以提高可讀性
3. 保持開發代理任務專注和簡潔
4. 規劃任務可以更詳細
5. **優先使用多個小任務而非一個大型分支任務**
   - 而不是一個具有許多條件路徑的任務
   - 創建多個專注的任務供代理選擇
   - 這保持上下文開銷最小
6. **重複使用通用任務** - 不要創建新的文件創建任務
   - 使用現有的 `create-doc` 任務
   - 傳遞適當的 YAML 模板
   - 這保持一致性並減少重複

### 模板規則

模板遵循 BMad 文件模板規範（`common/utils/bmad-doc-template.md`）：

1. **結構**：使用 YAML 定義，包含清晰的元數據、工作流程配置和章節層次結構
2. **關注點分離**：LLM 的指令在 `instruction` 欄位中，與內容分離
3. **可重複使用性**：模板與代理無關，可跨不同代理使用
4. **關鍵組件**：
   - `template` 區塊用於元數據
   - `workflow` 區塊用於互動模式
   - `sections` 陣列定義文件結構
   - 每個章節都有 `id`、`title` 和 `instruction` 欄位
5. **高級功能**：
   - 使用 `{{variable_name}}` 語法的變數替換
   - 帶有 `condition` 欄位的條件章節
   - 帶有 `repeatable: true` 的可重複章節
   - 帶有 `owner` 和 `editors` 欄位的代理權限
6. **清晰輸出**：YAML 結構確保所有處理邏輯與生成的內容分離

### 與此專案互動時的最佳實踐

1. **尊重分支策略**：
   - 關鍵修復 → `main`
   - 所有其他內容 → `next`
   - 不確定時 → `next`

2. **在提交前驗證**：
   ```bash
   npm run pre-release
   ```

3. **保持 PR 小而專注**：
   - 每個 PR 一個邏輯變更
   - < 800 行代碼變更
   - 使用提供的 PR 描述模板

4. **遵循現有模式**：
   - 查看現有代理以了解結構
   - 查看現有任務以了解風格
   - 查看現有模板以了解格式

5. **測試您的變更**：
   - 驗證代理配置：`npm run validate`
   - 檢查格式：`npm run format:check`
   - 運行 linter：`npm run lint`
   - 修復問題：`npm run fix`

6. **文件化您的變更**：
   - 更新相關的 `.md` 檔案
   - 如果適用，添加範例
   - 在 PR 描述中解釋變更

7. **理解上下文限制**：
   - 開發代理 = 精簡
   - 規劃代理 = 可以更豐富
   - 擴展包 = 領域特定

8. **使用 TypeScript 類型提示**（如果適用）：
   - 雖然這是一個 JavaScript 專案，但工具使用 JSDoc 註釋
   - 遵循現有模式以保持一致性

---

## 常用命令

### 建置與驗證

```bash
# 建置所有代理和團隊 bundles
npm run build

# 僅建置代理
npm run build:agents

# 僅建置團隊
npm run build:teams

# 驗證所有代理和團隊配置
npm run validate

# 列出所有可用代理
npm run list:agents
```

### 代碼品質

```bash
# 執行所有預發布檢查（驗證 + 格式 + lint）
npm run pre-release

# 檢查代碼格式
npm run format:check

# 格式化所有檔案
npm run format

# 運行 linter
npm run lint

# 自動修復 linting 問題
npm run lint:fix

# 修復所有問題（格式 + lint）
npm run fix
```

### 安裝與設定

```bash
# 在專案中安裝 BMad
npm run install:bmad

# 設定 Git hooks（可選但建議）
npm run setup:hooks
```

### 版本管理

```bash
# 預覽下一個版本的發布說明
npm run preview:release

# 升級版本（手動）
npm run version:patch  # 5.1.0 → 5.1.1
npm run version:minor  # 5.1.0 → 5.2.0
npm run version:major  # 5.1.0 → 6.0.0

# 升級所有版本（核心 + 擴展包）
npm run version:all:patch
npm run version:all:minor
npm run version:all:major
```

### 發布（維護者專用）

```bash
# 透過 GitHub Actions 觸發發布
npm run release:patch
npm run release:minor
npm run release:major

# 觀察發布進度
npm run release:watch
```

### 開發工具

```bash
# 扁平化代碼庫用於 AI 分析
npm run flatten

# 列出所有代理
npm run list:agents
```

---

## 測試與驗證

### 代理驗證

專案包含一個驗證系統，用於確保所有代理和團隊配置正確：

```bash
npm run validate
```

這會檢查：

- ✅ YAML 語法有效性
- ✅ 必需欄位存在
- ✅ 依賴項引用存在的檔案
- ✅ 模板結構正確
- ✅ 工作流程定義有效

### 格式驗證

```bash
# 檢查但不修改
npm run format:check

# 檢查並修復
npm run format
```

### Linting 驗證

```bash
# 檢查但不修復
npm run lint

# 檢查並修復
npm run lint:fix
```

### 完整的預發布檢查

在創建 PR 之前，務必運行：

```bash
npm run pre-release
```

這會依次執行：

1. `npm run validate` - 驗證配置
2. `npm run format:check` - 檢查格式
3. `npm run lint` - 檢查 linting

### Git Hooks 自動驗證

如果您設定了 Git hooks（`npm run setup:hooks`），lint-staged 會在提交時自動：

- 對變更的 JS/CJS/MJS 檔案執行 ESLint 並修復
- 對變更的 YAML 檔案執行 ESLint
- 對變更的 JSON/MD 檔案執行 Prettier

---

## 發布流程

### 版本策略

BMAD-METHOD™ 使用 Semantic Versioning：

- **Patch**（5.1.0 → 5.1.1）：錯誤修復、小改進
- **Minor**（5.1.0 → 5.2.0）：新功能、增強功能
- **Major**（5.1.0 → 6.0.0）：破壞性變更、重大重新設計

### 發布工作流程（維護者）

#### 1. 預覽發布

```bash
npm run preview:release
```

這會顯示：

- 自上次發布以來的提交
- 分類的變更
- 估計的下一個版本
- 發布說明預覽

#### 2. 觸發發布

**命令行方式（推薦）**：

```bash
npm run release:patch    # 或 minor / major
npm run release:watch    # 觀察進度
```

**GitHub UI 方式**：

1. 前往 **GitHub Actions** → **Manual Release**
2. 點擊 **"Run workflow"**
3. 選擇版本升級類型（patch/minor/major）

#### 3. 自動執行的操作

GitHub Actions 工作流程會自動：

1. ✅ 驗證（運行測試、linting、格式檢查）
2. ✅ 升級版本（更新 `package.json` 和安裝程式版本）
3. ✅ 生成發布說明（將提交分類為功能/修復/維護）
4. ✅ 創建 Git 標籤
5. ✅ 發布到 NPM（使用 `@latest` 標籤）
6. ✅ 創建 GitHub Release

### 發布說明格式

發布說明自動生成並分類：

```markdown
## 🚀 What's New in v5.2.0

### ✨ New Features

- feat: add team collaboration mode
- feat: enhance CLI with interactive prompts

### 🐛 Bug Fixes

- fix: resolve installation path issues
- fix: handle edge cases in agent loading

### 🔧 Maintenance

- chore: update dependencies
- chore: improve error messages

## 📦 Installation

```bash
npx bmad-method install
```

**Full Changelog**: https://github.com/bmadcode/BMAD-METHOD/compare/v5.1.0...v5.2.0
```

### 用戶如何獲取更新

發布後，用戶可以立即使用新版本：

```bash
npx bmad-method install    # 總是獲取最新版本
```

---

## 疑難排解

### 常見問題

#### 1. 驗證失敗

**問題**：`npm run validate` 報告錯誤

**解決方案**：

- 檢查錯誤訊息中的具體檔案和欄位
- 確保所有 YAML 檔案語法正確
- 驗證依賴項引用存在的檔案
- 查看現有代理以了解正確結構

#### 2. 格式檢查失敗

**問題**：`npm run format:check` 失敗

**解決方案**：

```bash
npm run format
```

這會自動修復所有格式問題。

#### 3. Linting 錯誤

**問題**：`npm run lint` 報告錯誤

**解決方案**：

```bash
npm run lint:fix
```

對於無法自動修復的問題，請檢查錯誤訊息並手動修復。

#### 4. Pre-commit Hook 失敗

**問題**：提交時 Git hook 失敗

**解決方案**：

1. 查看錯誤訊息
2. 運行 `npm run fix` 自動修復
3. 手動修復剩餘問題
4. 再次提交

#### 5. 建置失敗

**問題**：`npm run build` 失敗

**解決方案**：

1. 首先運行 `npm run validate` 找出配置問題
2. 檢查所有代理依賴項是否存在
3. 確保模板 YAML 格式正確
4. 查看建置錯誤訊息以了解具體問題

#### 6. 安裝失敗

**問題**：`npm run install:bmad` 失敗

**解決方案**：

- 確保 Node.js 版本 >= 20.10.0
- 運行 `npm install` 安裝所有依賴項
- 檢查檔案權限
- 查看錯誤訊息以了解具體問題

### 取得幫助

如果您遇到問題：

1. **查看文件**：
   - [User Guide](docs/user-guide.md)
   - [Core Architecture](docs/core-architecture.md)
   - [Guiding Principles](docs/GUIDING-PRINCIPLES.md)

2. **搜尋現有問題**：
   - [GitHub Issues](https://github.com/bmadcode/bmad-method/issues)
   - [GitHub Discussions](https://github.com/bmadcode/bmad-method/discussions)

3. **加入社群**：
   - [Discord Community](https://discord.gg/gk8jAdXWmj)

4. **創建問題**：
   - 使用提供的問題模板
   - 提供詳細的重現步驟
   - 包含錯誤訊息和環境詳細資訊

---

## 快速參考

### 檔案位置快查

| 內容 | 位置 |
|------|------|
| 代理定義 | `bmad-core/agents/*.md` |
| 團隊配置 | `bmad-core/agent-teams/*.yaml` |
| 工作流程 | `bmad-core/workflows/*.yaml` |
| 模板 | `bmad-core/templates/*.yaml` |
| 任務 | `bmad-core/tasks/*.md` |
| 檢查清單 | `bmad-core/checklists/*.md` |
| 知識庫 | `bmad-core/data/bmad-kb.md` |
| 技術偏好 | `bmad-core/data/technical-preferences.md` |
| 擴展包 | `expansion-packs/` |
| 建置工具 | `tools/builders/` |
| 安裝程式 | `tools/installer/` |
| 建置輸出 | `dist/` |

### 重要檔案

| 檔案 | 用途 |
|------|------|
| `package.json` | NPM 配置、腳本、依賴項 |
| `eslint.config.mjs` | ESLint 配置 |
| `prettier.config.mjs` | Prettier 配置 |
| `.gitignore` | Git 忽略規則 |
| `.husky/pre-commit` | Git pre-commit hook |
| `CONTRIBUTING.md` | 貢獻指南 |
| `docs/GUIDING-PRINCIPLES.md` | 核心原則 |
| `docs/core-architecture.md` | 架構說明 |
| `docs/user-guide.md` | 用戶指南 |

### 關鍵概念對照

| 英文術語 | 中文譯名 | 說明 |
|---------|---------|------|
| Agent | 代理 | AI 角色，具有特定專業知識 |
| Task | 任務 | 可重複使用的程序步驟 |
| Template | 模板 | 結構化文件範本 |
| Workflow | 工作流程 | 預定義的步驟序列 |
| Expansion Pack | 擴展包 | 領域特定的代理和資源 |
| Bundle | Bundle（打包檔案） | 用於 Web UI 的合併檔案 |
| Story | Story（開發故事） | 開發任務的詳細描述 |
| Epic | Epic（史詩） | 大型功能的集合 |
| Shard | 分片 | 將大文件拆分成小塊 |

---

## 結語

本文件旨在為 AI 助手提供完整的上下文，以便在協助開發 BMAD-METHOD™ 時能夠：

1. ✅ 理解專案結構和哲學
2. ✅ 遵循既定的代碼規範和慣例
3. ✅ 做出符合指導原則的決策
4. ✅ 提供高品質、一致的貢獻
5. ✅ 有效地解決問題和疑難排解

**記住核心原則**：

- 自然語言優先，核心框架中無程式碼
- 開發代理保持輕量，規劃代理可以豐富
- 小而專注的任務優於大而分支的任務
- 領域特定功能屬於擴展包
- 在提交前總是驗證（`npm run pre-release`）

**如有疑問**：

1. 查看現有模式
2. 參考文件
3. 運行驗證工具
4. 詢問社群

---

**最後更新**：2025-01-17
**版本**：4.43.0
**維護者**：BMad Code 社群

祝編碼愉快！🚀
