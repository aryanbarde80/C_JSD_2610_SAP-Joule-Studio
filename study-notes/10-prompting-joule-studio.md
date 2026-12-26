# Prompting Joule Studio effectively

## Overview

In Joule Studio you “prompt” at two levels: the intent you give when creating an agent, and the instructions that govern it afterwards. Both reward precision. This note is the checklist I used before pressing generate.

## Key concepts

- **Intent first, build second.** Write the intent as a short brief: user, task, sources, routing, output, restrictions. If a sentence in the brief is vague, the build will be vague in the same place.
- **Separate the four blocks.** Routing (when to use what), restrictions (never do X), output (exact shape), scope (decline everything else). Mixed paragraphs hide missing rules.
- **Numbers belong in writing.** Thresholds, deadlines and percentages stated explicitly (“exceeding €100,000”, “fewer than four hours”) survive generation; implied ones do not.
- **Label estimates.** If no baseline exists, say “proposed target, to be validated” — never let a generated percentage pose as a measured result.
- **Answer follow-up questions from the scenario, not from habit.** Joule Studio asks clarifying questions during creation. Each answer is a design decision; log it.

## How it works — my pre-generate checklist

1. Can a stranger tell who the agent helps and with what decision?
2. Is every capability named, with its routing rule?
3. Are forbidden actions listed as their own block?
4. Is the output shape named (summary/sections/order)?
5. Are all thresholds written as numbers with units?
6. Is out-of-scope behaviour specified (decline + redirect)?
7. Are business goals stated, with estimates labelled?
8. Did I avoid claiming capabilities I have not verified in this tenant?

Then: generate → review the PRD against this list → generate solution → test in Preview → revise one thing at a time.

## Practical example

Billing agent intent, compressed: scenario (Barton billing specialists) + two capabilities + three routing rules + structured summary + read-only block + decline rule. Stonebridge extension intent: delivered base preserved + three numeric thresholds + Critical → Urgent → Flag order + “report all applicable conditions” + read-only block. Both worked because the briefs were checklists, not paragraphs of hope. Full examples: [`../examples/`](../examples/README.md).

## Important terminology

| Term | Meaning |
|---|---|
| Intent statement | The brief you enter when creating an agent/extension |
| PRD review | Checking the generated requirements against your brief before building |
| Follow-up question | Clarifying question Joule Studio asks during creation; treat answers as decisions |

## Useful references

- [Developing with Joule Studio (Web UI)](https://help.sap.com/docs/joule-studio/joule-studio/developing-with-joule-studio-web-ui)
- [Joule Studio Developer course](https://learning.sap.com/courses/joule-studio-developer)

## Further learning

- Next: [BTP setup basics](11-btp-setup-basics.md).
- Exercise: rewrite your agent's intent using the 8-point checklist above. Diff the two versions — the gaps you find are your next test cases.
