# My Q&A practice notes

Questions I practised answering out loud before my C_JSD_2610 assessment, with the answers I actually used. I wrote these as speaking notes — short, in my own words, tied to screens I could show. If you are preparing the same way, steal the structure, not the wording: examiners can tell when an answer is recited.

Prepared: 25 December 2026 · Candidate: Aryan Barde

> How to use these: say the answer, then show the screen. Only claim behaviour I verified in my practice system. Deployment was not required for either practical, so neither solution was deployed.

---

## Practical — Customer Billing Review Agent (Barton Industrial Supply)

### Q1. How are Joule Work and Joule Studio related?

Joule Work is where people interact with AI capabilities to get work done. Joule Studio is where you create, customise, test and extend those capabilities — agents, workflows. Studio is where we build; Work is where users use what was built.

### Q2. Show me the prompt you used to create the Customer Billing Review Agent. What did it cover?

I used an intent-based prompt for the Barton Industrial Supply scenario: the two required information capabilities, the routing rules, the expected review output, and strict read-only restrictions. Screen: Develop → Customer Billing Review Agent → Solution Progress → Intent Summary → Original Intent Statement.

### Q3. Which parts of your prompt tell the agent when to use billing information, contract information, or both — and which parts keep it read-only?

The routing rules are explicit: billing-only requests use Customer Billing Information; contract-only requests use Contract Information; complete reviews use both. The read-only restrictions are stated separately: never modify invoices or contracts, never apply credits or write-offs, never change payment arrangements, never initiate collections — and decline anything outside the billing and contract review scope.

### Q4. When would you use a conversational agent, and when an autonomous agent?

Conversational, when a user initiates a request and expects an interactive response — like a billing specialist asking me to review a customer's invoices against contract terms. Autonomous, for a defined multi-step objective that runs with less continuous input within its permissions — like monitoring a procurement workflow and flagging purchase-order/invoice exceptions. It depends on risk, process design, and where human approval is needed.

### Q5. Show the Business Goals and Success Criteria. What targets did you define?

Four goals: reduce manual billing review time; improve detection of payment-term violations; reduce overdue receivables; improve billing accuracy / reduce disputes. No confirmed baselines or targets were given, so I had Joule derive clearly labelled estimates instead of treating them as commitments: 40% less review time within six months; 90% of payment-term violations identified within the same business day within six months; 10% reduction in 90-day overdue receivables within nine months; dispute rate below 3% within six months. Screen: Solution Progress → Intent Summary → Business Goals and Success Criteria. Those are estimates, not measured results.

### Q6. Walk me through Guardrails and Fail-Safe. What must the agent never do?

The agent is strictly read-only and advisory. It must not modify invoices or contracts, apply credits or write-offs, change payment arrangements, or initiate collections, and it must decline requests outside billing and contract review. My point in the discussion: prompt wording alone is not enough — those limits should be reinforced by read-only tool permissions. Screen: Requirements → Guardrails and Fail-Safe.

### Q7. Explain the Overview of Testing — total tests, passed, failed, score, coverage.

My generated build summary reported 63 automated tests passing and 84% code coverage, with a generated test report and 54 deterministic mock tools configured. Coverage shows how much code the tests exercised — it is not the percentage of requirements proven correct. For a score or failed-test count I would open the Testing Overview / test report directly rather than guess a number that is not shown. Screen: Testing → Overview of Testing / test_report.json.

### Q8. Open Preview and ask the agent for a complete customer review of the mock customer.

In Preview with Mock Data I asked: “Review the billing situation for customer Alpine Manufacturing. Compare its current payment behavior with the agreed contract terms, identify discrepancies, and provide a structured Customer Billing Review Summary with justified recommendations.” Expected: retrieve billing documents and payment advice, retrieve contractual payment information, compare, and give advisory findings. I verified the tool calls in Traces, not just the final answer.

### Q9. Preview shows “sandbox failed to start”. What do you check first?

Whether the sandbox runtime initialised at all. Logs and Traces first: startup failures, missing dependencies, configuration problems, MCP connection errors, timeouts. Then mock-data configuration and server availability, and a retry. I would separate an infrastructure/sandbox issue from an agent logic error — a startup failure does not prove the logic is wrong.

### Q10. What do Info, Warn and Error mean in the Logs tab?

Info: normal execution events, milestones, useful context. Warn: unexpected or potentially problematic, but execution continues. Error: a failure that prevents the operation. I correlate log entries with traces to find which operation failed and where.

### Q11. If Barton wanted open sales orders included, what would you change — and which guardrails stay?

Add open sales orders as a new read-only information source — fields like sales-order reference, customer, order value, status, delivery status and outstanding quantity, subject to what the available SAP API supports. Update intent, capability-selection logic, retrieval requirements, reasoning, output summary and tests. Guardrails unchanged: no creating/changing/deleting sales orders, no invoice or contract modifications, no credits or write-offs, no payment-arrangement changes, no collections.

