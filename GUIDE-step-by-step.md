# Cowork Demo Project — Step-by-Step Guide

## Before you start: safety checklist
- [ ] Back up your Claude-Workspace folder to a safe location
- [ ] Set Global Instruction in Cowork: "Never delete files without asking me first. Always confirm before overwriting."
- [ ] Set Folder Instruction for Claude-Workspace: "Always read Context/ files first before starting any task."
- [ ] Give Cowork access ONLY to the Claude-Workspace folder — nothing else

---

## STEP 1 — Set up the workspace (5 min)
**What you're demonstrating:** Sandboxed folder access, global & folder instructions

**What to do:**
1. Open Claude Desktop → click "Cowork" tab
2. Click "Choose folder" → select your Claude-Workspace folder
3. Go to Settings → Global Instructions, paste:
   > "Never delete any file without my explicit confirmation. Always create new versions with date suffixes rather than overwriting. Always read the Context/ subfolder files before starting any task in this workspace."
4. Set a Folder Instruction for Claude-Workspace:
   > "This is my freelance business workspace. My context files are in Context/. Always start by reading about-me.md, brand-voice.md, and working-preferencies.md."
5. Connect Gmail and Google Drive connectors (Settings → Connectors)

**Cowork features shown:** ✓ Sandboxed folder, ✓ Global instructions, ✓ Folder instructions, ✓ Connectors

---

## STEP 2 — File sorting task (10 min)
**What you're demonstrating:** Autonomous file organisation, parallel sub-agents, deletion protection

**What to do:**
1. Switch to Cowork tab and type:
   > "Sort and rename all the files described in Input/messy-files/FILES-TO-SORT.md into the correct subfolders. Follow the naming convention in my working preferences. Flag duplicates before doing anything with them — do not delete anything without asking me first."
2. Watch Claude plan the task and sort the files
3. When it flags duplicates, respond to each one manually

**Cowork features shown:** ✓ Local file access, ✓ Multi-step autonomous task, ✓ Deletion protection prompts, ✓ Sub-task coordination

---

## STEP 3 — Receipts to Excel (10 min)
**What you're demonstrating:** Skills (xlsx), reading real data files, formulas

**What to do:**
1. In Cowork, type:
   > "Read all the receipt files in Input/receipts/ and create an Excel expense tracker in Output/. Include columns for date, vendor, description, amount, and category. Add a totals row and a summary section with spending by category. Use proper formulas — no hardcoded values."
2. Let Cowork run
3. Open the output file to verify formulas work

**Cowork features shown:** ✓ Skills (xlsx), ✓ File reading + creation, ✓ Formula generation

---

## STEP 4 — Run the monthly review (15 min)
**What you're demonstrating:** Custom skill, sub-agent coordination, all output skills, connectors

**What to do:**
1. In Cowork, type:
   > "Run the monthly-review skill from Skills/monthly-review-skill.md for January 2026. Use the data in Input/receipts/ and Input/invoices/. Also check Gmail for any client emails from January. Save all outputs to Output/ and sync to Google Drive."
2. Confirm the plan when Claude presents it
3. Watch the parallel workstreams run (financials + Gmail at the same time)
4. Review all 4 output files

**Cowork features shown:** ✓ Custom skill execution, ✓ Parallel sub-agents, ✓ Skills (xlsx + docx + pptx), ✓ Gmail connector, ✓ Google Drive sync

---

## STEP 5 — Content calendar (10 min)
**What you're demonstrating:** Skills (xlsx), brand voice from context files, creative output

**What to do:**
1. In Cowork, type:
   > "Run the content-calendar skill from Skills/content-calendar-skill.md for April 2026. Use my past posts from Input/social-posts/past-posts.md and match my brand voice."
2. Review the calendar and the 4 written posts
3. Check that the tone matches your brand-voice.md

**Cowork features shown:** ✓ Custom skill, ✓ Context file usage (brand voice), ✓ Skills (xlsx), ✓ Creative generation

---

## STEP 6 — Create a custom skill with /skill creator (10 min)
**What you're demonstrating:** /skill creator command, deep personalisation

**What to do:**
1. In Cowork, type:
   > "/skill creator"
2. When prompted, describe the skill:
   > "I want a skill called 'client-report' that takes a client name as input, reads their invoice data from Input/invoices/, pulls their recent emails from Gmail, and creates a one-page PDF summary of: work done this month, invoice status, and next steps. Output to Output/client-reports/."
3. Cowork builds the skill definition
4. Save it to Skills/client-report-skill.md
5. Run it immediately for one client: "Run client-report for Client A"

**Cowork features shown:** ✓ /skill creator command, ✓ Custom skill saved + executed, ✓ Gmail connector, ✓ Skills (pdf)

---

## STEP 7 — Set up a scheduled task (5 min)
**What you're demonstrating:** Scheduled tasks, full automation

**What to do:**
1. In Cowork, type:
   > "Set up a scheduled task: every weekday at 8:00 AM, prepare my daily briefing. It should: (1) summarise any unread emails from clients in Gmail, (2) list my tasks for today, (3) flag any overdue invoices from Input/invoices/. Save the briefing as Output/daily-briefing-[YYYY-MM-DD].txt"
2. Confirm the schedule
3. Check that it appears in your scheduled tasks list

**Cowork features shown:** ✓ Scheduled tasks, ✓ Gmail connector, ✓ Automated recurring workflow

---

## Summary: Cowork features demonstrated

| Feature | Step |
|---|---|
| Sandboxed folder access | Step 1 |
| Global instructions | Step 1 |
| Folder instructions | Step 1 |
| Connectors (Gmail, Drive) | Step 1, 4, 7 |
| File organisation / renaming | Step 2 |
| Deletion protection | Step 2 |
| Parallel sub-agents | Step 2, 4 |
| Skills — xlsx | Step 3, 4, 5 |
| Skills — docx | Step 4 |
| Skills — pptx | Step 4 |
| Skills — pdf | Step 6 |
| Context files (persona) | Step 4, 5 |
| Custom skill execution | Step 4, 5 |
| /skill creator command | Step 6 |
| Scheduled tasks | Step 7 |
| Long-running autonomous tasks | Step 4 |

All main Cowork capabilities: ✓ covered
