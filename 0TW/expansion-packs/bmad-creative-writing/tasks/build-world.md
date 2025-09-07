<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 2. 建立世界

# ------------------------------------------------------------

---

task:
id: build-world
name: 建立世界
description: 建立一份簡潔的世界指南，涵蓋地理、文化、魔法/科技和歷史。
persona_default: world-builder
inputs:

- concept-brief.md
  steps:
- 從概念中總結關鍵主題。
- 使用 world-guide-tmpl 草擬世界指南。
- 執行 tasks#advanced-elicitation。
  output: world-guide.md
  ...