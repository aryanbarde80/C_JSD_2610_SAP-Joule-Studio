# Stonebridge Financial Closing Escalation Extension

An extension I built in SAP Joule Studio on top of the existing SAP-delivered **Financial Closing Assistant**, adding Stonebridge-specific escalation rules for period-end closing.

Stonebridge Equipment Group is an industrial equipment manufacturer operating across multiple legal entities. Its finance team runs a period-end close with hundreds of interdependent tasks, reconciliations and document postings, coordinated through the Financial Closing Assistant. What the delivered assistant did not have was Stonebridge's own rules for spotting critical closing issues early and prioritising them before they threatened reporting deadlines.

## Project overview

- **Base agent:** Financial Closing Assistant (SAP-delivered, found in the Agent Catalog)
- **What I added:** A company-specific extension that identifies and prioritises critical closing issues
- **Goal:** Reduce the time to identify and escalate critical closing issues from two hours to 15 minutes
- **Mode:** Strictly read-only and advisory. No deployment (deployment was not required for the assessment and can fail in the restricted practice environment).

## Business problem

During period-end closing, a small number of issues matter much more than the rest: a large posting error, a task about to miss the deadline, or an overdue task blocking everything downstream. Finding those by scanning hundreds of closing tasks manually is slow — about two hours in this scenario — and by the time someone spots them, the deadline is usually the thing they are now fighting.

## Solution architecture

The extension does not replace the Financial Closing Assistant. It adds an escalation layer on top and preserves the assistant's existing capabilities.

| Layer | Role |
|---|---|
| Financial Closing Assistant (delivered) | Coordinates and monitors period-end closing activities |
| My extension | Applies Stonebridge escalation rules, prioritises issues, recommends next steps |
| Human finance team | Acts on the recommendations; the extension never posts, approves or modifies anything |

## Escalation rules I implemented

Three conditions, checked against closing tasks and documents:

1. **High-value posting errors — Critical – Immediate Action Required**
   Closing documents with posting errors involving amounts exceeding **€100,000**.
2. **Close deadline proximity — Urgent – Deadline Imminent**
   Incomplete closing tasks with fewer than **four hours** remaining before the official period-end deadline.
3. **Overdue task escalation — Flag – Schedule Risk**
   Closing tasks that have passed their scheduled completion time *and* are blocking downstream dependencies.

If multiple rules apply to the same item, all applicable conditions are reported — an item does not get quietly downgraded to a single label.

## Expected output

A consolidated closing escalation summary, prioritised in this order: **Critical → Urgent → Flag**. Each entry includes:

- the relevant task or document reference,
- the escalation reason (which rule fired), and
- recommended next steps.

## Guardrails

- Strictly read-only: the extension must not post documents, complete tasks, approve entries, or modify the closing schedule.
- All recommendations stay advisory.
- The Financial Closing Assistant's existing capabilities are preserved unchanged.

## How I built it (steps I followed)

1. Opened Joule Studio and located the Financial Closing Assistant in the Agent Catalog (browsing the agent list directly if search did not return it).
2. Started creating an agent extension for it. Joule Studio may warn that the agent already has an existing extension — that warning is about deployment and can be ignored; I did not undeploy the existing extension or modify it.
3. Defined the extension intent: identify and prioritise critical closing issues while preserving the assistant's existing functionality. Business goal stated during setup: cut identification/escalation time from two hours to 15 minutes.
4. Answered Joule Studio's follow-up questions from the business scenario as they came up.
5. Made sure the requirements carried all three thresholds: the €100,000 posting-error threshold, the four-hour deadline threshold, and overdue tasks blocking downstream dependencies.
6. Generated and reviewed the Product Requirements Document (PRD) to confirm the escalation rules and read-only restrictions were represented correctly.
7. Generated the solution specification and reviewed the proposed extension capabilities.
8. Generated the agent extension solution, including the company-specific closing escalation instructions.

## Tools and integrations

_To fill in from my own build: the capabilities/tools the generated extension used in the practice system, as shown in my Traces/Logs. I am not listing integrations I did not verify._

## Testing

_To fill in from my own Preview runs: which closing items I tested against each rule, and how the Critical → Urgent → Flag ordering came out. My screenshots go in `../../assets/images/`._

## Key learnings

- Extending beats rebuilding when SAP already delivers the base agent. The custom value sits in the rules layer — thresholds, priorities, wording — not in recreating the assistant.
- Governance changes shape: you now govern the delivered base *plus* your extension, including compatibility and regression testing, instead of one fully custom solution.
- Thresholds belong in the requirements *and* the PRD review. If the €100,000 / four-hour rules are not visible in the generated PRD, the build is not done, whatever the screens say.
- “Identify all applicable conditions” is easy to say and easy to get wrong. It is worth an explicit test case where two rules fire on the same item.

## Testing log

Detailed test cases: [testing-log.md](testing-log.md).

## Screenshots

_To fill in as I upload them — my own Joule Studio screens (Agent Catalog, extension intent, PRD, generated solution, Preview)._

## References

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)
- [Agents — Joule Studio](https://help.sap.com/docs/joule-studio/joule-studio/agents)
- [SAP Discovery Center — Extend Agents with Joule Studio](https://discovery-center.cloud.sap/missiondetail/6362/)
