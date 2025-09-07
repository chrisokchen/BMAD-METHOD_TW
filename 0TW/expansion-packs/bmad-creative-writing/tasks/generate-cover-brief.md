<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# tasks/generate-cover-brief.md

# ------------------------------------------------------------

---

task:
id: generate-cover-brief
name: 產生封面簡報
description: 互動式問卷，擷取封面的所有創意和技術參數。
persona_default: cover-designer
steps:

- 詢問書名、副標題、作者姓名、系列資訊。
- 詢問類型、目標讀者、可比較書名。
- 詢問裁切尺寸 (例如 6"x9")、頁數、紙張顏色。
- 詢問情緒關鍵字、主要圖像、調色盤。
- 詢問封底應出現的內容 (簡介、評論、作者簡介、ISBN 位置)。
- 使用收集到的資訊填寫 cover-design-brief-tmpl。
  output: cover-brief.md
  ...