# Agent instructions and configuration

## Overview

Agent instructions are the closest thing an agent has to a job description written by its developer. Good instructions say what the agent is for, what rules it must follow, what it should never do, and how it should format its output. Vague instructions produce vague agents — that was the single most repeated lesson in my practice work.

## Key concepts

- Say the business rule, not just the goal. “Check the billing status before answering” beats “help with billing”.
- Name the boundaries explicitly: what the agent must not approve, send or change on its own.
- Ask for a consistent output format so a human can scan results quickly.
- Revise instructions after testing. The first draft is almost never the final one.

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
