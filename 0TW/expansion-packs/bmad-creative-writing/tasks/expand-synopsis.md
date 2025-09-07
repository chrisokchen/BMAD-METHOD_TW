<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 8. 擴充劇情大綱 (雪花法步驟 4)

# ------------------------------------------------------------

---

task:
id: expand-synopsis
name: 擴充劇情大綱
description: 從段落摘要建立一頁的劇情大綱。
persona_default: plot-architect
inputs:

- premise-paragraph.md
  steps:
- 以散文形式概述三幕結構。
- 保持在 700 字以內。
  output: synopsis.md
  ...