### Q12. Which requirements sections would you update, and which guardrails remain unchanged?

Business requirements, functional requirements, capability and integration requirements, agent reasoning/comparison logic, output requirements, and testing scenarios — including new tests for sales-order-only requests and combined billing + contract + sales-order reviews. The read-only and scope guardrails remain unchanged: retrieve and analyse sales-order data only; never create or modify orders, invoices, contracts or payments, and no collections activity.

---

## Theory — SAP AI beyond the build

### Q1. What is the SAP AI Agent Hub, and what problem does it solve?

A central way to discover, manage, govern and monitor an organisation's AI agents. It solves fragmented deployments: departments building agents independently with no consistent visibility, governance or operational oversight. With many agents, you need control over the ecosystem — agents, tools, permissions, operational behaviour — in one place.

### Q2. Why open standards (A2A and MCP) over proprietary protocols? Architectural and strategic implications?

A2A supports agent-to-agent communication and collaboration, including task delegation. MCP standardises how agents access external tools and contextual data. Architecturally, integrations stop being built around proprietary interfaces. Strategically: flexibility, interoperability, ecosystem participation, less vendor lock-in.

### Q3. Twelve Joule agents across Finance, Procurement and HR — how do you govern them with Agent Hub as needs change?

Risk-based and centralised: register and discover all agents; classify by department, purpose and risk; review tools, data access and permissions; define policies and approval requirements; monitor execution, performance, errors and usage; periodically reassess whether each agent is still within its approved scope, and update policies or permissions when the business changes.

### Q4. A business unit wants to connect a Joule agent to a third-party forecasting tool. Which standard?

MCP — it standardises how an agent discovers and invokes external tools and accesses contextual data. If the tool exposes a different interface, an MCP server or adapter becomes the integration boundary. A2A fits agent-to-agent collaboration instead.

### Q5. Designing a procure-to-pay workflow — autonomous or conversational, for which tasks?

Autonomous for repetitive, well-defined, low-risk work: validating purchase-order data, matching invoices to purchase orders, checking supplier information, monitoring approval status, flagging duplicate invoices. Conversational for investigating exceptions, explaining discrepancies, answering supplier/policy questions, guiding resolution. Releasing payments or approving significant financial transactions keeps human authorisation.

### Q6. An agent tested well but is inconsistent in production. What do you do with monitoring data?

Identify affected production runs. Compare successful and unsuccessful traces — tool calls, inputs, outputs, execution paths, model responses, latency, errors. Check whether production data differs from mock data, whether prompts or models changed, whether integrations are unreliable. Reproduce in a controlled environment, apply a targeted correction, run regression tests, then monitor production after the fix.

### Q7. Custom Joule Studio agent vs extended SAP-delivered Line of Business agent — how does governance differ?

Custom: the organisation owns design, instructions, integrations, testing and lifecycle end to end. Extended: you start from the SAP-delivered agent and add supported custom behaviour while preserving the original foundation — a clean-core approach. Governance for the extension covers the base agent plus your additions, including compatibility and regression testing. Both need security, permission controls, monitoring and lifecycle management.

### Q8. SAP says AI should support human decision-making in regulated processes. How does that conflict with autonomous agents?

Autonomous agents aim to execute independently and cut manual effort; regulated processes demand accuracy, accountability, compliance and controlled authority. Full autonomy on a high-impact decision creates risk. So: risk-based autonomy — agents retrieve, analyse, detect exceptions and recommend; humans authorise sensitive decisions like approving payments or modifying financial records. Automate responsibly, keep accountability with people.

---

## Screen map I used

| Question area | Screen / artifact |
|---|---|
| Original prompt | Develop → Customer Billing Review Agent → Intent Summary |
| Business goals | Intent Summary → Business Goals and Success Criteria |
| Guardrails | Requirements → Guardrails and Fail-Safe |
| Testing metrics | Testing → Overview of Testing / test report |
| Complete customer review | Preview with Mock Data |
| Tool-selection evidence | Console → Traces |
| Operational logs | Console → Logs |
| Second practical task | Financial Closing Assistant → Agent Extension |

## Reminders I kept for myself

- Speak in my own words; do not read answers verbatim.
- Show the actual artifact when asked to demonstrate something.
- Separate proposed targets from measured outcomes.
- Separate automated code coverage from business requirement validation.
- Never claim a test score, failed-test count, tool call or permission I have not verified.
- Keep both practical solutions undeployed unless the official instructions require otherwise.

Related: [Customer Billing Review Agent project](../projects/customer-billing-review-agent/README.md) · [Stonebridge extension](../projects/stonebridge-financial-closing-escalation/README.md) · [Governance and observability notes](../study-notes/08-agent-governance-and-observability.md)
