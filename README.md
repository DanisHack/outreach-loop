# outreach-loop

A Claude Code skill that drafts cold outreach and follow-ups, surfaces who's gone cold, and creates Gmail drafts. Never sends.

You give it a list of prospects and what you do. It checks your sent mail, classifies each person (new / active / gone cold), drafts messages in a voice that earns replies, and drops everything into Gmail as drafts. You review, edit, send.

---

## Install

1. Clone this repo (or download it) somewhere on your machine:

```
git clone https://github.com/DanisHack/outreach-loop.git
```

2. Add the skill to your Claude Code project. In your project's `.claude/settings.json` (or your user-level settings), add the path to SKILL.md:

```json
{
  "skills": [
    "/path/to/outreach-loop/SKILL.md"
  ]
}
```

Or, if you prefer, copy `SKILL.md` directly into your project's `.claude/skills/` directory.

3. Connect Gmail in Claude settings — the skill won't work without it.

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

Open `SKILL.md` and find the placeholder:

```
<!-- ========================================================
   FOUNDER: YOUR REAL TECHNIQUE GOES HERE.
   ...
   ======================================================== -->
```

Replace it with the one move that makes your outreach land. The rest of the template — the opening, the problem, the offer, the ask — is scaffolding. This section is the engine.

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

Saw you're hiring 6 engineers off the back of your Series A. The LinkedIn
post about onboarding speed caught my eye — that gap between "signed offer"
and "shipping code" gets expensive fast when you're scaling the team that
quickly.

I build async onboarding flows for engineering teams. Most of my customers
cut time-to-first-commit from 4 weeks to under 7 days.

[YOUR TECHNIQUE HERE — see SKILL.md]

Would a 15-minute call this week make sense to see if this fits?

[Your name]
```

<!-- ==========================================================
FOUNDER: REPLACE THIS SECTION WITH YOUR REAL BEFORE/AFTER.

Show the actual draft your skill produced for a real prospect,
then the version you edited before sending. This proves the
skill works and shows your voice layered on top of it.

Before: [the raw draft the skill created]
After:  [the version you actually sent]
========================================================== -->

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
