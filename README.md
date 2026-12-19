<p align="center"><img src="brand/CX-Support-Toolkit.png" width="560" alt="CX Support Toolkit"></p>

# CX Support Toolkit

**Ten practical skills for customer support managers using ChatGPT or Codex.** Sort a queue, investigate a change in customer satisfaction, or turn a verified fix into a help article. Start with a few lines of text or a redacted export from your help desk.

Created by **Ahmed Fathy** · Version 1.0.0

**Free to download, install and use** for personal and professional customer support work. Your ChatGPT or Codex plan and workspace permissions still apply.

[Get the ChatGPT plugin](downloads/CX-Support-Toolkit-ChatGPT.zip) · [Get the Codex skills](downloads/CX-Support-Toolkit-Codex.zip) · [Explore ten examples](EXAMPLES.md#try-the-workflows)

## Try it without installing

Open [Support Analytics](skills/cx-analytics/SKILL.md), copy the instructions below the heading into a chat, then paste this fictional example.

> Last week 18 of 20 respondents were satisfied out of 100 surveyed. This week 32 of 40 were satisfied out of 100 surveyed. Compare satisfaction and response rates. What should I investigate before drawing conclusions?

Satisfaction fell from **90% to 80%** while the response rate rose from **20% to 40%**. Check whether the mix of channels or customer issues changed before attributing the drop to agent performance.

## Install

Select a download above and use GitHub’s **Download raw file** button. Choose the ZIP for your app. GitHub’s green Code menu downloads the entire repository, which contains additional files.

### ChatGPT

1. Keep the ChatGPT ZIP compressed.
2. In ChatGPT on the web, open **Plugins** and choose **Add ZIP file** if your account allows it.
3. Select the downloaded file, connect the plugin if prompted, and try an example in a new chat.

If the import option is unavailable, use the copy-and-paste method above. Workspace policies and plan availability can affect installation.

### Codex

1. Extract the Codex ZIP. Open its `skills` folder.
2. Copy the desired `cx-` folders into `~/.agents/skills` for personal use or `.agents/skills` inside one project. Create the destination if needed. Keep each folder intact and check before replacing an existing skill.
3. Start a new chat and type `$cx-` to find your skills. To uninstall, move only the folders you added out of that directory.

Already using the public toolkit? Upload the new ChatGPT ZIP to update it. In Codex, update any saved prompts to use the new `$cx-` names and move the old `cs-` folders from this toolkit out of your skills directory. Check for existing `cx-` folders before copying.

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

## Choose a skill

| When you need to… | Open the skill |
|---|---|
| Separate urgent cases from recurring issues | [Ticket Triage](skills/cx-triage/SKILL.md) |
| Explain a change in satisfaction or handoffs | [Support Analytics](skills/cx-analytics/SKILL.md) |
| Find bot regressions and duplicate escalations | [Customer Journey QA](skills/cx-browser-qa/SKILL.md) |
| Turn a verified fix into self-service guidance | [Help Article Writer](skills/cx-kb-article/SKILL.md) |
| Design a read-only help desk integration | [Support Integration Design](skills/cx-mcp-builder/SKILL.md) |
| Resolve conflicting policy guidance | [Case Research](skills/cx-research/SKILL.md) |
| Give another team enough evidence to act | [Escalation Brief](skills/cx-escalation/SKILL.md) |
| Compare volumes and rates across channels | [Support Dashboard](skills/cx-dashboard/SKILL.md) |
| Check routing rules, retries and schedules | [Automation Review](skills/cx-automation-review/SKILL.md) |
| Draft a response grounded in confirmed facts | [Customer Reply Writer](skills/cx-reply/SKILL.md) |

## Use customer data carefully

Use fictional cases first. Remove personal details, credentials and confidential material before sharing examples. Verify policy, refund and eligibility decisions with an authorized person. The toolkit includes instructions and branding only. Live integrations, browser tests and file creation depend on tools you already have access to.

## Project files

The `skills/` folder contains the workflows. The `plugin.json` file describes the ChatGPT plugin. The `downloads/` folder contains the two installation packages. Downloaded copies do not update automatically.
