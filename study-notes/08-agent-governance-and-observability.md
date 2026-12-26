# Agent governance, observability and open standards

My theory notes from preparing for the C_JSD_2610 assessment (December 2026), rewritten as study notes. These are the questions I practised explaining out loud, in my own words.

## Overview

Building an agent is the easy part to describe. The harder questions are how an organisation governs many agents, how agents connect to each other and to tools without proprietary glue, and what you do when an agent that passed its tests behaves inconsistently in production.

## Key concepts

### SAP AI Agent Hub

A central place to discover, manage, govern and monitor an organisation's AI agents. It exists because departments otherwise build agents independently, with no consistent visibility, governance or operational oversight — fragmented deployments where nobody can answer “what agents do we run, who owns them, and what can they touch?”

Governing a set of agents through it, the way I described it:

1. Register and discover every agent.
2. Classify by department, business purpose and risk.
3. Review tools, data access and permissions for each one.
4. Define policies and approval requirements.
5. Monitor execution, performance, errors and usage.
6. Periodically reassess whether each agent is still within its approved scope, and update policies/permissions when business needs change.

That is a risk-based process, not a one-time inventory.

### Open standards: A2A and MCP

- **MCP (Model Context Protocol)** standardises how AI applications and agents discover and invoke external tools and access contextual data. If a business unit wants to connect a Joule agent to a third-party forecasting tool, MCP is the first recommendation — with an MCP server or adapter as the integration boundary if the tool exposes a different interface.
- **A2A (Agent-to-Agent)** is for agent-to-agent communication and collaboration, including delegating tasks between agents.

Why open standards instead of proprietary protocols: architecturally, integrations stop being one-off proprietary interfaces; strategically, the organisation gets flexibility, interoperability and ecosystem participation, with less vendor lock-in.

### Conversational vs autonomous agents

- **Conversational:** a user initiates, asks, and expects an interactive response. My Customer Billing Review Agent is this — a billing specialist asks for a review and works through the findings.
- **Autonomous:** a defined multi-step objective runs with less continuous user input, inside its permissions and guardrails.

In a procure-to-pay design I would put repetitive, well-defined, low-risk work with autonomous agents — validating purchase-order data, matching invoices to purchase orders, checking supplier information, monitoring approval status, flagging duplicate invoices. Conversational agents help users investigate exceptions, explain discrepancies, answer supplier or policy questions and guide resolution. Releasing payments or approving significant financial transactions keeps human authorisation.

### Risk-based autonomy

SAP's position is that AI should support human decision-making, especially in regulated processes. That sits in tension with full autonomy, which aims to execute independently. My resolution: automate by risk. Agents may retrieve data, analyse, detect exceptions and recommend. Sensitive decisions — approving payments, modifying financial records — require human authorisation. Accuracy, accountability, compliance and controlled authority come before saving clicks.

## How it works: when production disagrees with testing

The sequence I practised for “agent tested well, now inconsistent in production”:

1. Identify the affected production runs.
2. Compare successful and unsuccessful traces: tool calls, inputs, outputs, execution paths, model responses, latency, errors.
3. Check the boring causes: production data differs from mock data, prompts or models changed, integrations are unreliable.
4. Reproduce in a controlled environment.
5. Apply a targeted correction.
6. Run regression tests.
7. Monitor production after the fix.

Skipping to step 5 without step 3 is how you fix the wrong thing confidently.

## Practical example

My billing agent is the worked example for most of this: conversational by design, read-only by guardrail, verified through traces in Preview, and deliberately not deployed. The write-up is in [`../projects/customer-billing-review-agent/`](../projects/customer-billing-review-agent/README.md).

## Important terminology

| Term | Meaning |
|---|---|
| SAP AI Agent Hub | Central discovery, governance and monitoring for an organisation's agents |
| MCP | Open standard for agents/applications to discover and invoke tools and contextual data |
| A2A | Open standard for agent-to-agent communication and task delegation |
| Conversational agent | User-driven, interactive agent |
| Autonomous agent | Runs a defined multi-step objective with less continuous input, within guardrails |
| Trace | Record of an agent run: tool calls, inputs, outputs, execution path |

## Useful references

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio) — agents and tools sections.
- [Joule Studio Developer course](https://learning.sap.com/courses/joule-studio-developer) — includes Knowledge Graph and MCP lessons.
- [SAP Certified – Joule Studio Developer](https://learning.sap.com/certifications/sap-certified-joule-studio-developer) — official certification page.

## Further learning

- Screen-share map I used for the practical assessment: original prompt (Intent Summary), business goals (Intent Summary → Business Goals and Success Criteria), guardrails (Requirements → Guardrails and Fail-Safe), testing metrics (Testing Overview / test report), complete review (Preview with Mock Data), tool evidence (Console → Traces), logs (Console → Logs), second task (Financial Closing Assistant → Agent Extension).
- Reminder to self: distinguish proposed targets from measured outcomes, and code coverage from requirement validation. Never quote a score I have not seen on screen.
