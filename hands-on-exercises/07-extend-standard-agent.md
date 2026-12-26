# Exercise 7 — Extend a standard agent

Practise the extension pattern: delivered base stays intact, your layer adds the company-specific behaviour.

## Steps

1. Locate a delivered agent in the Agent Catalog and note what it already does.
2. Start creating an extension. If warned about an existing extension, note the warning — do not undeploy anything.
3. Write the extension intent in three lines: base behaviour preserved, my addition, my guardrail (usually read-only).
4. State the business goal and any thresholds the scenario requires, in numbers.
5. Generate the PRD and check your rules are really in it. Then generate the solution and test in Preview, including one check that base behaviour still works.

## Log template

Copy into your exercise log (see the index in [README.md](README.md)):

- Date:
- Environment/tenant type:
- What I did:
- What worked:
- What broke / surprised me:
- Screenshot: `assets/images/...` (link)
- One thing I would do differently:

## Done when

PRD reviewed against your rules; one regression check logged; extension intent saved.

## References

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)
- [Developing with Joule Studio (Web UI)](https://help.sap.com/docs/joule-studio/joule-studio/developing-with-joule-studio-web-ui)
