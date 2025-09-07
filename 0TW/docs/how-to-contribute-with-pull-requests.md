# 如何使用拉取請求進行貢獻

**GitHub 和拉取請求新手？** 本指南將逐步引導您了解基礎知識。

## 什麼是拉取請求？

拉取請求 (PR) 是您在 GitHub 上提出專案變更的方式。可以把它想像成說「這是我想要做的一些變更 - 請檢閱並考慮將它們新增到主專案中。」

## 開始之前

⚠️ **重要**：請保持您的貢獻小而集中！我們偏好許多小型、清晰的變更，而不是一個龐大的變更。

**提交 PR 前的必要條件：**

- **對於錯誤修正**：使用 [錯誤報告範本](https://github.com/bmadcode/bmad-method/issues/new?template=bug_report.md) 建立一個問題
- **對於新功能**：
  1. 在 Discord [#general-dev 頻道](https://discord.gg/gk8jAdXWmj) 中討論
  2. 使用 [功能要求範本](https://github.com/bmadcode/bmad-method/issues/new?template=feature_request.md) 建立一個問題
- **對於重大變更**：一律先開啟一個問題以討論一致性

## 逐步指南

### 1. 派生儲存庫

1. 前往 [BMad-Method 儲存庫](https://github.com/bmadcode/bmad-method)
2. 點擊右上角的「派生」按鈕
3. 這會建立您自己的專案副本

### 2. 複製您的派生

```bash
# 將 YOUR-USERNAME 取代為您實際的 GitHub 使用者名稱
git clone https://github.com/YOUR-USERNAME/bmad-method.git
cd bmad-method
```

### 3. 建立新分支

**切勿直接在 `main` 分支上工作！** 一律為您的變更建立一個新分支：

```bash
# 建立並切換到新分支
git checkout -b fix/typo-in-readme
# 或
git checkout -b feature/add-new-agent
```

**分支命名提示：**

- `fix/description` - 用於錯誤修正
- `feature/description` - 用於新功能
- `docs/description` - 用於文件變更

### 4. 進行變更

- 編輯您要變更的檔案
- 保持變更小而集中於一件事
- 如果可能，測試您的變更

### 5. 提交您的變更

```bash
# 新增您的變更
git add .

# 使用清晰的訊息提交
git commit -m "修正 README.md 中的錯字"
```

**良好的提交訊息：**

- 「修正安裝說明中的錯字」
- 「為新代理程式用法新增範例」
- 「更新文件中已損壞的連結」

**不佳的提交訊息：**

- 「東西」
- 「變更」
- 「更新」

### 6. 推送至您的派生

```bash
# 將您的分支推送至您的派生
git push origin fix/typo-in-readme
```

### 7. 建立拉取請求

1. 前往您在 GitHub 上的派生
2. 您會看到一個綠色的「比較與拉取請求」按鈕 - 點擊它
3. 選取正確的目標分支：
   - **`next` 分支** 用於大多數貢獻 (功能、文件、增強功能)
   - **`main` 分支** 僅用於關鍵修正
4. 使用 CONTRIBUTING.md 中的範本填寫 PR 說明：
   - **什麼**：1-2 句描述變更了什麼
   - **為什麼**：1-2 句解釋原因
   - **如何**：2-3 個關於實作的要點
   - **測試**：您如何測試
5. 參考相關的問題編號 (例如，「修正 #123」)

### 8. 等待審查

- 維護人員將審查您的 PR
- 他們可能會要求變更
- 請耐心並回應回饋

## 什麼是好的拉取請求？

✅ **好的 PR：**

- 一次只變更一件事
- 有清晰、描述性的標題
- 在說明中解釋了什麼和為什麼
- 僅包含需要變更的檔案

❌ **避免：**

- 變更整個檔案的格式
- 一個 PR 中有多個不相關的變更
- 將您的整個專案/儲存庫複製到 PR 中
- 沒有說明的變更

## 常見的錯誤應避免

1. **不要重新格式化整個檔案** - 僅變更必要的內容
2. **不要包含不相關的變更** - 每個 PR 堅持一個修正/功能
3. **不要在問題中貼上程式碼** - 改為建立一個適當的 PR
4. **不要提交您的整個專案** - 貢獻特定的改進

## 需要協助嗎？

- 💬 加入我們的 [Discord 社群](https://discord.gg/gk8jAdXWmj) 以取得即時協助：
  - **#general-dev** - 技術問題和功能討論
  - **#bugs-issues** - 在提交問題前取得有關錯誤的協助
- 💬 在 [GitHub 討論](https://github.com/bmadcode/bmad-method/discussions) 中提問
- 🐛 使用 [錯誤報告範本](https://github.com/bmadcode/bmad-method/issues/new?template=bug_report.md) 回報錯誤
- 💡 使用 [功能要求範本](https://github.com/bmadcode/bmad-method/issues/new?template=feature_request.md) 建議功能
- 📖 閱讀完整的 [貢獻指南](../CONTRIBUTING.md)

## 範例：好的與不好的 PR

### 😀 好的 PR 範例

**標題**：「修正安裝指南中已損壞的連結」
**變更**：一個檔案，一行變更
**說明**：「README.md 中的連結指向錯誤的檔案。已更新為指向正確的安裝指南。」

### 😞 不好的 PR 範例

**標題**：「更新」
**變更**：50 個檔案，整個程式碼庫重新格式化
**說明**：「做了一些改進」

---

**請記住**：我們隨時為您提供協助！不要害怕提問。每個專家都曾經是初學者。