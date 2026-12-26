# Troubleshooting — symptoms and first moves

Debugging order matters: environment → trace → instructions → data. Work top-down; do not rewrite instructions for an infrastructure problem.

| Symptom | Check first | Then |
|---|---|---|
| Preview: sandbox failed to start | Logs/Traces: runtime initialisation, dependencies, configuration, MCP connection errors, timeouts; mock-data config; server availability | Retry; separate infra from agent logic |
| Agent answers from wrong source | Traces: which capability was called | Fix routing rules; re-run identical request |
| Fluent answer, invented detail | Traces + retrieved data; grounding/context available? | Tighten instructions; verify Knowledge Graph context for the scenario |
| Tool called with wrong input | Trace input vs tool's expected shape | Clarify tool description/instructions; one change, retest |
| Agent attempts a forbidden action | Guardrail block + tool permissions | Strengthen restrictions *and* permissions (read-only where possible) |
| Output shape ignored | Output requirements in instructions/PRD | Restate exact format with named sections/order |
| Threshold not firing | Item values vs written thresholds (€100,000 / four hours style) | Put numbers with units in instructions and PRD; boundary test |
| Multi-rule item under-reported | “Report all applicable conditions” wording | Add explicit multi-condition instruction + test |
| Base agent changed after extension | Regression questions to the delivered agent | Narrow extension intent; re-test base behaviour |
| Works in Preview, wrong in production | Compare traces; data drift (prod vs mock), prompt/model changes, integration reliability | Controlled reproduction → targeted fix → regression tests → monitor |
| Setup wizard done, Studio will not load | Entitlement/subscription in the right subaccount; edition mismatch | Re-check official setup for your edition; verify by opening Studio |
| Link in these docs is dead | Open docs home and navigate | Fix via [official-documentation index](../official-documentation/README.md); report with the Broken-link template |

## Log levels cheat sheet

- **Info** — normal execution, milestones, useful context.
- **Warn** — unexpected/potentially problematic; execution usually continues.
- **Error** — failure preventing the operation. Correlate with Traces to find the failing step.

## Golden rules

1. Same request before/after a fix — otherwise you learned nothing.
2. One change per run.
3. Traces are evidence; answers are claims.
4. Classify before you fix: routing / instructions / tool-data / infrastructure.
