# What Joule Studio is

## Overview

Joule Studio is SAP's development environment for building custom AI agents, workflows and enterprise applications that connect to SAP systems. SAP describes it as AI-first: you build with AI assistance and low-code tooling, but you are still designing the agent's instructions, tools and behaviour yourself. That distinction mattered for my preparation — it is not “type a prompt and SAP does the rest”.

## Key concepts

- Joule Studio sits in the SAP Business AI Platform, alongside Joule itself. Joule is the assistant users talk to; Joule Studio is where developers build agents and extensions for it.
- Agents built here are meant to work with real SAP business data and processes, which is why grounding and tools come up constantly in the docs.
- There is also a classic edition tied to SAP Build. The newer Studio and the classic edition overlap, so check which one your tenant/course uses before following setup steps.
- Joule Work is the user-facing environment where people interact with AI capabilities. Joule Studio is where you create, customise, test and extend those capabilities. Studio is where we build; Work is where users use what was built.

## How it works

1. You describe an intent — the business problem, who the agent helps, and what it may and may not do.
2. Joule Studio helps turn that intent into a solution outline: requirements, capabilities, instructions and a build you can review.
3. You test the agent in Preview, check its traces and logs, and revise the instructions or requirements.
4. For SAP-delivered agents, you can add an extension layer instead of rebuilding the delivered agent.

The part beginners miss: step 3 is not optional polish. Most of the learning happened when a preview answer was wrong and I had to work out whether the routing, the instructions, the tool, or the data was at fault.

## Practical example

My Customer Billing Review Agent is the example I keep coming back to in these notes. The intent was simple to state — help a billing specialist compare payment behaviour with contract terms — but the useful work was in the routing rules and the read-only guardrails, not in the first prompt. See [`../projects/customer-billing-review-agent/`](../projects/customer-billing-review-agent/README.md).

## Important terminology

| Term | Meaning |
|---|---|
| Joule Studio | SAP's environment for building custom AI agents and workflows |
| Joule Work | The user-facing environment where people interact with AI capabilities |
| Agent | An AI assistant built in Joule Studio that can use instructions, tools and business context to complete tasks |
| Extension | Custom behaviour added on top of an SAP-delivered agent, without replacing it |
| Classic edition | The earlier Joule Studio edition tied to SAP Build; setup steps differ from the newer Studio |

## Useful references

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio) — start here.
- [Introducing Joule Studio course](https://learning.sap.com/courses/introducing-joule-studio) — the orientation course.
- [Joule Studio product page](https://www.sap.com/products/artificial-intelligence/joule-studio.html) — SAP's overview.

## Further learning

- Next: [AI agent architecture](02-ai-agent-architecture.md).
- Question I still revisit: which edition does a given tenant use, and which setup steps actually apply there? Always check before following a setup guide.
