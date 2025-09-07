<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# tasks/assemble-kdp-package.md

# ------------------------------------------------------------

---

task:
id: assemble-kdp-package
name: 組裝 KDP 封面套件
description: 編譯最終說明、資產清單和合規性檢查清單，以上傳至 Amazon KDP。
persona_default: cover-designer
inputs:

- cover-brief.md
- cover-prompts.md
  steps:
- 使用裁切尺寸和頁數計算完整封面尺寸 (封面、書脊、封底)。
- 列出必要的出血和邊界值。
- 提供標示區域的版面配置圖 (ASCII 或 Mermaid)。
- 插入 ISBN 預留位置或使用者提供的條碼位置。
- 填寫封底內容區段 (簡介、評論、作者簡介)。
- 匯出合併的 PDF 說明 (design-package.md)，其中包含最終 JPEG/PNG 的連結預留位置。
- 執行 kdp-cover-ready-checklist；標示任何未滿足的項目。
  output: design-package.md
  ...