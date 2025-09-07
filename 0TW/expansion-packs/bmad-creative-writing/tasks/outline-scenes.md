<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 11. 場景大綱

# ------------------------------------------------------------

---

task:
id: outline-scenes
name: 場景大綱
description: 將場景清單分組為具有幕結構的章節。
persona_default: plot-architect
inputs:

- scene-list.md
  steps:
- 將場景分配給章節。
- 產生 snowflake-outline.md，每章都有標題。
  output: snowflake-outline.md
  ...