<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 14. 最終潤飾

# ------------------------------------------------------------

---

task:
id: final-polish
name: 最終潤飾
description: 為風格、清晰度和文法進行逐行編輯。
persona_default: editor
inputs:

- chapter-dialog.md | polished-manuscript.md
  steps:
- 修正文法並精簡文句。
- 確保語氣一致。
  output: chapter-final.md | final-manuscript.md
  ...