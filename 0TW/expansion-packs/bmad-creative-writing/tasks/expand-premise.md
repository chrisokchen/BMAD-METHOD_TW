<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 7. 擴展前提 (雪花法步驟 2)

# ------------------------------------------------------------

---

task:
id: expand-premise
name: 擴展前提
description: 將一個句子的想法變成一個段落的摘要。
persona_default: plot-architect
inputs:

- premise.txt
  steps:
- 要求確認類型。
- 草擬一段約 5 個句子的段落，涵蓋主角、衝突、利害關係。
  output: premise-paragraph.md
  ...