# FAQ — honest answers from my preparation

Questions I asked myself while learning Joule Studio for C_JSD_2610, answered the way I wish someone had answered them for me.

## Do I need to be a developer?

You need to be able to build and test in Joule Studio and explain your choices. The environment is AI-assisted and low-code oriented, but “low-code” does not mean “no thinking”: routing rules, guardrails, tool choice and testing are still your design work. If you can write a precise business instruction and debug a wrong answer in Traces, you are most of the way there.

## Newer Joule Studio or classic edition — which one do I learn?

Check which one your tenant and course use before following setup steps. They are related but not identical, and setup flows differ (the classic edition is tied to SAP Build and its booster flow). The official docs index in [`../official-documentation/`](../official-documentation/README.md) separates the two so you do not mix steps.

## How much BTP do I actually need?

Enough to enable Joule Studio and understand what you are enabling: global account → boosters, subaccount, entitlements, and destinations at a “what is it for” level. You do not need to become a BTP administrator for this certification. When a step asks for a booster or entitlement, do it slowly and note what changed.

## Conversational or autonomous — how do I choose?

Ask who starts and who approves. User initiates and steers → conversational. Defined multi-step objective runs with less input inside clear permissions → autonomous candidate. Then apply risk: repetitive, well-defined, low-risk work can be autonomous; high-impact decisions (releasing payments, approving significant transactions, modifying financial records) keep human authorisation. See [governance notes](../study-notes/08-agent-governance-and-observability.md).

## Custom agent or extend a delivered one?

Extend first if SAP already delivers the base. You keep the supported foundation, add only your company-specific layer, and your governance scope becomes base-plus-extension (including regression testing) instead of everything from zero. Build custom only when no delivered agent fits the job.

## MCP or A2A?

Different shapes. Connecting an agent to an external tool/data source → MCP. Agents talking to and delegating work to other agents → A2A. If a business unit wants a third-party forecasting tool connected, start with MCP (an MCP server/adapter if the tool's interface differs).

## What is the fastest way to get better at this?

Run one request, check the trace, fix one thing, re-run the same request. Repeat. The practice tracker in [practice-tracker.md](practice-tracker.md) exists because memory quietly rewrites failures into successes.

## Coverage is 84% — does that mean 84% of requirements are proven?

No. Coverage measures how much code the tests exercised. Requirement correctness is a separate question, answered by test scenarios mapped to requirements. Never swap one number for the other in an explanation.

## My Preview sandbox failed to start. Is my agent broken?

Not necessarily. Check runtime startup first: Logs and Traces for startup failures, missing dependencies, configuration problems, MCP connection errors or timeouts; check mock-data configuration and server availability; retry. Separate infrastructure problems from agent logic before changing instructions. Steps in [testing notes](../study-notes/06-testing-and-debugging.md).

## Can I copy SAP course material or exam instructions into my own repo?

No. Link to official pages, write your own notes, and share only your own work. That is also the rule in this repo's [CONTRIBUTING.md](../CONTRIBUTING.md). Exam-restricted material does not belong in public repos, full stop.

## Where do I start if I have two weeks?

Stage 1 orientation (days 1–2), Stage 2 developer course with hands-on tasks (days 3–8), exercises + one project (days 9–12), checklist and timed run (days 13–14). The [roadmap](roadmap.md) has the detail; compress stages, do not skip the hands-on parts.
