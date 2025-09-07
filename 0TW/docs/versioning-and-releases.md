# 版本控制與發行

BMad 方法使用簡化的發行系統，具備手動控制和自動產生發行說明的功

## 🚀 發行工作流程

### 命令列發行 (建議)

建立包含精美發行說明的發行版本最快的方法：

```bash
# 預覽發行內容
npm run preview:release

# 建立發行版本
npm run release:patch    # 5.1.0 → 5.1.1 (錯誤修正)
npm run release:minor    # 5.1.0 → 5.2.0 (新功能)
npm run release:major    # 5.1.0 → 6.0.0 (重大變更)

# 監看發行流程
npm run release:watch
```

### 單行發行

```bash
npm run preview:release && npm run release:minor && npm run release:watch
```

## 📝 自動化流程

當您觸發發行時，GitHub Actions 工作流程會自動：

1. ✅ **驗證** - 執行測試、程式碼風格檢查和格式化檢查
2. ✅ **提升版本** - 更新 `package.json` 和安裝程式版本
3. ✅ **產生發行說明** - 將上次發行以來的提交分類：
   - ✨ **新功能** (`feat:`、`Feature:`)
   - 🐛 **錯誤修正** (`fix:`、`Fix:`)
   - 🔧 **維護** (`chore:`、`Chore:`)
   - 📦 **其他變更** (所有其他)
4. ✅ **建立 Git 標籤** - 標記發行版本
5. ✅ **發布至 NPM** - 附帶 `@latest` 標籤供使用者安裝
6. ✅ **建立 GitHub 發行** - 附帶格式化的發行說明

## 📋 發行說明範例

工作流程會自動產生如下的專業發行說明：

````markdown
## 🚀 v5.2.0 的新功能

### ✨ 新功能

- feat: 新增團隊協作模式
- feat: 透過互動式提示增強 CLI

### 🐛 錯誤修正

- fix: 解決安裝路徑問題
- fix: 處理代理程式載入的邊界情況

### 🔧 維護

- chore: 更新相依性
- chore: 改善錯誤訊息

## 📦 安裝

```bash
npx bmad-method install
```
````

**完整變更記錄**：https://github.com/bmadcode/BMAD-METHOD/compare/v5.1.0...v5.2.0

````

## 🎯 使用者安裝

任何發行後，使用者都可以立即透過以下指令取得新版本：

```bash
npx bmad-method install    # 一律取得最新發行版本
```

## 📊 發行前預覽

務必預覽您的發行內容：

```bash
npm run preview:release
```

這會顯示：

- 上次發行以來的提交
- 分類後的變更
- 預估的下一個版本
- 發行說明預覽

## 🔧 手動發行 (GitHub UI)

您也可以透過 GitHub Actions 觸發發行：

1. 前往 **GitHub Actions** → **手動發行**
2. 點擊 **「執行工作流程」**
3. 選擇版本提升類型 (patch/minor/major)
4. 其他一切都會自動發生

## 📈 版本策略

- **修補程式** (5.1.0 → 5.1.1)：錯誤修正、微幅改善
- **次要版本** (5.1.0 → 5.2.0)：新功能、增強功能
- **主要版本** (5.1.0 → 6.0.0)：重大變更、大幅重新設計

## 🛠️ 開發工作流程

1. **自由開發** - 將 PR 合併至 main，而不會觸發發行
2. **測試未發行的變更** - 複製儲存庫以測試最新的 main 分支
3. **準備就緒時發行** - 使用命令列或 GitHub Actions 來發行版本
4. **使用者取得更新** - 透過簡單的 `npx bmad-method install` 指令

這讓您能完全控制發行時間，同時自動化所有繁瑣的部分，例如版本提升、發行說明和發布。

## 🔍 疑難排解

### 檢查發行狀態

```bash
gh run list --workflow="手動發行"
npm view bmad-method dist-tags
git tag -l | sort -V | tail -5
```

### 檢視最新發行

```bash
gh release view --web
npm view bmad-method versions --json
```

### 若需要版本同步

如果您的本機檔案在發行後與已發布的版本不符：

```bash
./tools/sync-version.sh    # 自動將本機檔案與 npm 最新版本同步
```

### 若發行失敗

- 檢查 GitHub Actions 記錄：`gh run view <run-id> --log-failed`
- 驗證 NPM 權杖是否已設定
- 確保分支保護允許工作流程推送
````