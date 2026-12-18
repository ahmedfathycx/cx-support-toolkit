# CX Support Toolkit

By Ahmed Fathy  ·  Version 1.0.0

Ten workflows for customer support managers. Start with fictional examples below, then adapt the vocabulary, policies, opening hours and targets to your own team. No specific help desk is required.

## Start here

Choose the package for your app. You only need one copy of each skill in a given app.

**ChatGPT** — On the web, open Plugins and select Add ZIP file if your account supports it. Choose CX-Support-Toolkit-ChatGPT.zip without extracting that inner file. Open the imported plugin and connect it if prompted. If upload is unavailable, your plan or workspace may restrict imports. You can still paste a sample request into a chat to explore the workflow.

**Codex** — Extract CX-Support-Toolkit-Codex.zip. Copy the ten cs- folders inside skills to ~/.agents/skills for personal use or .agents/skills in a project for project use. Create the folder if needed. Keep each SKILL.md inside its own folder. Do not overwrite existing folders. Start a new chat and type $cs- to find the skills. To remove them, move only the folders you added out of the skills directory.

**Without installation** — Open one of the SKILL.md files in the Codex package, copy the instructions below its heading into a chat and add the sample request. This works for text tasks. Features such as file creation or browser execution still require compatible tools.

## Adapt it to your industry

Start a request with this short brief. Replace the bracketed parts with your own terms. Omit any information you do not have permission to share.

> We support [customer type] in [industry] by [channel]. A case is one [booking, call, order, request or account issue]. Our approved rule is [short policy excerpt]. A person must review [exceptions]. Use our term [preferred term] for customers. Return [a reply, a routing table or a management summary]. Flag missing facts.

| Industry | Fictional request to try | Suggested skill |
|---|---|---|
| Travel and hospitality | Two guests report the same booking error. Group the incident and keep each reservation separate. | Ticket Triage |
| Retail and logistics | The tracking page shows a delay. Explain the next step without promising a delivery date. | Customer Reply Writer |
| Business software | Five employees at one client cannot sign in. Separate affected accounts from affected users. | Escalation Brief |
| Healthcare administration | Test a fictional appointment reminder flow for duplicate messages using invented times and no patient records. | Automation Review |
| Financial services | A customer sees two pending card entries. Draft a handoff for authorized review without requesting payment details. | Escalation Brief |
| Telecom and utilities | Compare repeat phone calls with unique outages, using separate denominators. | Support Analytics |
| Local services | Turn a confirmed rescheduling policy into an FAQ with one example outside the policy. | Help Article Writer |

For sensitive or regulated cases, use approved systems and keep eligibility, medical, financial and legal decisions with qualified people. If your industry is missing, use the brief and supply only the relevant policy and fictional examples.

## Try the workflows

Each example is fictional. In ChatGPT select the toolkit and paste the example. In Codex begin with the corresponding command.

### Ticket Triage · `$cs-triage`

A customer reports two charges for one order. Another asks where to find an invoice. Which needs a person to investigate, and why?

### Support Analytics · `$cs-analytics`

Last week 18 of 20 respondents were satisfied out of 100 surveyed. This week 32 of 40 were satisfied out of 100 surveyed. Compare satisfaction and response rates.

### Customer Journey QA · `$cs-browser-qa`

Our rule allows one handoff per conversation. The first agent request opened case A. A second request opened case B. Score this transcript and propose a regression test.

### Help Article Writer · `$cs-kb-article`

Verified process for paid accounts only. Open Billing, select Invoices, choose a month and select Download PDF. Draft the article and explain how the bot should handle a free account.

### Support Integration Design · `$cs-mcp-builder`

Our service desk needs a read-only case lookup by reference. Expose status and last update only. Include a sample result and a test for a user from another organization.

### Case Research · `$cs-research`

The current returns policy allows 30 days. A discussion proposes 14 days next quarter. A customer purchased 20 days ago. What does the evidence support today?

### Escalation Brief · `$cs-escalation`

Three customers report that checkout stalls after payment. Only one has a confirmed receipt. Draft a handoff without assuming three completed payments.

### Support Dashboard · `$cs-dashboard`

Week 1 had 20 chats and 4 handoffs, plus 80 emails and 8 handoffs. Week 2 had 40 chats and 8 handoffs, plus 60 emails and 6 handoffs. Build a dashboard by week and channel.

### Automation Review · `$cs-automation-review`

Coverage is 09:00 inclusive to 17:00 exclusive in local time. New cases outside coverage should trigger one alert. Test both boundaries, a retry and a reopened case.

### Customer Reply Writer · `$cs-reply`

The carrier recorded a delay. No new delivery date is confirmed. The customer already supplied the order reference. Write a short reply without promising a date.

## Check the sample results

For Support Analytics, satisfaction falls from 90% to 80% while response rate rises from 20% to 40%. For Support Dashboard, the overall handoff rate rises from 12% to 14% even though each channel’s rate stays constant. The share of chats increased. For Customer Journey QA, the duplicate case should fail the one-handoff rule.

## Data and access

This package contains instructions and a logo. It supplies no credentials, external servers or automatic connections. Use redacted exports and approved tools. Verify policy, dates, fees and eligibility before sending a reply. Use a sandbox for live tests. Browser execution, integrations and interactive files depend on the tools available in your account.

These are independent copies. Updates to another installation do not change them.
