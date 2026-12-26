# Tools and integrations

## Overview

Tools are what let an agent do work instead of only talking about work. In Joule Studio terms that means connecting the agent to data and actions — SAP or external — and letting it call them under the rules you set in its instructions. SAP also documents exposing tools through Model Context Protocol (MCP) servers, which the Joule Studio Developer course covers.

## Key concepts

- A tool needs a clear input and a predictable output, or the agent will misuse it.
- Least privilege still applies: give an agent the tools the task needs, not every tool available.
- Read-only vs write tools is a governance decision first and a technical setting second. My billing agent needed retrieval only, so its tools were configured as deterministic mock tools in the practice build.
- Integration setup lives in BTP territory — destinations, authentication and entitlements. You need working knowledge of these, not deep admin skills, for most learning tasks.
- **MCP** standardises how agents discover and invoke external tools and access contextual data. If a tool exposes a different interface, an MCP server or adapter can provide the integration boundary.
- **A2A** is for agent-to-agent communication and task delegation — a different problem from tool access. Pick the standard that matches the integration shape.

## How it works

1. Define what data/action the agent needs, in business terms.
2. Check what capability or tool SAP documents for that need — start from the official docs, not a blog.
3. Connect it with the least privilege that still works (read-only where reading is enough).
4. Test with a request that forces a tool call, then verify the call in Traces: right tool, right input, usable output.
5. Test a request that should *not* trigger a write, and confirm the agent declines or stays read-only.

## Practical example

In Preview for my billing agent I verified tool use through Console → Traces rather than trusting the final answer. A fluent answer can still have used the wrong capability — the trace is the evidence. My build summary recorded 54 deterministic mock tools; those were practice-environment tools, not live integrations.

## Important terminology

| Term | Meaning |
|---|---|
| Tool | A data source or action an agent is allowed to call |
| Capability | A defined information/action source available to the agent |
| MCP | Model Context Protocol — open standard for discovering/invoking tools and contextual data |
| A2A | Agent-to-Agent — open standard for agent communication and delegation |
| Mock data / mock tools | Practice data and tools used in Preview so behaviour can be tested safely |

## Useful references

- [Integrating a service with Joule Studio](https://help.sap.com/docs/automation-pilot/automation-pilot/integrating-service-with-joule-studio) — official MCP tool integration guide.
- [Joule Studio Developer course](https://learning.sap.com/courses/joule-studio-developer) — MCP lesson.
- [SAP Knowledge Graph (Developer Center)](https://developers.sap.com/concepts/sap-knowledge-graph/)

## Further learning

- Next: [SAP Knowledge Graph](05-knowledge-graph.md).
- Exercise: for your agent, list every tool it can call and write one sentence on why it needs each one. Delete any you cannot justify.
