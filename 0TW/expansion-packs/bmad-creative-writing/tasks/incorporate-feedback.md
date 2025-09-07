<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 6. 納入回饋

# ------------------------------------------------------------

---

task:
id: incorporate-feedback
name: 納入回饋
description: 將測試讀者的回饋合併到手稿中；接受、拒絕或修改。
persona_default: editor
inputs:

- draft-manuscript.md
- beta-notes.md
  steps:
- 總結可行的變更。
- 內嵌套用修訂。
- 標示已解決的評論。
  output: polished-manuscript.md
  ...