# outreach-loop

A Claude Code skill that drafts cold outreach and follow-ups, surfaces who's gone cold, and creates Gmail drafts. Never sends.

You give it a list of prospects and what you do. It checks your sent mail, classifies each person (new / active / gone cold), drafts messages in a voice that earns replies, and drops everything into Gmail as drafts. You review, edit, send.

---

## Install

1. Clone this repo into your project:

```
cd your-project
git clone https://github.com/DanisHack/outreach-loop.git
```

2. Copy the skill and its examples into your project's `.claude/skills/` directory:

```
mkdir -p .claude/skills
cp outreach-loop/SKILL.md .claude/skills/outreach-loop.md
cp -r outreach-loop/examples .claude/skills/examples
```

Claude Code automatically reads skill files from `.claude/skills/`. No config changes needed.

3. Connect Gmail — the skill won't work without it (see below).

---

## Connect Gmail

The skill uses Gmail through Claude's MCP connector to read your sent mail and create drafts.

1. Go to **Claude settings** (claude.ai or Claude Code settings).
2. Under **Connected apps**, connect **Gmail**.
3. Grant read and draft permissions when prompted.

If Gmail isn't connected when you run the skill, it will tell you and stop. No workarounds, no fallbacks.

---

## Run

In Claude Code, provide your prospects and your offer. The skill activates on phrases like:

- "outreach loop"
- "draft outreach"
- "who needs a follow-up"

### Minimum input

```
Draft outreach for:

Prospects:
- Sarah Chen, sarah@acmerobotics.com, Acme Robotics — just raised $12M Series A, hiring 6 engineers, posted about struggling to onboard fast enough

My offer: I build async onboarding flows for engineering teams that cut time-to-first-commit from 4 weeks to under 7 days.
```

### What it does

1. Checks your Gmail sent folder for each prospect's email.
2. Classifies: **New** (never contacted), **Cold** (contacted but past 7 days with no reply), **Active** (recently contacted or they replied).
3. Drafts cold outreach for new prospects and follow-up nudges for cold ones.
4. Creates all messages as Gmail drafts — nothing is sent.
5. Outputs a summary: who got drafted, who's cold, who's fine.

### Options

- **Follow-up threshold:** Default is 7 calendar days. Override with: "Use a 14-day follow-up window."
- **Multiple prospects:** Pass as many as you want. The skill handles them in batch.

---

## Before you use it: add your technique

Open the skill file (`.claude/skills/outreach-loop.md` if you followed the install above, or `SKILL.md` in this repo) and find step 3, item 4 — the blockquote starting with:

```
> FOUNDER: REPLACE THIS BLOCK WITH YOUR REAL TECHNIQUE.
```

Replace the entire blockquote with a direct instruction to Claude describing the one move that makes your outreach land. Write it the way you'd tell a smart assistant: "Always include X" or "Frame the ask as Y." The rest of the template — opening, problem, offer, ask — is scaffolding. This section is the engine.

Until you fill it in, drafts will work but will be missing the thing that makes them yours.

---

## Worked example

### Input

```
Draft outreach for:

Prospects:
- Sarah Chen, sarah@acmerobotics.com, Acme Robotics — just raised $12M Series A, hiring 6 engineers, posted about onboarding struggles

My offer: I build async onboarding flows for engineering teams. Most customers cut time-to-first-commit from 4 weeks to under 7 days.
```

### Output (the briefing)

```
1 new draft created.
0 follow-ups needed.
0 contacts active.

New outreach drafted:
- Sarah Chen at Acme Robotics — hiring 6 engineers, onboarding struggles. Draft created.

All drafts are in Gmail. Review and send when ready. Nothing was sent.
```

### The draft it creates

**Subject:** onboarding bottleneck — quick thought

```
Sarah —

Saw you're hiring 6 engineers off the back of your Series A. That gap
between "signed offer" and "shipping code" gets expensive fast when
you're scaling that quickly — your LinkedIn post about onboarding speed
is what made me write.

I build async onboarding flows for engineering teams. Most of my
customers cut time-to-first-commit from 4 weeks to under 7 days.

[YOUR TECHNIQUE — see SKILL.md step 3, item 4]

Worth a 15-minute call this week?

[Your name]
```

### Your real before/after (replace this)

> **FOUNDER:** Replace this section with a real example. Show the draft the
> skill produced for an actual prospect, then the version you edited and sent.
> This proves the skill works and shows your voice on top of it.
>
> **Before:** [paste the raw draft the skill created]
>
> **After:** [paste the version you actually sent]
>
> Delete this blockquote when you add yours.

---

## What this does NOT do

Be clear about what you're getting:

- **No memory between runs.** Each invocation starts fresh. It doesn't know what it drafted last time, what you sent, or what happened after. You provide the prospect list, it works that list, then it's done.
- **No sending.** It creates Gmail drafts. It never sends anything. You review every draft, edit it, and hit send yourself.
- **No scheduling.** It doesn't queue follow-ups for next Tuesday. It doesn't set reminders. It runs when you invoke it.
- **No CRM sync.** It doesn't write to Salesforce, HubSpot, a spreadsheet, or a database. The contact history it reads comes from your Gmail sent folder, live, each time.
- **No automation.** It doesn't run on a timer, watch your inbox, or trigger itself. You run it when you want outreach drafted.
- **No awareness of other tools.** It doesn't know what your inbox-triage saw, what your morning-brief surfaced, or what any other skill did. It reads your Gmail sent folder directly and that's its only source of truth.

### The gap this leaves open

This skill does one thing well: draft good outreach and surface who needs attention, right now, from a list you give it.

What it doesn't do is everything around that — remembering that you drafted Sarah on Monday, checking Thursday whether she replied, nudging you Friday to follow up, tracking the whole pipeline across weeks. That's orchestration: sequencing, memory that persists across sessions, running unprompted. Orchestration is a system, not a single skill. This is the single skill.

The gap between "I drafted good outreach once" and "outreach runs without me" is real. This tool sits on one side of it. Building the bridge is a different problem.

---

## File structure

```
outreach-loop/
  SKILL.md          — The skill definition. Claude follows these instructions.
  README.md         — This file.
  TODO.md           — Build checklist (internal).
  examples/
    drafts.md       — Good/bad draft examples for calibration.
    tracking.md     — Contact classification example.
    surfacing.md    — Full output example with error cases.
```
