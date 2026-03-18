# Custom Skill: LinkedIn Content Calendar

## Skill name
`content-calendar`

## When to trigger
Run when I say "generate content calendar for [month]" or "create my LinkedIn plan".

## What this skill does
Reads my past social posts, learns my style, and generates a full month of LinkedIn content — ready to copy-paste.

---

## Step-by-step instructions for Cowork

### Step 1 — Read context and past posts
- Read `Context/about-me.md` (know who I am + my audience)
- Read `Context/brand-voice.md` (match my tone exactly)
- Read `Input/social-posts/past-posts.md` (learn from what worked)

### Step 2 — Analyse what worked
Identify:
- Top 3 performing post formats (by engagement)
- Topics that got the most comments
- Post length that performs best
- Tone/style patterns in high-engagement posts

### Step 3 — Generate 12 post ideas
Create 12 post concepts for the month (3 per week, Tue/Thu + bonus). For each:
- Topic + angle (what's the hook?)
- Format type (story, list, question, data, opinion)
- Estimated best posting day + time
- Relevant hashtags (max 5)

### Step 4 — Write 4 full posts
Write the 4 highest-potential posts in full, in my exact brand voice:
- Each post: max 250 words
- Format: punchy opening line, body with line breaks, clear CTA or closing thought
- Include hashtags at the end

### Step 5 — Build the Excel calendar
Create `Output/content-calendar-[YYYY-MM].xlsx` with:
- Column A: Date
- Column B: Day
- Column C: Post topic/hook
- Column D: Format type
- Column E: Status (Draft / To write / Scheduled / Posted)
- Column F: Notes
- Highlight posting days in blue, non-posting days in grey
- 4 fully written posts included in a "Written posts" sheet

---

## Output
- `Output/content-calendar-[YYYY-MM].xlsx` — full calendar
- `Output/posts-written-[YYYY-MM].txt` — the 4 full posts ready to copy-paste

## Notes
- Match my voice exactly — direct, first-person, no fluff
- Real numbers and specific examples always outperform vague advice
- Every post should end with a clear takeaway or question
