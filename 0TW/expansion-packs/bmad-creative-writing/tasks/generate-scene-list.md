<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 10. 產生場景清單

# ------------------------------------------------------------

---

task:
id: generate-scene-list
name: 產生場景清單
description: 將劇情大綱分解為編號的場景清單。
persona_default: plot-architect
inputs:

- synopsis.md | story-outline.md
  steps:
- 識別關鍵節拍。
- 填寫 scene-list-tmpl 表格。
  output: scene-list.md
  ...