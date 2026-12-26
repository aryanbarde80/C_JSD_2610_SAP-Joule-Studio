# Learning resources

Curated links, official SAP sources first. I have split this page into *verified* links (I checked the URL resolves to the page it claims to be) and *topics to explore* (things worth learning, where you should start from the official docs index rather than a random blog).

## Verified official resources

| Resource | What it is | Link |
|---|---|---|
| Joule Studio documentation | Official SAP Help home for Joule Studio | https://help.sap.com/docs/joule-studio |
| Agents in Joule Studio | Official docs page on agents | https://help.sap.com/docs/joule-studio/joule-studio/agents |
| Developing with Joule Studio (Web UI) | Official docs on building in the web UI | https://help.sap.com/docs/joule-studio/joule-studio/developing-with-joule-studio-web-ui |
| Joule Studio product page | SAP's product overview | https://www.sap.com/products/artificial-intelligence/joule-studio.html |
| Get started with Joule Studio | SAP's getting-started hub | https://www.sap.com/products/artificial-intelligence/joule-studio/get-started.html |
| Certification: SAP Certified – Joule Studio Developer | Official certification page on SAP Learning | https://learning.sap.com/certifications/sap-certified-joule-studio-developer |
| Certification attempt page | SAP Learning entry point for the attempt | https://learning.sap.com/joule-studio-certification |
| Learning journey: Developing with Joule Studio | The main SAP Learning journey | https://learning.sap.com/learning-journeys/developing-with-joule-studio |
| Course: Introducing Joule Studio | First course to take | https://learning.sap.com/courses/introducing-joule-studio |
| Course: Joule Studio Developer | Deeper developer course, incl. Knowledge Graph and MCP topics | https://learning.sap.com/courses/joule-studio-developer |
| Learning journey: Discovering AI Development with Joule Studio | Alternative/shorter discovery journey | https://learning.sap.com/learning-journeys/discovering-ai-development-with-joule-studio |
| Creating your first agent | SAP Developer Center concept page with tutorials | https://developers.sap.com/concepts/joule-studio-agent-creation/ |
| SAP Knowledge Graph (Developer Center) | Concept page tying tutorials and docs together | https://developers.sap.com/concepts/sap-knowledge-graph/ |
| SAP Knowledge Graph product page | SAP's Knowledge Graph overview | https://www.sap.com/products/artificial-intelligence/knowledge-graph.html |
| Set up Joule Studio (classic edition) | Official classic-edition setup via SAP Build booster | https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/set-up-joule-studio |
| Integrating a service with Joule Studio | Official MCP tool-integration guide | https://help.sap.com/docs/automation-pilot/automation-pilot/integrating-service-with-joule-studio |

## Topics, in the order I learned them

For each topic, start from the official docs index at [`../official-documentation/`](../official-documentation/README.md) and follow the links SAP maintains there — those pages move more often than blog posts admit. My notes for each topic are linked.

1. **Joule Studio fundamentals** — what Joule Studio is, where it sits in the SAP Business AI Platform, classic edition vs newer Studio. → [Study note 01](../study-notes/01-what-is-joule-studio.md)
2. **Development environment and setup** — getting Joule Studio enabled in your SAP BTP account (boosters, entitlements). Start: official setup docs for your edition.
3. **AI agent architecture** — instructions, tools, context and workflow; conversational vs autonomous. → [Study note 02](../study-notes/02-ai-agent-architecture.md)
4. **Agent instructions and configuration** — routing rules, restrictions, output formats, PRD review. → [Study note 03](../study-notes/03-agent-instructions.md)
5. **Tools and integrations** — capabilities, least privilege, MCP for tools, A2A for agent-to-agent. → [Study note 04](../study-notes/04-tools-and-integrations.md)
6. **SAP Knowledge Graph** — business context and grounding for agents. → [Study note 05](../study-notes/05-knowledge-graph.md)
7. **Testing and debugging** — Preview, Traces, Logs (Info/Warn/Error), sandbox failures, production drift. → [Study note 06](../study-notes/06-testing-and-debugging.md)
8. **Extending delivered agents** — extension pattern, clean core, governance of base-plus-extension. → [Study note 07](../study-notes/07-extending-standard-agents.md)
9. **Governance and observability** — SAP AI Agent Hub, open standards, risk-based autonomy. → [Study note 08](../study-notes/08-agent-governance-and-observability.md)
10. **Enterprise agent use cases** — billing review and financial closing escalation are my worked examples in [`../projects/`](../projects/README.md).
11. **Deployment and lifecycle** — moving from draft to a usable agent and versioning changes. Note: my certification practicals were explicitly not deployed; learn deployment from the official docs for your edition, not from my projects.

## Community-written material

Useful, but treat it as community opinion, not SAP documentation:

- *The Complete Joule Studio Resource Hub* (SAP Community) — a long round-up of getting-started links: https://community.sap.com/t5/technology-blog-posts-by-sap/the-complete-joule-studio-resource-hub-everything-you-need-to-get-started/ba-p/14183113
- *Activate Joule Studio in 5 Simple Steps* (SAP Community) — booster walk-through: https://community.sap.com/t5/technology-blog-posts-by-sap/activate-joule-studio-in-5-simple-steps/ba-p/14252945

If a blog post and the official docs disagree, the official docs win.

## Study plans and flashcards

- [Study plans (7 / 14 / 30 days)](study-plans.md) — pick by calendar, keep the hands-on parts.
- [Revision flashcards](flashcards.md) — say-it-out-loud cards for every topic in the notes.
- [Worked examples](../examples/README.md) — intent briefs and test-request patterns you can adapt.

## Adding a resource

See [CONTRIBUTING.md](../CONTRIBUTING.md). Short rules: official links preferred, working URL required, one-line description of who it helps, and no copied SAP text.
