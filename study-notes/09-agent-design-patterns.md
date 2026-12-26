# Agent design patterns

## Overview

Patterns are reusable shapes for agent behaviour. You do not need all of them — you need to recognise which shape your task needs, and say why. These are the patterns I kept reaching for while building and explaining my two projects.

## Key concepts

### 1. Routing pattern

Different request types go to different capabilities. Write the routes as explicit rules, one per request type, and test one request per route.

- Billing-only → billing capability.
- Contract-only → contract capability.
- Complete review → both, then compare.

Failure sign: a fluent answer built from the wrong source. Check Traces.

### 2. Read-only advisor pattern

The agent retrieves and analyses; it never writes. Pair the wording (“never modify…”) with permissions (read-only tools) so the limit holds even if the wording drifts.

Use when: the agent's value is judgement and explanation, and a human owns every consequential action. My billing agent is this pattern.

### 3. Threshold escalation pattern

Watch items against numeric/company thresholds, classify by severity, and output one prioritised summary.

- Over €100,000 posting error → Critical.
- Under four hours to deadline → Urgent.
- Overdue and blocking downstream → Flag.

Failure sign: multi-rule items reported once. Rule: report *all* applicable conditions. My Stonebridge extension is this pattern.

### 4. Extension pattern

Keep the delivered agent intact; add your layer (rules, thresholds, wording) on top. Test base behaviour afterwards — regression is part of the pattern, not an extra.

### 5. Decline-and-redirect pattern

Out-of-scope requests get a clear decline plus what the agent *can* do. Silent improvisation is the failure mode; a polite boundary is the success mode.

### 6. Structured-output pattern

Fix the answer shape (for example: reference → reason → recommended next steps, or a named summary with justified recommendations) so a busy human can scan it. Format is a feature, not decoration.

## How it works — choosing a pattern

1. Name the request types and their sources. → Routing?
2. Ask whether the agent may ever write. Usually no. → Read-only advisor?
3. Ask whether items need severity ordering against thresholds. → Escalation?
4. Ask whether a delivered agent already does the base job. → Extension?
5. List what must be declined. → Decline-and-redirect.
6. Fix the output shape before testing. → Structured output.

Most real agents combine three or four of these. My billing agent: routing + read-only + decline + structured output. Stonebridge: extension + escalation + read-only + structured output.

## Practical example

Same underlying data, two patterns: billing review *compares* (behaviour vs terms) and therefore needs routing; closing escalation *classifies* (which rule fired) and therefore needs thresholds. If you swap the patterns, both agents break — which is exactly how I knew I understood them.

## Important terminology

| Term | Meaning |
|---|---|
| Pattern | A reusable behaviour shape with known failure signs |
| Routing | Selecting capabilities per request type |
| Escalation rule | A threshold condition that assigns severity |
| Regression check | Re-testing base behaviour after an extension |

## Useful references

- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [Extending a standard agent (SAP Learning course context)](https://learning.sap.com/courses/introducing-joule-studio)
- [SAP Discovery Center — Extend Agents with Joule Studio](https://discovery-center.cloud.sap/missiondetail/6362/)

## Further learning

- Next: [Prompting Joule Studio](10-prompting-joule-studio.md).
- Exercise: take any agent you built and label which patterns it uses. Any pattern you cannot name is a design decision you have not made yet.
