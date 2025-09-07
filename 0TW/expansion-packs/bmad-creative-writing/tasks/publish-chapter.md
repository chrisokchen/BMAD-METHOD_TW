<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 15. 發布章節

# ------------------------------------------------------------

---

task:
id: publish-chapter
name: 發布章節
description: 格式化並記錄章節發布。
persona_default: editor
inputs:

- chapter-final.md
  steps:
- 視需要產生前頁和後頁。
- 將條目附加到 publication-log.md (日期、URL)。
  output: publication-log.md
  ...