<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 12. 選擇下一個故事線 (連載)

# ------------------------------------------------------------

---

task:
id: select-next-arc
name: 選擇下一個故事線
description: 為連載出版選擇下一個 2-4 章的故事線。
persona_default: plot-architect
inputs:

- 回顧資料 (retro.md) | snowflake-outline.md
  steps:
- 分析讀者回饋。
- 使用即將到來的節拍更新 release-plan.md。
  output: release-plan.md
  ...