<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# tasks/generate-cover-prompts.md

# ------------------------------------------------------------

---

task:
id: generate-cover-prompts
name: 產生封面提示
description: 為封面藝術作品產生 AI 圖像產生器提示，並提供字體排印指南。
persona_default: cover-designer
inputs:

- cover-brief.md
  steps:
- 從簡報中擷取情緒、類型、圖像。
- 草擬 3-5 個替代的穩定擴散 / DALL·E 提示 (包含風格、鏡頭、顏色關鍵字)。
- 指定安全的負面提示。
- 提供符合類型的字體配對建議 (Google Fonts)。
- 將提示和字體排印指南輸出至 cover-prompts.md。
  output: cover-prompts.md
  ...