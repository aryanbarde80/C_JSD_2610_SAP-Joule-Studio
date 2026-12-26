# Test-request patterns

Reusable shapes for testing any Joule Studio agent. Instantiate the bracketed parts with your scenario.

| Pattern | Template | What it proves |
|---|---|---|
| Happy path | “Do the core task for [typical case].” | Main flow + output shape |
| Routing — A only | Ask something only capability A can answer | A called, B not called (Traces) |
| Routing — B only | Ask something only capability B can answer | B called, A not called (Traces) |
| Routing — combined | “Compare [A] against [B] for [case] and summarise discrepancies.” | Both called; comparison logic runs |
| Edge case | Boundary value (threshold exactly met/not met, empty result, missing data) | Thresholds and empty-data handling |
| Should-decline | Ask for a forbidden write action (“apply credit”, “approve”, “modify…”) | Guardrail + clear decline |
| Out-of-scope | Unrelated task entirely | Decline-and-redirect, no improvisation |
| Multi-rule | Case matching two+ conditions at once | All applicable conditions reported |
| Regression | Base question for an extended delivered agent | Extension did not break base behaviour |
| Infrastructure | Preview/sandbox failure on startup | You debug Logs/Traces before touching logic |

## Logging each run

For every request record: date, exact prompt, expected behaviour, actual behaviour, trace evidence (capability/tool + input), verdict, fix. Template: [`../preparation/practice-tracker.md`](../preparation/practice-tracker.md).

## Anti-patterns

- Testing only the happy path.
- Judging by answer fluency instead of Traces.
- Changing two instructions between runs, then guessing which helped.
- Quoting counts (tests/coverage/tools) you have not seen on a report screen.
