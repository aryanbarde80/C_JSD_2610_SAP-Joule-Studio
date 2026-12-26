# How the C_JSD_2610 assessment works

My summary of the exam format, based on the official task instructions I received. This is my own description for planning purposes — always follow the instructions SAP gives you in SAP Learning for your own attempt, since formats can change.

## Format

The certification is system-based and performance-oriented. In my attempt it had two parts:

1. **Two practical exercises in Joule Studio**
   - Build a new conversational agent (my Customer Billing Review Agent for Barton Industrial Supply — see [`../projects/customer-billing-review-agent/`](../projects/customer-billing-review-agent/README.md)).
   - Extend an existing SAP-delivered assistant (my Financial Closing Assistant extension for Stonebridge — see [`../projects/stonebridge-financial-closing-escalation/`](../projects/stonebridge-financial-closing-escalation/README.md)).
2. **An AI-powered roleplay assessment (Yoodli)** after the practical work:
   - Explain the agents you built/extended, their functionality, the requirements you implemented and your design decisions, sharing your Joule Studio screens when asked.
   - Answer questions on SAP agentic AI concepts: SAP AI Agent Hub, agent orchestration, governance, and Joule Studio's role in SAP's AI architecture.
   - Alternative offered: a recorded screen video with voice-over answering the provided questions, reviewed by SAP experts (result within 20 business days in the instructions I had).

## Order of steps

1. Activate the practice system through SAP Learning (accept the SAP AI Terms, confirm enrollment).
2. Complete both practical exercises. **Do not deploy** either solution — deployment is not required and may fail due to restricted permissions in the practice environment.
3. Return to the certification page on SAP Learning.
4. Launch the Yoodli roleplay (or record the video alternative).
5. Submit the feedback form.

## Practical details worth knowing beforehand

- The exam is conducted entirely in English, including the roleplay.
- You get one attempt. Check microphone, camera/browser settings, internet and screen-sharing before you start.
- During the roleplay you can switch your camera off; the camera is not used for evaluation.
- When creating an extension, Joule Studio may warn that the agent already has an existing extension. That concerns deployment — ignore it, do not undeploy the existing extension, and continue creating yours.

## My preparation notes

My Q&A practice notes from preparing for this format are summarised in [`../study-notes/08-agent-governance-and-observability.md`](../study-notes/08-agent-governance-and-observability.md) and in the two project write-ups. I have not reproduced the official task instructions or any exam material in this repo — this page is my own summary only.
