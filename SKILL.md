# outreach-loop

Draft cold outreach and follow-ups. Surface who's gone cold. Create Gmail drafts — never send.

This skill includes calibration examples in the `examples/` directory next to this file:
- `examples/drafts.md` — good/bad draft reference (read before drafting)
- `examples/tracking.md` — contact classification reference
- `examples/surfacing.md` — expected output format and error handling

---

## Triggers

Activate this skill when the user says any of:
- "outreach loop"
- "draft outreach"
- "who needs a follow-up"
- "run outreach for [prospects]"
- "cold outreach to [person/company]"

Or when the user provides a list of prospects and asks for outreach drafts or follow-up tracking.

---

## Inputs

The user provides:

1. **Prospects** — one or more, each with:
   - Name (required)
   - Email (required)
   - Company (required)
   - Context — why reach out now (e.g. "just raised Series A", "posted about scaling issues", "spoke at Config last week"). The more specific, the better the draft.

2. **The offer** — what the founder does, in one or two plain sentences. Not a pitch deck — just what they build and for whom.

3. **Follow-up threshold** (optional) — how many days of silence counts as "gone cold." Default: 5 business days (7 calendar days).

If any required input is missing, ask for it. Do not guess email addresses.

---

## Steps — follow in order

### Step 0: Check Gmail MCP

Before doing anything, confirm Gmail access works. Check whether the Gmail MCP tools (`search_threads`, `create_draft`) are available in your current tool set.

- **If the tools don't exist** (not in your tool list at all): Gmail MCP is not connected. Stop and output:
  "Gmail is not connected. Connect it in Claude settings (claude.ai → Settings → Connected apps → Gmail), then run this again."
  Then exit. Do not attempt workarounds.

- **If the tools exist**, run a quick `search_threads` query (e.g., `in:sent newer_than:1d`, page size 1) to verify the connection is live. If this call fails with an auth or permission error, stop and output:
  "Gmail connection failed — likely a permissions issue. Reconnect Gmail in Claude settings and make sure read and draft access are granted."
  Then exit.

Only proceed to Step 1 after a successful Gmail check.

### Step 1: Gather inputs

Collect prospects, the offer, and the optional follow-up threshold from the user. If the user gave everything upfront, confirm the list back to them before proceeding.

### Step 2: Check contact history

For each prospect email, search sent mail using the Gmail MCP `search_threads` tool:
- Query: `to:{email} in:sent`
- Extract from the most recent sent message:
  - Date sent
  - Subject line and snippet
  - Message ID (needed for `replyToMessageId` when drafting follow-ups)

If `search_threads` returns multiple threads for the same recipient, use the thread containing the most recent sent message.

Classify each prospect:
- **New** — no sent mail found. Needs a cold outreach draft.
- **Active** — sent mail exists and the most recent is within the follow-up threshold. No action needed right now.
- **Cold** — sent mail exists but the most recent is older than the follow-up threshold. Needs a follow-up nudge.

Also check for replies: if the prospect replied after your last sent message (check the thread for inbound messages), classify as **Active** regardless of the date — they responded, the ball is in your court. Note this in the output.

### Step 3: Draft messages

Before drafting, read `examples/drafts.md` in this skill's directory. It shows what a good draft looks like and what a bad one looks like. Use it to calibrate tone and structure. Do not copy the examples — they're a reference, not a template.

For each prospect that needs action (New or Cold), draft a message.

#### Cold outreach (New prospects)

Write a short email — 4 to 6 sentences max. Structure:

1. **Opening line** — reference the specific context the user provided. Name something real: their recent funding round, a talk they gave, a post they wrote, a product they shipped. Never open with "I hope this finds you well" or any variant.

2. **The problem** — one sentence naming a specific problem the prospect likely has, given their context. Be concrete.

3. **The offer** — one sentence: what the founder builds, how it connects to that problem. No jargon, no superlatives.

