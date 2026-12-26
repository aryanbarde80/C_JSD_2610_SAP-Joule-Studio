# AI agent architecture

## Overview

An agent in Joule Studio is more than a chat window. You define its purpose and instructions, give it tools it can call, and let it work against business context so its answers and actions are grounded in your data rather than generic text.

## Key concepts

- **Instructions:** the agent's standing orders — role, rules, boundaries, output style.
- **Tools:** the actions and data sources the agent is allowed to use. No tool, no action.
- **Knowledge/context:** business objects and relationships the agent can reason over, largely via SAP Knowledge Graph.
- **Workflow:** how a request moves from user input to tool calls to a final answer or action, and where a human should stay in the loop.
- **Conversational vs autonomous:** a conversational agent responds interactively to a user who initiates the request. An autonomous agent pursues a defined multi-step objective with less continuous input, inside its permissions and guardrails. Choice depends on risk, process design and where human approval is needed.

## How it works

1. User makes a request in natural language.
2. The agent interprets it against its instructions — including any routing rules (which capability applies to which request type).
3. The agent calls the relevant tool or capability and retrieves data.
4. The agent reasons over the retrieved data, compares it against rules or terms, and formats an answer.
5. Anything outside scope, or anything the guardrails forbid, is declined or escalated instead of improvised.

My billing agent is a clean example of steps 2–5: routing decides billing-only, contract-only or both; guardrails keep it read-only; the summary format is fixed so a specialist can scan it quickly.

## Practical example

Billing-only request → only Customer Billing Information is used. Complete review → both capabilities run and discrepancies are explained. That separation is architecture, not wording decoration: if the routing is wrong, the answer can sound confident and still be based on the wrong source. I checked this in Traces, not by reading the final answer alone.

## Important terminology

| Term | Meaning |
|---|---|
| Intent | The business goal described when creating an agent |
| Capability | A defined information/action source the agent can use, e.g. Customer Billing Information |
| Routing rule | Instruction that selects the capability/capabilities for a request type |
| Guardrail | A hard limit on what the agent must never do |
| Trace | Record of a run: tool calls, inputs, outputs and execution path |

## Useful references

- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [Developing with Joule Studio (Web UI)](https://help.sap.com/docs/joule-studio/joule-studio/developing-with-joule-studio-web-ui)
- [Developing with Joule Studio journey](https://learning.sap.com/learning-journeys/developing-with-joule-studio)

## Further learning

- Next: [Agent instructions and configuration](03-agent-instructions.md).
- Revisit after Exercise 4 in [`../hands-on-exercises/`](../hands-on-exercises/README.md) (attach a tool).
