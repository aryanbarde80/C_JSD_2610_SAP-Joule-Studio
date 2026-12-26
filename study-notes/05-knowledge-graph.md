# SAP Knowledge Graph

## Overview

SAP Knowledge Graph gives Joule and Joule Studio agents business context: the business objects in your systems and how they relate to each other. Instead of an agent guessing from text alone, it can ground its reasoning in that structure. For learning purposes, the key idea is simple — context is what separates an enterprise agent from a generic chatbot.

## Key concepts

- Business objects and relationships are the vocabulary the agent reasons with.
- Grounding reduces made-up answers, but it does not remove the need to test.
- Context is not the same as raw data access: the value is in structured relationships (which invoice belongs to which customer, under which contract terms), not just in fetching documents.
- Start from the SAP Developer Center concept page and the Joule Studio Developer course lesson on Knowledge Graph; do not rely on third-party summaries for product behaviour.

## How it works

1. Business data in SAP systems is represented as objects with relationships.
2. SAP Knowledge Graph makes that structure available as context for Joule and Joule Studio agents.
3. The agent uses the context to interpret a request (which customer, which contract, which invoices) instead of guessing.
4. The agent's answer is still only as good as its instructions, tools and the underlying data — grounding helps, it does not guarantee.

## Practical example

Think of my billing review in these terms: “compare payment behaviour with agreed terms” only works if the agent can connect a customer → their invoices/payments → their contract terms. That chain of relationships is the context. Without it, the agent can summarise documents but cannot reliably say whether behaviour matches terms.

> My own screenshots showing Knowledge Graph usage in my tenant will be added to `../assets/images/` as I upload them. Until then, treat this note as the concept explanation, not a claim about a specific tenant configuration.

## Important terminology

| Term | Meaning |
|---|---|
| Knowledge Graph | SAP's representation of business objects and their relationships, used as agent context |
| Grounding | Basing an agent's reasoning in business context/data instead of generic text |
| Business context | The objects, relationships and terms that give a request its meaning |

## Useful references

- [SAP Knowledge Graph (Developer Center)](https://developers.sap.com/concepts/sap-knowledge-graph/)
- [SAP Knowledge Graph product page](https://www.sap.com/products/artificial-intelligence/knowledge-graph.html)
- [Joule Studio Developer course](https://learning.sap.com/courses/joule-studio-developer) — Knowledge Graph lesson.

## Further learning

- Next: [Testing and debugging agents](06-testing-and-debugging.md).
- Exercise: pick one request for your agent and write down every relationship the correct answer depends on. That list is your grounding checklist.
