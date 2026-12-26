# Agent instructions and configuration

## Overview

Agent instructions are the closest thing an agent has to a job description written by its developer. Good instructions say what the agent is for, what rules it must follow, what it should never do, and how it should format its output. Vague instructions produce vague agents — that was the single most repeated lesson in my practice work.

## Key concepts

- Say the business rule, not just the goal. “Check the billing status before answering” beats “help with billing”.
- Routing rules and restrictions are different kinds of instruction. Write both, separately: routing says *when* to use which capability; restrictions say what must never happen.
- Name the boundaries explicitly: what the agent must not approve, send or change on its own.
- Ask for a consistent output format so a human can scan results quickly.
- Revise instructions after testing. The first draft is almost never the final one.
- Prompt wording alone is not a guardrail. Where possible, reinforce limits with permissions (for example read-only tools), so the agent cannot write even if its wording drifts.

## How it works

1. Write the intent: user, task, sources, expected output, restrictions.
2. Turn routing into explicit if/then rules per request type.
3. List forbidden actions as their own section — not buried at the end of a paragraph.
4. Define the output shape (for example a named summary with sections).
5. Test one request per rule. Fix the instruction that failed, re-run the same request, and compare.

## Practical example

From my billing agent's intent prompt, the two blocks that did most of the work:

- **Routing:** billing-only → Customer Billing Information; contract-only → Contract Information; complete review → both, compare, and produce a Customer Billing Review Summary.
- **Read-only restrictions:** never modify invoices or contracts, never apply credits or write-offs, never change payment arrangements, never initiate collections, and clearly decline out-of-scope requests.

Full prompt and discussion: [`../projects/customer-billing-review-agent/`](../projects/customer-billing-review-agent/README.md).

## Important terminology

| Term | Meaning |
|---|---|
| Intent statement | The original prompt describing the agent to be created |
| PRD | Product Requirements Document generated during the build; review it before generating the solution |
| Fail-safe | Behaviour when a request is out of scope or unsafe — decline/escalate rather than improvise |
| Business goals and success criteria | The measurable aims recorded with the intent; proposed targets are not measured results |

## Useful references

- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [Joule Studio Developer course](https://learning.sap.com/courses/joule-studio-developer)

## Further learning

- Next: [Tools and integrations](04-tools-and-integrations.md).
- Exercise: rewrite one vague instruction from your own agent into routing + restrictions + output format, then re-test.
