# AI agent architecture

## Overview

An agent in Joule Studio is more than a chat window. You define its purpose and instructions, give it tools it can call, and let it work against business context so its answers and actions are grounded in your data rather than generic text.

## Key concepts

- Instructions: the agent's standing orders — role, rules, boundaries, output style.
- Tools: the actions/data sources the agent is allowed to use. No tool, no action.
- Knowledge/context: business objects and relationships the agent can reason over, largely via SAP Knowledge Graph.
- Workflow: how a request moves from user input to tool calls to a final answer or action, and where a human should stay in the loop.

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
