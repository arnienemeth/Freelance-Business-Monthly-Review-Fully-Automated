# Custom Skill: Monthly Business Review

## Skill name
`monthly-review`

## When to trigger
Run this skill on the 1st of each month, or when I say "run the monthly review".

## What this skill does
Automatically produces a complete monthly business health package using real data from the Input folder and connected services.

---

## Step-by-step instructions for Cowork

### Step 1 — Read context files
Before anything else, read:
- `Context/about-me.md`
- `Context/brand-voice.md`
- `Context/working-preferencies.md`

### Step 2 — Gather financial data (run in parallel with Step 3)
- Read all files in `Input/receipts/` — extract: date, vendor, amount, category
- Read all files in `Input/invoices/` — extract: invoice number, client, amount, due date, status
- Calculate:
  - Total income (invoiced vs actually received)
  - Total expenses by category
  - Net profit = income received − expenses
  - Outstanding payments (overdue invoices)
  - Profit margin %

### Step 3 — Gather communication data (run in parallel with Step 2)
- Check Gmail connector for emails from known clients in the past 30 days
- Identify: unanswered emails, follow-ups needed, positive feedback, concerns raised
- Summarise in 5–8 bullet points

### Step 4 — Build the Excel dashboard
Create `Output/financials-[YYYY-MM].xlsx` with:
- Sheet 1 "Summary": income, expenses, net profit, margin — with bar chart
- Sheet 2 "Income": all invoices with status, colour-coded (green=paid, red=overdue)
- Sheet 3 "Expenses": all receipts grouped by category, with pie chart
- Sheet 4 "Month vs Month": comparison with previous month if data exists
- Use proper Excel formulas throughout — no hardcoded values

### Step 5 — Build the Word report
Create `Output/report-[YYYY-MM].docx` with:
- Executive summary (5 bullet points max)
- Section 1: Income overview
- Section 2: Expense breakdown
- Section 3: Client communication highlights
- Section 4: Next steps and action items
- Apply brand voice from `Context/brand-voice.md`

### Step 6 — Build the PowerPoint presentation
Create `Output/presentation-[YYYY-MM].pptx` with:
- Slide 1: Title + month
- Slide 2: Key metrics at a glance (4 big numbers)
- Slide 3: Income chart
- Slide 4: Expenses chart
- Slide 5: Client highlights
- Slide 6: Next month goals

### Step 7 — Draft the monthly self-email
Create `Output/email-draft-[YYYY-MM].txt` — a summary email I can send to myself or a business partner with the highlights and the links to Output files.

### Step 8 — Sync to Google Drive
Upload all Output files from this month to Google Drive folder "Monthly Reviews/[YYYY-MM]/".

---

## Output checklist
Before finishing, confirm:
- [ ] financials-[YYYY-MM].xlsx created with 4 sheets and formulas
- [ ] report-[YYYY-MM].docx created with executive summary
- [ ] presentation-[YYYY-MM].pptx created with 6 slides
- [ ] email-draft-[YYYY-MM].txt created
- [ ] All files saved to Output/ folder
- [ ] Files synced to Google Drive
- [ ] No files deleted without confirmation

## Notes
- If any data is missing or ambiguous, stop and ask before proceeding
- Always confirm the plan before starting Steps 2–8
- Running time: expect 5–10 minutes for full execution
