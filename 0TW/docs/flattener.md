# 程式碼庫扁平化工具

BMAD-METHOD™ 包含一個強大的程式碼庫扁平化工具，旨在準備您的專案檔案以供 AI 模型在上传到 Web AI 工具時使用。此工具會將您的整個程式碼庫彙總到一個 XML 檔案中，讓您輕鬆與 AI 助理分享您的專案內容，以進行分析、偵錯或開發協助。

## 功能

- **AI 最佳化輸出**：產生專為 AI 模型使用而設計的乾淨 XML 格式
- **智慧篩選**：自動遵循 `.gitignore` 模式以排除不必要的檔案，外加可選的專案層級 `.bmad-flattenignore` 以進行額外排除 (如果計畫扁平化現有儲存庫以進行外部更新和分析)
- **二進位檔案偵測**：智慧地識別並排除二進位檔案，專注於原始程式碼
- **進度追蹤**：即時進度指示器和全面的完成統計資料
- **彈性輸出**：可自訂的輸出檔案位置和命名

## 用法

```bash
# 基本用法 - 在目前目錄中建立 flattened-codebase.xml
npx bmad-method flatten

# 指定自訂輸入目錄
npx bmad-method flatten --input /path/to/source/directory
npx bmad-method flatten -i /path/to/source/directory

# 指定自訂輸出檔案
npx bmad-method flatten --output my-project.xml
npx bmad-method flatten -o /path/to/output/codebase.xml

# 結合輸入和輸出選項
npx bmad-method flatten --input /path/to/source --output /path/to/output/codebase.xml
```

## 範例輸出

此工具將顯示進度並提供全面的摘要：

```text
📊 完成摘要：
✅ 已成功將 156 個檔案處理至 flattened-codebase.xml
📁 輸出檔案：/path/to/your/project/flattened-codebase.xml
📏 原始碼總大小：2.3 MB
📄 產生的 XML 大小：2.1 MB
📝 總程式碼行數：15,847
🔢 預估權杖數：542,891
📊 檔案明細：142 個文字檔、14 個二進位檔、0 個錯誤
```

產生的 XML 檔案包含您專案的文字型原始碼檔案，採用 AI 模型可以輕鬆解析和理解的結構化格式，非常適合程式碼審查、架構討論或取得 BMAD-METHOD™ 專案的 AI 協助。

## 進階用法與選項

- CLI 選項
  - `-i, --input <path>`：要扁平化的目錄。預設值：目前工作目錄或在互動式執行時自動偵測的專案根目錄。
  - `-o, --output <path>`：輸出檔案路徑。預設值：所選目錄中的 `flattened-codebase.xml`。
- 互動模式
  - 如果您未傳遞 `--input` 和 `--output` 且終端機是互動式的 (TTY)，此工具將嘗試偵測您的專案根目錄 (透過尋找 `.git`、`package.json` 等標記) 並提示您確認或覆寫路徑。
  - 在非互動式內容中 (例如 CI)，它會靜默地偏好偵測到的根目錄；否則它會退回至目前目錄和預設檔名。
- 檔案探索與忽略
  - 在 git 儲存庫中時，使用 `git ls-files` 以求速度和正確性；否則退回至基於 glob 的掃描。
  - 套用您的 `.gitignore` 外加一組精選的預設忽略模式 (例如 `node_modules`、建置輸出、快取、日誌、IDE 資料夾、鎖定檔、大型媒體/二進位檔、`.env*` 和先前產生的 XML 輸出)。
  - 支援專案根目錄中的可選 `.bmad-flattenignore` 檔案以取得額外的忽略模式 (gitignore 風格)。如果存在，其規則會在 `.gitignore` 和預設值之後套用。

## `.bmad-flattenignore` 範例

在專案根目錄中建立一個 `.bmad-flattenignore` 檔案，以排除必須保留在 git 中但不應包含在扁平化 XML 中的檔案：

```text
seeds/**
scripts/private/**
**/*.snap
```

- 二進位處理
  - 偵測並從 XML 內容中排除二進位檔案。它們會計入最終摘要中，但不會嵌入輸出中。
- XML 格式與安全性
  - 使用根元素 `<files>` 的 UTF-8 編碼檔案。
  - 每個文字檔都以 `<file path="relative/path">` 元素發出，其內容包裝在 `<![CDATA[ ... ]]>` 中。
  - 此工具會透過分割 CDATA 來安全地處理內容中出現的 `]]>`，以維持正確性。
  - 檔案內容會按原樣保留並在 XML 中縮排以提高可讀性。
- 效能
  - 根據您的 CPU 和工作負載大小自動選取並行性。無需設定。
  - 在 git 儲存庫中執行可提高探索效能。

## 最小 XML 範例

```xml
<?xml version="1.0" encoding="UTF-8"?>
<files>
  <file path="src/index.js"><![CDATA[
    // 您的原始碼內容
  ]]></file>
</files>
```