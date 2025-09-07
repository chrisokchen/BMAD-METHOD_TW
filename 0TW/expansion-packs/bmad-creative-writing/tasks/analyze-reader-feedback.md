<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 16. 分析讀者回饋

# ------------------------------------------------------------

---

task:
id: analyze-reader-feedback
name: 分析讀者回饋
description: 總結讀者評論，找出趨勢，更新故事聖經。
persona_default: beta-reader
inputs:

- publication-log.md
  steps:
- 按主題將評論分組。
- 建議修正方向。
  output: retro.md
  ...