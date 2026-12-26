# Extending SAP-delivered agents

## Overview

SAP delivers standard agents for common business scenarios. Joule Studio lets you extend those agents with your own instructions, tools and knowledge without rebuilding the delivered agent from scratch. My Stonebridge project is an extension of this kind — the write-up in [`../projects/stonebridge-financial-closing-escalation/`](../projects/stonebridge-financial-closing-escalation/README.md) records what I actually did; the gaps there are marked until I upload my material.

## Key concepts

- Extend before you rebuild. If SAP already delivers the base agent, your job is the business-specific layer.
- Your additions — instructions, tools, grounding — are where the custom value (and the exam-relevant thinking) sits.

## How it works

Work through this in the official docs and in a live tenant where possible — reading alone did not stick for me. The sequence that helped was: read the official page, try the smallest possible version in Joule Studio, break it on purpose, then write down what happened here.

> My detailed worked examples for this topic are being added as I upload my personal notes and screenshots. Anything I have not personally verified is marked as such below.

## Practical example

_To fill in with my own example/screenshots as I upload them. I am not inventing a scenario and presenting it as real SAP behaviour._

## Important terminology

| Term | Meaning |
|---|---|
| Joule Studio | SAP's environment for building custom AI agents and workflows |
| Agent | An AI assistant built in Joule Studio that can use instructions, tools and business context to complete tasks |
| Tool | A data source or action an agent is allowed to call |

## Useful references

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio) — start here, then follow the topic page.
- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents) — official agent concepts.

## Further learning

- Revisit after the related hands-on exercise in [`../hands-on-exercises/`](../hands-on-exercises/README.md).
- Open question for myself: _to add as I revise._
