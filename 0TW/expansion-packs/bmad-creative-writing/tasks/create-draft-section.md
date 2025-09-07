<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 4. 建立草稿區段 (章節)

# ------------------------------------------------------------

---

task:
id: create-draft-section
name: 建立草稿區段
description: 使用 chapter-draft-tmpl 草擬一個完整的章節或場景。
persona_default: editor
inputs:

- story-outline.md | snowflake-outline.md | scene-list.md | release-plan.md
  parameters:
  chapter_number: integer
  steps:
- 擷取章節的場景節拍。
- 使用範本預留位置草擬章節。
- 突顯對話區塊以供日後潤飾。
  output: chapter-{{chapter_number}}-draft.md
  ...