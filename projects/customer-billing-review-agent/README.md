# Customer Billing Review Agent

A read-only conversational agent I built in SAP Joule Studio for Barton Industrial Supply. It helps billing specialists review a customer's billing information and compare actual payment behaviour against the payment terms agreed in the customer's contract.

This write-up is based on my own assessment preparation notes (25 December 2026). Where a number comes from the generated build summary rather than a report I opened myself, I say so below. That distinction matters more than the number itself.

## Project overview

- **Customer in the scenario:** Barton Industrial Supply
- **Agent type:** Conversational, strictly read-only and advisory
- **Built in:** SAP Joule Studio (Develop → Customer Billing Review Agent)
- **Deployment:** Not deployed. The assessment instructions said deployment was not required, so both practical solutions stayed undeployed.

## Business problem

Billing specialists have to check, customer by customer, whether what was invoiced and paid matches what the contract says should happen. Doing that manually is slow, and payment-term violations are easy to miss until receivables are already overdue.

The business goals I worked with (from the Intent Summary → Business Goals and Success Criteria) were:

1. Reduce manual billing review time.
2. Improve detection of payment-term violations.
3. Reduce overdue receivables.
4. Improve billing accuracy / reduce disputes.

No confirmed baselines or targets were provided for the scenario, so Joule derived clearly labelled estimates rather than commitments: a 40% reduction in review time within six months; 90% of payment-term violations identified within the same business day within six months; a 10% reduction in 90-day overdue receivables within nine months; and a dispute rate below 3% within six months. I treat those as proposed targets to discuss, not measured results.

## Solution architecture

The agent has two information capabilities, and the routing rules decide which one runs:

| Request type | Capability used |
|---|---|
| Billing-only | Customer Billing Information only |
| Contract-only | Contract Information only |
| Complete customer review | Both — compare payment behaviour against contractual terms |

For a complete review the agent produces a structured **Customer Billing Review Summary**: it identifies relevant discrepancies, explains why they need attention, and gives justified recommendations.


## Routing flow

Diagram source (Mermaid): [`../../assets/diagrams/billing-agent-flow.mmd`](../../assets/diagrams/billing-agent-flow.mmd).

## Agent instructions (original intent prompt)

This is the intent prompt I entered to create the agent, as recorded in Solution Progress → Intent Summary → Original Intent Statement:

> Create a read-only Conversational Agent for Barton Industrial Supply that helps billing specialists review customer billing information and compare actual payment behavior against agreed contractual payment terms.
>
> The agent must use two capabilities:
> 1. Customer Billing Information – retrieve current customer billing details, invoices, outstanding balances, payment history, and payment status.
> 2. Contract Information – retrieve contractual payment terms, conditions, and related obligations.
>
> Routing rules:
> - Billing-only requests: use only Customer Billing Information.
> - Contract-only requests: use only Contract Information.
> - Complete customer reviews: use both capabilities to compare actual payment behavior against agreed contractual terms.
>
> For complete reviews, identify relevant discrepancies, explain why they require attention, and provide a structured Customer Billing Review Summary with justified recommendations.
>
> Remain strictly read-only. Never modify invoices or contracts, apply credits or write-offs, change payment arrangements, or initiate collections actions. Clearly decline requests outside the defined billing and contract review scope.

Two things in that prompt do most of the work. The routing rules tell the agent *when* to use billing information, contract information, or both. The read-only restrictions are stated separately and keep the agent advisory: no modifying invoices or contracts, no credits or write-offs, no payment-arrangement changes, no collections actions, and a clear decline for anything outside billing and contract review.

## Guardrails and fail-safe

From Requirements → Guardrails and Fail-Safe:

- The agent may retrieve and analyse information. It must not modify invoices or contracts, apply credits or write-offs, change payment arrangements, or initiate collections.
- It must decline requests outside billing and contract review.
- My own note on this: prompt wording alone is not a guardrail. Those limits should also be reinforced by read-only tool permissions, so the agent cannot write even if its wording drifts.

## Tools and integrations

- The generated build configured **54 deterministic mock tools** for the practice environment.
- In Preview I verified tool use through Console → Traces rather than trusting the final answer alone.

> Mock tools only. No live Barton data was connected, and no deployment was done.

## Workflow

1. User asks a billing, contract, or complete-review question in Preview (with Mock Data).
2. Agent selects the capability/capabilities from the routing rules.
3. Agent retrieves billing documents/payment advice and/or contractual payment information.
4. Agent compares payment behaviour with contract terms and flags discrepancies.
5. Agent answers with a structured Customer Billing Review Summary and justified recommendations.
6. Anything outside scope is declined, and the agent never writes back to invoices or contracts.

Example complete-review request I used in Preview:

> “Review the billing situation for customer Alpine Manufacturing. Compare its current payment behavior with the agreed contract terms, identify discrepancies, and provide a structured Customer Billing Review Summary with justified recommendations.”

## Implementation notes

- Joule Work is where users interact with AI capabilities; Joule Studio is where you create, customise, test and extend them. In short: Studio is where we build, Work is where people use what was built.
- Conversational vs autonomous was a deliberate choice here: a billing specialist initiates the review and expects an interactive, explainable answer, so a conversational agent fits. An autonomous agent suits a defined multi-step objective that can run with less continuous input within its permissions — for example monitoring a procurement workflow and flagging purchase-order/invoice exceptions. The choice depends on risk, process design, and where human approval is needed.

## Testing

From the generated build summary:

- **63 automated tests passing**
- **84% code coverage**
- A test report was generated (`test_report.json`)

Coverage means how much of the code the tests exercised. It is *not* the percentage of requirements proven correct, and I do not quote a testing score or failed-test count unless I have the Testing Overview open in front of me. Inventing those numbers would be worse than saying “let me check the report”.

### Debugging notes I kept

- **Sandbox failed to start in Preview:** first check whether the runtime initialised at all. Look in Logs and Traces for startup failures, missing dependencies, configuration problems, MCP connection errors or timeouts. Check mock-data configuration and server availability, then retry. A sandbox startup failure is an infrastructure problem first — it does not by itself prove the agent logic is wrong.
- **Log levels:** `Info` = normal execution events and useful context. `Warn` = unexpected or potentially problematic, but execution continues. `Error` = a failure that blocks the operation. Correlate log entries with traces to find which operation failed and where.

### If open sales orders were added

I worked through this as a change exercise. Adding open sales orders would mean a new read-only information source (sales-order reference, customer, order value, status, delivery status, outstanding quantity — subject to what the available SAP API supports), plus updates to intent, capability-selection logic, retrieval requirements, reasoning/comparison logic, output requirements and tests (sales-order-only requests, and combined billing + contract + sales-order reviews). The guardrails would stay exactly the same: retrieve and analyse only — no creating or modifying orders, invoices, contracts or payments, no credits/write-offs, no payment-arrangement changes, no collections.

## Key learnings

- Routing rules and read-only restrictions are different kinds of instruction. Write both, separately.
- Proposed business targets are not measured outcomes. Label estimates as estimates.
- Code coverage is not requirement coverage.
- Check traces for tool calls; a fluent answer can still have used the wrong capability.
- Guardrails in words should be backed by permissions.

## Testing log

Detailed test cases: [testing-log.md](testing-log.md).

## Screenshots

_To fill in — my own Joule Studio screenshots (Intent Summary, Guardrails, Testing Overview, Preview/Traces) will go in `../../assets/images/` as I upload them._

## References

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)
- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [Developing with Joule Studio learning journey](https://learning.sap.com/learning-journeys/developing-with-joule-studio)