4. **Your technique** — this is the most important part of the outreach.

   > **FOUNDER: REPLACE THIS BLOCK WITH YOUR REAL TECHNIQUE.**
   >
   > The one rule, angle, or move that makes YOUR outreach land
   > instead of getting ignored. Everything above is scaffolding.
   > This section is the engine.
   >
   > Examples of what might go here:
   > - A specific framing technique you've tested
   > - The exact kind of proof/artifact you attach
   > - A pattern for the "reason I'm writing NOW" line
   > - The social proof move that works in your space
   >
   > Write it as a direct instruction to Claude, e.g.:
   > "Include a one-line personal observation about their product
   > that shows I actually used it. Not flattery — a specific
   > detail only a real user would notice."
   >
   > Delete this entire blockquote and replace it with yours.

5. **One ask** — a single, low-friction next step. "Worth a 15-min call this week?" or "Can I send a 2-min demo?" Never ask for multiple things.

**Subject line:** Short. Specific to them. No clickbait. Reference the context. Example: "re: your Config talk — quick question" not "Exciting Opportunity!!!"

#### Follow-up (Cold prospects)

Write a shorter email — 2 to 3 sentences. Structure:

1. Reference the previous outreach briefly ("I reached out [X days] ago about [topic]").
2. Add one new piece of value or context — a relevant insight, a result from another customer, a new angle. Do not just say "bumping this" or "circling back."
3. Re-state the one ask.

**Subject line:** Reply to the original thread if possible. If composing fresh, keep it short and reference the prior note.

#### Voice rules for all drafts

- Write like a competent person, not a marketer. No filler. No "I'd love to" or "I believe" or "leverage" or "synergy." No pleasantries — no "Congrats on the round," no "Love what you're building." Reference their context as setup for the problem, not as flattery.
- Specific beats generic. "You shipped 3 integrations last quarter" beats "Your company is growing fast."
- Short sentences. No compound-complex structures.
- First person, conversational, direct. The reader should feel like a real person wrote this in 2 minutes, not that a tool generated it.
- No emoji. No exclamation marks except in the rarest case where genuine enthusiasm is warranted.
- No "just following up" — add value or don't send.

### Step 4: Create Gmail drafts

For each drafted message, use the Gmail MCP `create_draft` tool:
- Set `to` to the prospect's email.
- Set `subject` to the drafted subject line.
- Set `body` to the drafted message body.

If creating a follow-up and you have a thread ID from the sent mail search, use `replyToMessageId` to thread it with the original conversation.

Do NOT send. Only draft.

### Step 5: Output the briefing

Present the results in the chief-of-staff voice (see Output Voice below). Group by action:

```
[number] new drafts created.
[number] follow-ups drafted (contacts gone cold).
[number] contacts still active — no action needed.
```

Then list specifics under each group:

**New outreach drafted:**
- [Name] at [Company] — [one-line context]. Draft created.

**Follow-up drafted (cold since [date]):**
- [Name] at [Company] — last contacted [date], [days] days ago. Follow-up draft created.

**Active — no action:**
- [Name] at [Company] — last contacted [date]. Within window.

**Replied — ball is in your court:**
- [Name] at [Company] — they replied [date]. You need to respond, not follow up.

If the "replied" group has entries, surface it first — these are the highest-priority items.

End with: "All drafts are in Gmail. Review and send when ready. Nothing was sent."

---

## Output voice

The tool's own output — the briefing, the status list, any commentary — reads like a chief of staff briefing the founder:

- Calm, direct, decision-first.
- Lead with what needs doing, then the details.
- No padding, no pleasantries, no emoji, no "Great news!" or "Here's what I found!"
- State facts. "Three people need a follow-up. Two have gone cold since last week." Then the specifics.
- If something is wrong (missing emails, Gmail errors), say so plainly and say what to do about it.

---

## Boundaries

This skill operates within a single invocation. It does not:
- Remember anything from previous runs.
- Send emails — it only creates drafts.
- Schedule follow-ups for later.
- Sync with any CRM or external system.
- Run automatically or on a timer.

Each run is self-contained. The user provides the prospect list, the skill drafts and surfaces, then stops.
