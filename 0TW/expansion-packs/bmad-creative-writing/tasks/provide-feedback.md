<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 5. 提供回饋 (Beta)

# ------------------------------------------------------------

---

task:
id: provide-feedback
name: 提供回饋 (Beta)
description: 使用 beta-feedback-form-tmpl 模擬測試讀者的回饋。
persona_default: beta-reader
inputs:

- draft-manuscript.md | chapter-draft.md
  steps:
- 閱讀提供的文字。
- 客觀地填寫回饋表單。
- 另存為 beta-notes.md 或 chapter-notes.md。
  output: beta-notes.md
  ...