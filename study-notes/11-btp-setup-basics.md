# BTP setup basics for Joule Studio learners

## Overview

You do not need to become a BTP administrator for C_JSD_2610, but you do need to enable Joule Studio and understand what you enabled. This note is the “what is it for” level — the level the exam and the practical work actually test.

> Setup steps change between editions and tenants. Always follow the current official page for your edition (links below) and treat this note as orientation, not a substitute runbook.

## Key concepts

- **Global account:** your organisation's top-level BTP account. Boosters and subscriptions start here.
- **Booster:** a guided flow that provisions/configures a service for you. “Setting Up Joule” is the booster path documented for enabling Joule/Joule Studio in many setups.
- **Subaccount:** the working container where entitlements, subscriptions and destinations live. Most day-to-day setup happens here.
- **Entitlement:** permission/quota to use a service plan in a subaccount. No entitlement, no service — most “why is it missing?” answers start here.
- **Destination:** stored connection details (URL, authentication) another service uses to reach a system. Integrations depend on these being right.
- **Classic edition vs newer Studio:** setup differs. The classic edition setup (SAP Build booster flow) is documented separately from the newer Studio. Confirm your edition first.

## How it works — orientation sequence

1. Confirm edition and tenant type (course/practice system vs own BTP trial/account).
2. Open the official setup page for that edition (links below).
3. Follow the booster/subscription steps exactly as documented for your account type; note each screen where a choice appears.
4. Verify enablement by opening Joule Studio itself — a completed wizard is not proof the environment loads.
5. Log: edition, account type, steps taken, and any entitlement/destination you had to touch.

## Practical example

In course/practice setups (including certification practice systems), activation often happens through SAP Learning enrollment rather than your own BTP account. In your own BTP account, the booster path applies. Knowing which situation you are in — before following anyone's screenshots — is half the battle. My exam-format summary covers the practice-system route: [`../preparation/how-the-exam-works.md`](../preparation/how-the-exam-works.md).

## Important terminology

| Term | Meaning |
|---|---|
| Booster | Guided provisioning flow in BTP |
| Subaccount | Container for entitlements, subscriptions and destinations |
| Entitlement | Right/quota to use a service plan |
| Destination | Stored connection + authentication details for another system |

## Useful references

- [Joule Studio documentation](https://help.sap.com/docs/joule-studio)
- [Set up Joule Studio, classic edition](https://help.sap.com/docs/joule-studio-classic/joule-studio-classic-edition/set-up-joule-studio)
- [Getting Started with Joule Studio, classic edition (course)](https://learning.sap.com/courses/getting-started-with-joule-studio-classic-edition)
- [SAP Discovery Center — Set Up Joule Studio mission](https://discovery-center.cloud.sap/missiondetail/4651/4940/)

## Further learning

- Exercise 1 in [`../hands-on-exercises/01-orientation.md`](../hands-on-exercises/01-orientation.md) starts here: edition first, screens second, building third.
- Question to keep: for each setup step, can I say what it *enables*? If not, re-read that step's official page before continuing.
