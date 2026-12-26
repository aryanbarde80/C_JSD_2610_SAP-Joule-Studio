# Tools and integrations

## Overview

Tools are what let an agent do work instead of only talking about work. In Joule Studio terms that means connecting the agent to data and actions — SAP or external — and letting it call them under the rules you set in its instructions. SAP also documents exposing tools through Model Context Protocol (MCP) servers, which the Joule Studio Developer course covers.

## Key concepts

- A tool needs a clear input and a predictable output, or the agent will misuse it.
- Least privilege still applies: give an agent the tools the task needs, not every tool available.
- Integration setup lives in BTP territory — destinations, authentication and entitlements. You need working knowledge of these, not deep admin skills, for most learning tasks.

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
