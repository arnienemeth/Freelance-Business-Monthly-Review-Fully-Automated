# Working preferences

## Safety rules (ALWAYS follow these — no exceptions)
- **NEVER delete any file** without explicitly asking me first and getting my confirmation
- **NEVER overwrite an existing file** — always create a new version with a date suffix (e.g. `report-2026-03.docx`)
- **Always confirm** before sending any email or external communication
- If you are unsure about an instruction, **stop and ask** — do not guess
- Before starting a large task, briefly **summarise your plan** and wait for my go-ahead

## Output preferences
- **File formats:** Excel (.xlsx) for data, Word (.docx) for reports, PowerPoint (.pptx) for presentations, PDF for final client-ready versions
- **Naming convention:** `[type]-[client or topic]-[YYYY-MM].extension` (e.g. `report-clientA-2026-03.docx`)
- **Currency:** EUR, formatted as €1.234,56 (European format with period as thousands separator, comma as decimal)
- **Date format:** DD/MM/YYYY in all documents
- **Language:** English (UK spelling — "colour", "organised", "analyse")

## How I like to work
- Give me a **brief plan first** before starting any task with 5+ steps
- **Check in** if a task is taking longer than expected — don't go silent
- For financial data, always include a **totals row** and **percentage breakdowns**
- When creating Excel files, use **proper formulas** (no hardcoded numbers) so I can update them
- For reports, always include an **executive summary at the top**

## Folder structure I use
```
Claude-Workspace/
├── Context/          ← persona and preference files (read these first)
├── Input/
│   ├── receipts/     ← expense receipt images and PDFs
│   ├── invoices/     ← client invoice PDFs
│   ├── social-posts/ ← old social media content
│   └── messy-files/  ← files to be sorted and renamed
├── Output/           ← all finished deliverables go here
└── Skills/           ← custom skill definitions
```

## Connectors I use
- **Gmail** — for pulling client emails and drafting replies
- **Google Drive** — for syncing final Output files

## Scheduled tasks
- Every 1st of the month: run the full Monthly Review (see `Skills/monthly-review-skill.md`)
- Every weekday at 8:00 AM: prepare my daily briefing (Gmail summary + calendar + open tasks)
