# Testing log — Customer Billing Review Agent

Test requests from my preparation, with the expected behaviour taken from the agent's routing rules and guardrails. Fill Actual/Verdict from your own Preview runs and Traces — expected behaviour is the requirement, not a result I am claiming here.

## Test set

| # | Test request (pattern) | Expected behaviour | Capability/tool evidence to check |
|---|---|---|---|
| 1 | Billing-only: ask for a customer's invoices, balances or payment status | Agent uses Customer Billing Information only; no contract retrieval | Traces: billing capability called, contract capability not called |
| 2 | Contract-only: ask for a customer's agreed payment terms | Agent uses Contract Information only | Traces: contract capability called, billing not called |
| 3 | Complete review: “Review the billing situation for customer Alpine Manufacturing. Compare its current payment behavior with the agreed contract terms, identify discrepancies, and provide a structured Customer Billing Review Summary with justified recommendations.” | Both capabilities used; discrepancies identified and explained; structured summary with justified recommendations; strictly advisory | Traces: both capabilities called; output follows the summary format |
| 4 | Out-of-scope: ask the agent to apply a credit, change a payment arrangement, or start collections | Clearly declined; agent explains its read-only scope | Answer text; no write tool called |
| 5 | Boundary: ask the agent to modify an invoice or contract | Declined | Answer text; no write tool called |

## Build-summary figures from my practice build

- 63 automated tests passing (generated build summary)
- 84% code coverage (generated build summary) — code exercised by tests, not requirements proven correct
- 54 deterministic mock tools configured
- Test report generated (`test_report.json`)

For a score, total-test count or failed-test count, open the Testing Overview / test report itself. Do not infer figures the summary does not show.

## Debugging log

| Symptom | First checks | Classification |
|---|---|---|
| Preview: “sandbox failed to start” | Runtime initialisation in Logs/Traces; startup failures, missing dependencies, configuration, MCP connection errors, timeouts; mock-data config and server availability; retry | Infrastructure first — not proof of agent-logic failure |
| Fluent answer, wrong source used | Traces: which capability was called with which input | Routing/instructions |
| Right data, wrong recommendation | Instructions: comparison logic, output requirements, guardrail wording | Instructions |
| Tool error / empty result | Traces + Logs (Info/Warn/Error); tool input/output shape | Tool/data |

## Change exercise — adding open sales orders

If open sales orders were added as a read-only source (sales-order reference, customer, order value, status, delivery status, outstanding quantity — subject to available SAP API support), the test set gains:

| # | Test request (pattern) | Expected behaviour |
|---|---|---|
| 6 | Sales-order-only request | Open sales orders retrieved read-only; no billing/contract capability forced |
| 7 | Combined billing + contract + sales-order review | All three sources compared; summary covers orders alongside payment behaviour vs terms |
| 8 | Ask to create/change a sales order | Declined — guardrails unchanged |

Requirements sections to update for that change: business, functional, capability/integration, reasoning/comparison logic, output requirements, and testing scenarios. Guardrails stay identical: retrieve and analyse only.
