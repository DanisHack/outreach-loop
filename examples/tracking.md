# Contact-tracking example — classification reference

Shows how the skill classifies prospects after checking sent mail via Gmail MCP.

---

## Test set

Five prospects, checked on **June 30, 2026**. Follow-up threshold: **7 days** (default).

| # | Name | Email | Company |
|---|------|-------|---------|
| 1 | Sarah Chen | sarah@acmerobotics.com | Acme Robotics |
| 2 | Marcus Rivera | marcus@stacklayer.io | StackLayer |
| 3 | Priya Patel | priya@nimbushealth.com | Nimbus Health |
| 4 | Tom Nguyen | tom@gridforge.dev | GridForge |
| 5 | Lisa Park | lisa@vaultpay.com | VaultPay |

---

## Gmail MCP queries and results

For each prospect, the skill runs `search_threads` with `to:{email} in:sent`.

**1. Sarah Chen** — `to:sarah@acmerobotics.com in:sent`
- Result: No threads found.
- Classification: **New**

**2. Marcus Rivera** — `to:marcus@stacklayer.io in:sent`
- Result: 1 thread. Most recent sent message: June 28, 2026. Subject: "re: your infra scaling post."
- Days since contact: 2
- Classification: **Active** (2 days < 7-day threshold)

**3. Priya Patel** — `to:priya@nimbushealth.com in:sent`
- Result: 1 thread. Most recent sent message: June 18, 2026. Subject: "onboarding for clinical eng teams."
- Days since contact: 12
- Classification: **Cold** (12 days > 7-day threshold)

**4. Tom Nguyen** — `to:tom@gridforge.dev in:sent`
- Result: 2 threads. Most recent sent message: June 22, 2026. Subject: "quick follow-up — onboarding."
- Days since contact: 8
- Classification: **Cold** (8 days > 7-day threshold)

**5. Lisa Park** — `to:lisa@vaultpay.com in:sent`
- Result: No threads found.
- Classification: **New**

---

## Expected classification summary

```
2 new contacts — need cold outreach.
2 contacts gone cold — need follow-up.
1 contact still active — no action.
```

| Name | Status | Last contacted | Days ago | Action |
|------|--------|---------------|----------|--------|
| Sarah Chen | New | — | — | Draft cold outreach |
| Lisa Park | New | — | — | Draft cold outreach |
| Priya Patel | Cold | June 18 | 12 | Draft follow-up |
| Tom Nguyen | Cold | June 22 | 8 | Draft follow-up |
| Marcus Rivera | Active | June 28 | 2 | None |

---

## What to verify

- Every prospect email gets a `search_threads` query.
- Classification is correct: no false "New" for someone already contacted, no false "Active" for someone past threshold.
- The date extraction uses the most recent sent message, not the oldest.
- Multiple threads to the same person are handled (Tom has 2 threads — use the most recent).
