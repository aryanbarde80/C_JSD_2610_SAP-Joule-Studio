# Revision flashcards

One question per card. Cover the answer, say it out loud, then check. These are my own revision prompts from preparing for C_JSD_2610 — general concepts only, no exam content.

## Fundamentals

**Q: Joule Work vs Joule Studio in one line each?**
A: Work is where users interact with AI capabilities; Studio is where you build, customise, test and extend them.

**Q: What four things make an agent more than a chat window?**
A: Instructions, tools/capabilities, business context (Knowledge Graph), and workflow with human-in-the-loop points.

**Q: Conversational vs autonomous agent?**
A: Conversational = user initiates and steers interactively. Autonomous = defined multi-step objective runs with less input, inside permissions/guardrails. Choose by risk and approval needs.

## Instructions and guardrails

**Q: Routing rule vs restriction — difference?**
A: Routing selects capability per request type. Restrictions list forbidden actions. Write both, separately.

**Q: Why is prompt wording alone not a guardrail?**
A: Wording can drift; permissions (e.g. read-only tools) enforce the limit mechanically. Use both.

**Q: What belongs in a good intent brief?**
A: User, task, named capabilities + routing, numeric thresholds, output shape, forbidden actions, decline rule, labelled goals/estimates.

## Tools and standards

**Q: MCP vs A2A?**
A: MCP connects agents to tools/contextual data. A2A connects agents to agents (communication/delegation).

**Q: Third-party tool needs connecting — start where?**
A: MCP (server/adapter as boundary if interfaces differ).

**Q: Least privilege for agent tools means?**
A: Only the tools the task needs — read-only where reading suffices.

## Knowledge Graph

**Q: What does SAP Knowledge Graph give an agent?**
A: Business context — objects and relationships (customer → invoices → contract terms) to ground reasoning, instead of guessing from text.

**Q: Does grounding remove the need to test?**
A: No. It reduces invented answers; instructions, tools and data still need verification in Traces.

## Testing and debugging

**Q: Info / Warn / Error in Logs?**
A: Info = normal events/context. Warn = problematic but execution continues. Error = failure blocking the operation.

**Q: Preview sandbox failed to start — first moves?**
A: Logs/Traces for startup, dependencies, config, MCP connection, timeouts; check mock-data config/server; retry. Infrastructure first, logic second.

**Q: Coverage 84% means 84% of requirements proven?**
A: No — 84% of code exercised by tests. Requirement proof needs scenario tests mapped to requirements.

**Q: Agent good in testing, inconsistent in production?**
A: Compare successful/failed traces; check data drift, prompt/model changes, integration reliability; reproduce controlled; targeted fix; regression tests; monitor.

## Governance and extensions

**Q: SAP AI Agent Hub solves what?**
A: Fragmented agent estates — central discovery, governance, monitoring, permissions across departments.

**Q: Custom agent vs extended delivered agent — governance difference?**
A: Custom = you govern everything. Extension = you govern base + your layer, including compatibility/regression testing. Clean-core favours extending.

**Q: Risk-based autonomy in one sentence?**
A: Agents retrieve, analyse, detect and recommend; humans authorise sensitive decisions (payments, financial-record changes).

**Q: Threshold escalation pattern example?**
A: €100,000+ posting error → Critical; <4h to deadline → Urgent; overdue + blocking downstream → Flag; report all applicable conditions, ordered Critical → Urgent → Flag.

## BTP basics

**Q: Booster, subaccount, entitlement, destination — one line each?**
A: Booster = guided provisioning. Subaccount = working container. Entitlement = right/quota for a service plan. Destination = stored connection/auth details.

**Q: Classic edition vs newer Studio — first move?**
A: Confirm which edition your tenant/course uses before following any setup steps.
