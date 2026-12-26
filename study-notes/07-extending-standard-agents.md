# Extending SAP-delivered agents

## Overview

SAP delivers standard agents for common business scenarios. Joule Studio lets you extend those agents with your own instructions, tools and knowledge without rebuilding the delivered agent from scratch. My Stonebridge project is an extension of this kind — the write-up in [`../projects/stonebridge-financial-closing-escalation/`](../projects/stonebridge-financial-closing-escalation/README.md) records what I actually did.

## Key concepts

- Extend before you rebuild. If SAP already delivers the base agent, your job is the business-specific layer.
- Your additions — instructions, tools, grounding — are where the custom value (and the exam-relevant thinking) sits.
- Preserving the delivered foundation is the clean-core idea: add supported custom behaviour instead of modifying the delivered implementation.
- Governance changes shape: for a custom agent you govern the whole solution; for an extension you govern the delivered base *plus* your additions, including compatibility and regression testing.
- A warning that an agent “already has an existing extension” can appear during creation. In my Stonebridge build that warning concerned deployment — it did not block creating a new extension, and the existing extension was not undeployed or modified.

## How it works

1. Locate the delivered agent (for example in the Agent Catalog) and open its extension creation flow.
2. Define the extension intent: the company-specific behaviour to add, and the explicit requirement to preserve existing functionality.
3. Answer Joule Studio's follow-up questions from the business scenario — including the business goal and any thresholds.
4. Generate and review the Product Requirements Document (PRD). Check that your rules and read-only restrictions are actually represented there.
5. Generate the solution specification and review the proposed capabilities.
6. Generate the extension solution, including the company-specific instructions.
7. Test in Preview, including regression checks that base behaviour still works.

## Practical example

Stonebridge Equipment Group's Financial Closing Assistant already coordinated period-end closing. My extension added three company-specific escalation rules on top:

- Posting errors over €100,000 → Critical – Immediate Action Required.
- Incomplete tasks with under four hours to the period-end deadline → Urgent – Deadline Imminent.
- Overdue tasks blocking downstream dependencies → Flag – Schedule Risk.

Output is one consolidated summary ordered Critical → Urgent → Flag, with all applicable conditions reported per item, and strictly read-only behaviour. Details: [`../projects/stonebridge-financial-closing-escalation/`](../projects/stonebridge-financial-closing-escalation/README.md).

## Important terminology

| Term | Meaning |
|---|---|
| Agent Catalog | Place in Joule Studio where delivered/available agents are listed |
| Extension | Custom layer added to a delivered agent |
| Clean core | Keeping the delivered foundation intact and extending through supported customisation |
| PRD | Product Requirements Document generated during creation; review before building |

## Useful references

- [SAP Discovery Center — Extend Agents with Joule Studio](https://discovery-center.cloud.sap/missiondetail/6362/)
- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)

## Further learning

- Next: [Agent governance, observability and open standards](08-agent-governance-and-observability.md).
- Exercise: take a delivered agent in your tenant and write the extension intent in three lines — base behaviour preserved, my addition, my guardrail.
