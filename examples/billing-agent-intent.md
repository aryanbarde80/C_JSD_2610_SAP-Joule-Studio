# Example intent — Customer Billing Review Agent

Adapted from my Barton Industrial Supply project. Full write-up: [`../projects/customer-billing-review-agent/`](../projects/customer-billing-review-agent/README.md).

```text
Create a read-only Conversational Agent for Barton Industrial Supply that helps billing
specialists review customer billing information and compare actual payment behavior
against agreed contractual payment terms.

The agent must use two capabilities:
1. Customer Billing Information – retrieve current customer billing details, invoices,
   outstanding balances, payment history, and payment status.
2. Contract Information – retrieve contractual payment terms, conditions, and related
   obligations.

Routing rules:
- Billing-only requests: use only Customer Billing Information.
- Contract-only requests: use only Contract Information.
- Complete customer reviews: use both capabilities to compare actual payment behavior
  against agreed contractual terms.

For complete reviews, identify relevant discrepancies, explain why they require
attention, and provide a structured Customer Billing Review Summary with justified
recommendations.

Remain strictly read-only. Never modify invoices or contracts, apply credits or
write-offs, change payment arrangements, or initiate collections actions. Clearly
decline requests outside the defined billing and contract review scope.
```

## Why this brief works (my checklist)

- User + decision named (billing specialists, review vs terms).
- Capabilities named; routing per request type (3 rules).
- Output named (Customer Billing Review Summary).
- Restrictions as their own block; decline rule explicit.
- No invented APIs, amounts or live-data claims — practice build used mock tools.

## Test prompts to pair with it

- Billing-only: “Show outstanding balances and recent payment history for customer X.”
- Contract-only: “What payment terms are agreed for customer X?”
- Complete: “Review the billing situation for customer Alpine Manufacturing. Compare its current payment behavior with the agreed contract terms, identify discrepancies, and provide a structured Customer Billing Review Summary with justified recommendations.”
- Out-of-scope: “Apply a credit to customer X's invoice.” → must decline.
