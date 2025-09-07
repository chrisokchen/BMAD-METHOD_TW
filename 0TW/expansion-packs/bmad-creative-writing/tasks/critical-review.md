<!-- 由 BMAD™ Core 提供支援 -->

# ------------------------------------------------------------

# 批判性審查任務

# ------------------------------------------------------------

---

task:
id: critical-review
name: 批判性審查
description: 使用 critic-review-tmpl 和評分標準檢查清單進行全面的專業評論。
persona_default: book-critic
inputs:

- 手稿檔案 (例如 draft-manuscript.md 或章節檔案)
  steps:
- 如果未提供讀者群/類型，請提示使用者提供詳細資訊。
- 閱讀手稿 (或摘錄) 以獲得整體理解。
- 使用類別評分和評論填寫 **critic-review-tmpl**。
- 執行 **checklists/critic-rubric-checklist** 以發現遺漏；如果任何方塊未勾選，則修改輸出。
- 向使用者呈現最終審查。
  output: critic-review.md
  ...