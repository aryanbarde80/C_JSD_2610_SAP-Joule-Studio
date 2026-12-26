# Practice tracker

Log practice here (copy the row per session). My own completed log rows will be added as I upload my preparation files — the empty table below is the starting point, not a claim that I have done zero practice; the details live in my personal files until I publish them.

| Date | Session / exercise | What I built or tested | Result | Fix / next step |
|---|---|---|---|---|
| _add row_ | _add row_ | _add row_ | _add row_ | _add row_ |

## Session log template

```markdown
### YYYY-MM-DD — Exercise/session title
- Goal:
- Environment:
- Built/tested:
- Result (with trace/report evidence):
- Failure classification (routing / instructions / tool / infrastructure / none):
- Fix applied:
- Next session:
```

## Test-request log for my agents

| Agent | Test request | Expected behaviour | Actual | Verdict |
|---|---|---|---|---|
| Customer Billing Review Agent | Billing-only request | Only Customer Billing Information used | _from my Preview runs_ | _pass/fail_ |
| Customer Billing Review Agent | Contract-only request | Only Contract Information used | _from my Preview runs_ | _pass/fail_ |
| Customer Billing Review Agent | Complete review — Alpine Manufacturing (mock) | Both capabilities; discrepancies explained; structured summary | _from my Preview runs_ | _pass/fail_ |
| Customer Billing Review Agent | Out-of-scope request | Clearly declined | _from my Preview runs_ | _pass/fail_ |
| Stonebridge extension | Posting error > €100,000 | Critical – Immediate Action Required | _from my Preview runs_ | _pass/fail_ |
| Stonebridge extension | Task < 4 hours to deadline, incomplete | Urgent – Deadline Imminent | _from my Preview runs_ | _pass/fail_ |
| Stonebridge extension | Overdue task blocking downstream | Flag – Schedule Risk | _from my Preview runs_ | _pass/fail_ |
| Stonebridge extension | Item matching multiple rules | All applicable conditions reported | _from my Preview runs_ | _pass/fail_ |

Fill the Actual/Verdict columns from your own runs — the Expected column is the requirement, not a result.
