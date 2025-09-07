<!-- 由 BMAD™ Core 提供支援 -->

# 文件分片任務

## 目的

- 將大型文件根據第二級章節分割成多個較小的文件
- 建立資料夾結構以組織分片後的文件
- 維護所有內容的完整性，包括程式碼區塊、圖表和 markdown 格式

## 主要方法：使用 markdown-tree 自動化

[[LLM：首先，檢查 .bmad-godot-game-dev/config.yaml 中的 markdownExploder 是否設定為 true。如果是，請嘗試執行指令：`md-tree explode {input file} {output path}`。

如果指令成功，請通知使用者文件已成功分片並停止 - 不要繼續進行。

如果指令失敗 (特別是出現指令找不到或不可用的錯誤)，請通知使用者：「markdownExploder 設定已啟用，但 md-tree 指令不可用。請選擇：

1. 使用 `npm install -g @kayvan/markdown-tree-parser` 全域安裝 @kayvan/markdown-tree-parser
2. 或在 .bmad-godot-game-dev/config.yaml 中將 markdownExploder 設定為 false

**重要：請在此停止 - 在採取上述其中一項行動之前，不要繼續手動分片。**」

如果 markdownExploder 設定為 false，請通知使用者：「markdownExploder 設定目前為 false。為了獲得更好的效能和可靠性，您應該：

1. 在 .bmad-godot-game-dev/config.yaml 中將 markdownExploder 設定為 true
2. 使用 `npm install -g @kayvan/markdown-tree-parser` 全域安裝 @kayvan/markdown-tree-parser

我現在將繼續手動分片程序。」

然後，僅在 markdownExploder 為 false 時才繼續執行以下手動方法。]]

### 安裝與使用

1. **全域安裝**：

   ```bash
   npm install -g @kayvan/markdown-tree-parser
   ```

2. **使用 explode 指令**：

   ```bash
   # 用於 PRD
   md-tree explode docs/prd.md docs/prd

   # 用於架構
   md-tree explode docs/architecture.md docs/architecture

   # 用於任何文件
   md-tree explode [source-document] [destination-folder]
   ```

3. **它的作用**：
   - 自動根據第二級章節分割文件
   - 建立適當命名的檔案
   - 適當地調整標題層級
   - 處理所有包含程式碼區塊和特殊 markdown 的邊界情況

如果使用者已安裝 @kayvan/markdown-tree-parser，請使用它並跳過以下手動程序。

---

## 手動方法 (如果 @kayvan/markdown-tree-parser 不可用或使用者指示使用手動方法)

### 任務說明

1. 識別文件和目標位置

- 決定要分片的文件 (使用者提供的路徑)
- 在 `docs/` 下建立一個與文件同名的新資料夾 (不含副檔名)
- 範例：`docs/prd.md` → 建立資料夾 `docs/prd/`

2. 解析並擷取章節

關鍵代理分片規則：

1. 讀取整個文件內容
2. 識別所有第二級章節 (## 標題)
3. 對於每個第二級章節：
   - 擷取章節標題和直到下一個第二級章節的所有內容
   - 包含所有子章節、程式碼區塊、圖表、清單、表格等。
   - 請特別注意：
     - 圍欄程式碼區塊 (```) - 確保您擷取完整的區塊，包括結尾的反引號，並考慮到可能誤導的第二級標題，這些標題實際上是圍欄區段範例的一部分
     - Mermaid 圖表 - 保留完整的圖表語法
     - 巢狀 markdown 元素
     - 可能在程式碼區塊內包含 ## 的多行內容

關鍵：使用了解 markdown 內容的適當解析。程式碼區塊內的 ## 不是章節標題。]]

### 3. 建立個別檔案

對於每個擷取的章節：

1. **產生檔名**：將章節標題轉換為小寫破折號命名法
   - 移除特殊字元
   - 將空格替換為破折號
   - 範例：「## 技術堆疊」→ `tech-stack.md`

2. **調整標題層級**：
   - 第二級標題在分片後的新文件中成為第一級 (# 而非 ##)
   - 所有子章節層級減 1：

   ```txt
     - ### → ##
     - #### → ###
     - ##### → ####
     - 等等。
   ```

3. **寫入內容**：將調整後的內容儲存到新檔案

### 4. 建立索引檔案

在分片後的資料夾中建立一個 `index.md` 檔案，其中：

1. 包含原始的第一級標題和第一個第二級章節之前的任何內容
2. 列出所有分片後的檔案及其連結：

```markdown
# 原始文件標題

[任何原始介紹內容]

## 章節

- [章節名稱 1](./section-name-1.md)
- [章節名稱 2](./section-name-2.md)
- [章節名稱 3](./section-name-3.md)
  ...
```

### 5. 保留特殊內容

1. **程式碼區塊**：必須擷取完整的區塊，包括：

   ```language
   內容
   ```

2. **Mermaid 圖表**：保留完整的語法：

   ```mermaid
   graph TD
   ...
   ```

3. **表格**：維持適當的 markdown 表格格式

4. **清單**：保留縮排和巢狀

5. **行內程式碼**：保留反引號

6. **連結和參考**：保持所有 markdown 連結完整

7. **範本標記**：如果文件包含 {{placeholders}}，請完全保留

### 6. 驗證

分片後：

1. 驗證所有章節都已擷取
2. 檢查沒有內容遺失
3. 確保標題層級已正確調整
4. 確認所有檔案都已成功建立

### 7. 報告結果

提供摘要：

```text
文件分片成功：
- 來源：[原始文件路徑]
-目的地：docs/[folder-name]/
- 建立的檔案：[計數]
- 章節：
  - section-name-1.md：「章節標題 1」
  - section-name-2.md：「章節標題 2」
  ...
```

## 重要注意事項

- 切勿修改實際內容，僅調整標題層級
- 保留所有格式，包括重要的空白字元
- 處理邊界情況，例如包含 ## 符號的程式碼區塊的章節
- 確保分片是可逆的 (可以從分片重建原始文件)