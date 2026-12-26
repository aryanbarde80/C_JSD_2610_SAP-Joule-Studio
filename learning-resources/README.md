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

## Topics, and where to actually learn them

Work through these in roughly this order. For each topic, start from the official docs index at [`../official-documentation/`](../official-documentation/README.md) and follow the links SAP maintains there — those pages move more often than blog posts admit.

1. **Joule Studio fundamentals** — what Joule Studio is, where it sits in the SAP Business AI Platform, and how it differs from classic Joule skills. Start: *Introducing Joule Studio* course.
2. **Development environment and setup** — getting Joule Studio enabled in your SAP BTP account. Start: official docs + the *Set Up Joule Studio* page under the classic edition docs, and SAP's booster flow in BTP.
3. **AI agent architecture** — how agents, instructions, tools and workflows fit together. Start: official *Agents* docs page above.
4. **Agent instructions and configuration** — writing instructions that give an agent domain rules, tone and boundaries. Start: official docs, then practise in the hands-on exercises.
5. **Tools and integrations** — letting an agent act, not just answer. Includes MCP-based tool exposure where SAP documents it. Start: official docs on integrating services with Joule Studio.
6. **SAP Business Technology Platform (BTP)** — subaccounts, entitlements, boosters, destinations. You need enough BTP to set up and test, not a full BTP certification.
7. **Knowledge Graph integration** — how SAP Knowledge Graph grounds agents in business context (business objects, relationships, data). Start: Developer Center concept page above and the *Joule Studio Developer* course.
8. **AI-assisted development** — using AI help inside the studio while building, and reviewing what it generates instead of trusting it blindly.
9. **Enterprise agent use cases** — billing review, financial closing, service and operations scenarios. My two projects in [`../projects/`](../projects/README.md) are my own examples of this.
10. **Testing and debugging** — running an agent, checking its reasoning/tool calls, and fixing instructions or tools when the output is wrong.
11. **Deployment and lifecycle** — moving from draft to a usable agent, versioning changes, and extending SAP-delivered agents instead of rebuilding them.

## Community-written material

Useful, but treat it as community opinion, not SAP documentation:

- *The Complete Joule Studio Resource Hub* (SAP Community) — a long round-up of getting-started links: https://community.sap.com/t5/technology-blog-posts-by-sap/the-complete-joule-studio-resource-hub-everything-you-need-to-get-started/ba-p/14183113
- *Activate Joule Studio in 5 Simple Steps* (SAP Community) — booster walk-through: https://community.sap.com/t5/technology-blog-posts-by-sap/activate-joule-studio-in-5-simple-steps/ba-p/14252945

If a blog post and the official docs disagree, the official docs win.

## Adding a resource

See [CONTRIBUTING.md](../CONTRIBUTING.md). Short rules: official links preferred, working URL required, one-line description of who it helps, and no copied SAP text.
