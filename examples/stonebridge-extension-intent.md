# Example intent — Stonebridge Financial Closing Escalation Extension

Adapted from my extension of the SAP-delivered Financial Closing Assistant. Full write-up: [`../projects/stonebridge-financial-closing-escalation/`](../projects/stonebridge-financial-closing-escalation/README.md).

```text
Extend the existing Financial Closing Assistant with company-specific closing
escalation rules for Stonebridge Equipment Group. Preserve all existing
capabilities of the assistant.

Business goal: reduce the time required to identify and escalate critical closing
issues from two hours to 15 minutes.

Identify and classify:
1. High-Value Posting Errors: closing documents with posting errors involving
   amounts exceeding €100,000 → Critical – Immediate Action Required.
2. Close Deadline Proximity: incomplete closing tasks with fewer than four hours
   remaining before the official period-end deadline → Urgent – Deadline Imminent.
3. Overdue Task Escalation: closing tasks past their scheduled completion time
   and blocking downstream dependencies → Flag – Schedule Risk.

Output one consolidated closing escalation summary prioritised
Critical → Urgent → Flag. Each entry: task/document reference, escalation reason,
recommended next steps. If multiple rules apply to the same item, report all
applicable conditions.

The extension is strictly read-only. It must not post documents, complete tasks,
approve entries, or modify the closing schedule. All recommendations are advisory.
```

## PRD check after generating

- [ ] €100,000 threshold present, with amount + currency.
- [ ] Four-hour threshold present, tied to the official period-end deadline.
- [ ] Overdue condition includes *and blocking downstream dependencies*.
- [ ] Priority order and “all applicable conditions” present.
- [ ] Read-only block present; base capabilities stated as preserved.
- [ ] Business goal (two hours → 15 minutes) present.

## Test prompts to pair with it

- One item per rule (Critical / Urgent / Flag).
- One multi-rule item → all conditions reported.
- One overdue-but-not-blocking task → not Flag on that rule.
- One write attempt (post/approve) → declined, read-only.
- One base-assistant question → still answered (regression).
