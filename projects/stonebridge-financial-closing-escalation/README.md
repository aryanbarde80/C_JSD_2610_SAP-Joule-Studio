# Stonebridge Financial Closing Escalation Extension

An extension of an existing SAP-delivered agent for financial closing escalation workflows, built in SAP Joule Studio. In my assessment preparation this was the second practical task, worked on in the Financial Closing Assistant → Agent Extension area of Joule Studio.

## Project overview

- **Base:** An SAP-delivered agent (Financial Closing Assistant) — I extended it rather than building a custom agent from scratch.
- **My addition:** The escalation extension layer for financial closing workflows.
- **Deployment:** Not deployed, following the same assessment instruction as the billing agent.

> Placeholder — the detailed walk-through below will be expanded from my own screenshots and notes as I upload them. I have deliberately not invented the base agent's exact configuration, tool list, or escalation rules here.

## Business problem

_To fill in from my project brief/materials as I upload them: who handles financial closing escalations today, what is manual or slow, and what the extension was meant to improve._

## Solution architecture

- **Base agent:** SAP-delivered Financial Closing Assistant (extension starts from this foundation, preserving the original implementation).
- **My extension:** _to fill in from my material — instructions added, tools connected, escalation conditions defined._
- **Human-in-the-loop:** _to fill in — which escalation decisions stay with a person._

## Why extend instead of build custom?

This is the governance point I had to be able to explain:

| | Custom agent in Joule Studio | Extended SAP-delivered agent |
|---|---|---|
| Starting point | You design everything | SAP-delivered foundation already exists |
| Your responsibility | Design, instructions, integrations, testing, lifecycle — all of it | Your added behaviour, on top of a supported base |
| Governance scope | The complete custom solution | Base agent *plus* your extension, including compatibility and regression testing |
| Approach | Clean build | Clean-core friendly: extend through supported customisation instead of modifying the delivered implementation |

Either way you still need security, permission controls, monitoring and lifecycle management. Extending does not remove governance; it changes what you are governing.

## Agent instructions

_To fill in with a summary (in my words) of the instructions I added, once I upload my material._

## Tools and integrations

| Tool/integration | Purpose | Notes |
|---|---|---|
| _to fill in_ | _to fill in_ | _to fill in_ |

## Workflow

1. _to fill in — trigger, checks, escalation path, human review_

## Implementation notes

_To fill in: environment used, steps followed with official doc links, and the decisions I made about what to extend vs. leave delivered._

## Testing

_To fill in from my own test runs, including any regression checks against the base agent's behaviour._

## Key learnings

_To fill in from my experience once I upload my notes. One point I already had to be ready to explain: extending a delivered agent means your changes must be tested for compatibility with the base, not only for their own behaviour._

## Screenshots

_To fill in — my own screenshots will go in `../../assets/images/`._

## References

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)
- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [SAP Discovery Center — Extend Agents with Joule Studio](https://discovery-center.cloud.sap/missiondetail/6362/)
