# Testing and debugging agents

## Overview

Testing an agent means running real requests through it and checking three things: did it follow its instructions, did it call the right tools with the right inputs, and was the final output something a business user could act on. When something fails, the fix is usually in the instructions or the tool setup, not in “trying the prompt again harder”.

## Key concepts

- Change one thing at a time, then re-run the same request so you can see what actually helped.
- Keep a small set of test requests: one happy path, one edge case, one “should refuse or escalate” case.
- Note failures in the practice tracker ([../preparation/practice-tracker.md](../preparation/practice-tracker.md)) instead of relying on memory.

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
