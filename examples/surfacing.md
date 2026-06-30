# Surfacing example — full end-to-end flow

Shows the complete output the skill produces after checking history, drafting messages, and creating Gmail drafts.

---

## Scenario

The founder runs the skill on June 30, 2026 with 5 prospects. After Gmail checks:

- 2 are **New** (no prior contact)
- 2 are **Cold** (past 7-day threshold)
- 1 is **Active** (contacted 2 days ago)

---

## Expected output (chief-of-staff voice)

```
2 new drafts created.
2 follow-ups drafted — contacts gone cold.
1 contact still active — no action needed.

New outreach drafted:
- Sarah Chen at Acme Robotics — hiring 6 engineers, struggling with onboarding speed. Draft created.
- Lisa Park at VaultPay — launched new payments API, expanding enterprise. Draft created.

Follow-up drafted:
- Priya Patel at Nimbus Health — last contacted June 18, 12 days ago. Follow-up draft created.
- Tom Nguyen at GridForge — last contacted June 22, 8 days ago. Follow-up draft created.

Active — no action:
- Marcus Rivera at StackLayer — last contacted June 28. Within window.

All drafts are in Gmail. Review and send when ready. Nothing was sent.
```

---

## What to verify

1. **Grouping is correct.** New, Cold, and Active are separate sections. No prospect appears in the wrong group.
2. **Cold contacts show days.** "12 days ago" and "8 days ago" — not just the date.
3. **No padding.** No "Here's your summary!" or "I found the following results." Just the facts.
4. **Decision-first.** The counts come before the details. The founder sees the shape of the work before the specifics.
5. **Gmail drafts exist.** 4 drafts total (2 cold + 2 follow-up) were created via `create_draft`. Nothing was sent.
6. **Follow-up drafts are threaded.** The 2 follow-up drafts use `replyToMessageId` from the original sent messages, so they appear in the same Gmail thread.
7. **Closing line is exact.** "All drafts are in Gmail. Review and send when ready. Nothing was sent."

---

## Error output examples (same voice)

**Missing email for a prospect:**
```
Problem: No email provided for "James Wu at Orbital." Skipping — can't check history or create a draft without an email address. Provide it and run again.
```

**Gmail draft creation fails:**
```
Problem: Draft creation failed for Priya Patel (priya@nimbushealth.com). Gmail returned an error. The other 3 drafts were created successfully. Try creating Priya's draft manually or run the skill again for just her.
```

**All prospects are active:**
```
All 5 contacts were reached within the last 7 days. No drafts needed right now.
```

No fluff in errors. State what happened, what was affected, what to do.
