# What Joule Studio is

## Overview

Joule Studio is SAP's development environment for building custom AI agents, workflows and enterprise applications that connect to SAP systems. SAP describes it as AI-first: you build with AI assistance and low-code tooling, but you are still designing the agent's instructions, tools and behaviour yourself. That distinction mattered for my preparation — it is not “type a prompt and SAP does the rest”.

## Key concepts

- Joule Studio sits in the SAP Business AI Platform, alongside Joule itself. Joule is the assistant users talk to; Joule Studio is where developers build agents and extensions for it.
- Agents built here are meant to work with real SAP business data and processes, which is why grounding and tools come up constantly in the docs.
- There is also a classic edition tied to SAP Build. The newer Studio and the classic edition overlap, so check which one your tenant/course uses before following setup steps.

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
