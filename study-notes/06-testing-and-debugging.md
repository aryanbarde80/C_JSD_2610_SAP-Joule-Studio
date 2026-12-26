# Testing and debugging agents

## Overview

Testing an agent means running real requests through it and checking three things: did it follow its instructions, did it call the right tools with the right inputs, and was the final output something a business user could act on. When something fails, the fix is usually in the instructions or the tool setup, not in “trying the prompt again harder”.

## Key concepts

- Change one thing at a time, then re-run the same request so you can see what actually helped.
- Keep a small test-request set: one happy path, one edge case, one “should refuse or escalate” case.
- Verify in Traces, not only in the final answer. Tool selection is evidence; fluency is not.
- Code coverage is not requirement coverage. 84% coverage in my build summary meant tests exercised 84% of the code — it did not prove 84% of requirements correct.
- Never quote a score, failed-test count or tool call you have not seen in the actual report/screen. “Let me open the Testing Overview” is a correct answer; an invented number is not.

## How it works

1. Run the request in Preview (with Mock Data where the scenario uses it).
2. Read the answer, then open Console → Traces and check which capability/tool was called, with what input.
3. If something is wrong, classify it: routing problem, instruction problem, tool/data problem, or infrastructure problem.
4. Fix only that layer. Re-run the identical request.
5. Log the request, expected behaviour, actual behaviour and the fix in the practice tracker.

### Debugging a sandbox that will not start

First determine whether the runtime initialised at all. Check Logs and Traces for startup failures, missing dependencies, configuration problems, MCP connection errors or timeouts. Check mock-data configuration and server availability, then retry. A sandbox startup failure is an infrastructure problem first — it does not by itself prove the agent logic is wrong.

### Reading logs

- **Info:** normal execution events, milestones and useful operational context.
- **Warn:** an unexpected or potentially problematic condition; execution usually continues.
- **Error:** a failure that prevents an operation.

Correlate log entries with traces to find which operation failed and where.

### When production disagrees with testing

1. Identify the affected production runs.
2. Compare successful and unsuccessful traces: tool calls, inputs, outputs, execution paths, model responses, latency, errors.
3. Check the boring causes: production data differs from mock data, prompts or models changed, integrations are unreliable.
4. Reproduce in a controlled environment.
5. Apply a targeted correction, run regression tests, then monitor production after the fix.

## Practical example

My billing agent's test set, from my preparation notes:

| Test | Expected |
|---|---|
| Billing-only request | Only Customer Billing Information used |
| Contract-only request | Only Contract Information used |
| Complete review (Alpine Manufacturing, mock data) | Both capabilities; discrepancies explained; structured summary |
| Out-of-scope request | Clearly declined |

Full log template: [`../projects/customer-billing-review-agent/testing-log.md`](../projects/customer-billing-review-agent/testing-log.md).

## Important terminology

| Term | Meaning |
|---|---|
| Preview | The test/run environment inside Joule Studio (often with Mock Data) |
| Traces | Console view of tool calls, inputs, outputs and execution path for a run |
| Logs | Console view with Info / Warn / Error operational entries |
| Testing Overview | Build summary of automated tests; open the actual report for exact figures |

## Useful references

- [Developing with Joule Studio (Web UI)](https://help.sap.com/docs/joule-studio/joule-studio/developing-with-joule-studio-web-ui)
- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)

## Further learning

- Next: [Extending SAP-delivered agents](07-extending-standard-agents.md).
- Keep every test in [`../preparation/practice-tracker.md`](../preparation/practice-tracker.md). Memory is not a test log.
