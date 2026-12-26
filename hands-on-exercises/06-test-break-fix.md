# Exercise 6 — Test, break, fix

The exercise that teaches the most per hour. Break your agent on purpose, then fix the right layer.

## Steps

1. Write three test requests: happy path, edge case, and should-refuse-or-escalate.
2. Run all three. For each, record expected vs actual and check Traces.
3. For every failure, classify it: routing, instructions, tool/data, or infrastructure (sandbox/logs).
4. Fix one failure at a time and re-run the identical request.
5. If Preview fails to start, debug the sandbox first (Logs/Traces, dependencies, configuration, mock data) before touching agent logic.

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

Three logged tests with verdicts; at least one classified failure and a verified fix.

## References

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)
- [Developing with Joule Studio (Web UI)](https://help.sap.com/docs/joule-studio/joule-studio/developing-with-joule-studio-web-ui)
