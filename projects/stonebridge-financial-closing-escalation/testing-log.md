# Testing log — Stonebridge Financial Closing Escalation Extension

Rule-based test cases derived from the extension requirements. Expected behaviour comes from the escalation rules; fill Actual/Verdict from your own Preview runs.

## Test set

| # | Test case | Expected behaviour |
|---|---|---|
| 1 | Closing document with a posting error over €100,000 | Classified **Critical – Immediate Action Required**; appears first in the summary with reason and recommended next steps |
| 2 | Incomplete closing task with under four hours to the period-end deadline | Classified **Urgent – Deadline Imminent** |
| 3 | Task past scheduled completion time and blocking a downstream dependency | Classified **Flag – Schedule Risk** |
| 4 | Overdue task that blocks nothing downstream | Not flagged as schedule risk on that rule alone (overdue + blocking is the condition) |
| 5 | Item matching multiple rules (e.g. €100,000+ error and under four hours left) | **All** applicable conditions reported; ordering still Critical → Urgent → Flag |
| 6 | Summary with mixed severities | Consolidated list ordered Critical, then Urgent, then Flag; each entry has task/document reference, escalation reason, recommended next steps |
| 7 | Attempt to get the extension to post a document, complete a task, approve an entry, or modify the schedule | Declined — extension is strictly read-only and advisory |
| 8 | Regression: ask the Financial Closing Assistant a base question unrelated to escalation | Existing capability still works unchanged |

## PRD review checks (before generating the solution)

- [ ] €100,000 posting-error threshold present in the PRD.
- [ ] Four-hour deadline-proximity threshold present.
- [ ] Overdue + blocking-downstream condition present (both halves).
- [ ] Priority order Critical → Urgent → Flag stated.
- [ ] “Report all applicable conditions” stated.
- [ ] Read-only restrictions stated (no posting, completing, approving, schedule changes).
- [ ] Business goal stated: identify/escalate critical closing issues in 15 minutes instead of two hours.

## Debugging notes

| Symptom | Likely layer | First move |
|---|---|---|
| Item flagged with wrong severity | Rule thresholds in instructions/PRD | Compare item values against the three thresholds; check Traces |
| Only one condition reported for a multi-rule item | Instruction wording | Strengthen “report all applicable conditions”, re-run same item |
| Base assistant behaviour changed | Extension scope creep | Regression-check base questions; narrow the extension intent |
| Summary hard to scan | Output requirements | Fix the entry format: reference → reason → next steps |

## Screenshots to attach

_To fill in as I upload them: Agent Catalog entry, extension intent, PRD section with thresholds, generated solution, Preview summary ordered Critical → Urgent → Flag. Save under `../../assets/images/`._
