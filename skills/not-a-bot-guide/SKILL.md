---
name: not-a-bot-guide
description: Answer questions about how not-a-bot.ai works with Claude and fix connection problems. Use when someone asks "what is not-a-bot.ai", "what does it cost", "which plan do I need", "why can't Claude see my agent", "how do I connect or disconnect", "what can Claude do with my agent", or when a not-a-bot.ai tool returns an error such as plan_without_api, live_agent_needs_live_key, test_agent_needs_test_key, missing_scope, version_conflict, generation_failed, token_budget_exhausted or rate_limited.
---

# not-a-bot.ai with Claude: how it works

Use this to answer questions accurately and to get a stuck person moving. For anything not covered here, say you are not sure and point to www.not-a-bot.ai or hello@not-a-bot.ai. Do not guess at features or prices.

## What it is

not-a-bot.ai is a platform for AI agents that answer a business's customers on its website, on WhatsApp and by email, in the customer's language, from the business's own knowledge and documents. The agent can also act: pass a lead to the team, create a ticket, book an appointment, make a first quote. The business manages it in a self-service portal at portal.not-a-bot.ai. The company is Belgian (BASOK bv) and the platform runs in the European Union.

Say "AI agent". The product is not a generic chatbot, and the people who chat with it are told they talk to an AI agent.

## Plans, per agent per month, excl. VAT

| | Basic | Advanced | Enterprise |
| --- | --- | --- | --- |
| Price | €19 | €49 | from €249 |
| Documents | 1 | 3 | larger library |
| Use a live agent from Claude | no | yes | yes |
| Use an agent in test mode from Claude | yes | yes | yes |

The first agent is free for 14 days. Prices can change: www.not-a-bot.ai/pricing has the current list.

## Test mode and live

- A new agent, whether made in the portal or by Claude with `create_agent`, is in **test mode** while the organisation has no billing details: only its admins reach it, through a test link. It goes **live** in the portal once a plan and billing details are set.
- Once the organisation has billing details, a new agent goes live at once on the Advanced plan and is invoiced. Always say this before creating an agent for such an organisation.
- When connecting Claude, the person chooses **live agents** or **test agents**. One connection holds one kind. To work with the other kind, connect again.
- Every organisation can also create a free **sandbox agent** in the portal under Developers: a practice agent with a fictional coffee company, always in test mode.

## Connecting, permissions, disconnecting

- Only an **organisation admin** can connect. They sign in at not-a-bot.ai, choose live or test, tick the agents, tick the permissions, and choose Allow.
- Permissions: list agents (with their website code and checklist); create new agents; change which email addresses get the leads and alerts; talk to agents; read insights; read knowledge and documents; change knowledge and documents; upload product files; read conversations; read leads. The last two show visitors' personal data and are never ticked by default. "Create new agents" is ticked for an organisation that has no agent yet, and otherwise left for the admin to tick: with it, Claude can be connected before any agent exists. Changing the email addresses is never ticked by default, because leads are personal data.
- Claude sees a tool only if its permission was ticked. A missing tool almost always means a permission that was not ticked.
- To change agents or permissions: disconnect in the portal (Developers, Connected apps) and connect again.
- Disconnecting stops access at once.

- A connection keeps the permissions it was made with. One from before 27 December 2026 cannot create agents, and one from before January 2027 cannot change where the leads go: connect again and tick the permission.

## What Claude can and cannot do

**Can**: create a new agent from a website or a short description; list agents and read their profile; give the website code, the chat link and the link for WordPress; show what is left before the agent is ready; change which email addresses get the leads and alerts, when allowed; talk to an agent as a visitor; read and replace knowledge sections; list, upload and delete documents; check and replace the product file; read the business figures; read conversations and leads when allowed.

**Cannot, the portal does these**: create the account; delete an agent; change the plan or go live; change the greeting, starter buttons, colours, voice or avatar; connect WhatsApp, a mailbox, a calendar or a CRM; change tools, rules or retention; manage users. Putting the code on a website is the person's step.

## Errors and their fix

| What comes back | What it means | Fix |
| --- | --- | --- |
| A sign-in request, or 401 | Not connected, or the connection ended | Connect again |
| No agents listed | No agent was ticked, or none of the chosen kind exists | Connect again and tick agents; check live or test |
| `plan_without_api` | The agent is live on the Basic plan | Upgrade the agent to Advanced in the portal's Billing, or work with it in test mode before it goes live |
| `live_agent_needs_live_key` | The connection is for test agents, the agent is live | Connect again and choose live agents |
| `test_agent_needs_test_key` | The connection is for live agents, the agent is in test mode | Connect again and choose test agents |
| `create_agent` answers `test_agent_needs_test_key` | New agents of this organisation start in test mode, and the connection is for live agents | Connect again and choose test agents |
| `create_agent` answers `live_agent_needs_live_key` | The organisation has billing details, so a new agent goes live (and is invoiced), and the connection is for test agents | Confirm they want a paid agent, then connect again and choose live agents |
| `feature_not_available` on `create_agent` | The admin who connected is no longer an admin, or this way of creating is not offered | An admin connects again, or creates the agent in the portal |
| `generation_failed` | The website could not be read or the agent could not be written. Nothing was created | Try once more, then create from a description |
| `handle_taken` | Another agent has the handle that was asked for | Leave the handle out, or choose another |
| `missing_scope`, or a tool is absent | The permission was not ticked | Connect again and tick it |
| `not_found` | The agent or record does not exist, or is not part of this connection | Check the name with `list_agents` |
| `version_conflict` | The section changed since it was read | Read it again, reapply the change, ask again, save |
| `document_limit_reached` | The plan's number of documents is used | Delete one (ask first) or upgrade |
| `document_exists` | A file with that name is already there | Delete the old one first (ask), or use another name |
| `rate_limited` | Too many calls in a minute | Wait for the time given, then continue; do not retry in a loop |
| `token_budget_exhausted` | The agent used its monthly token allowance | It answers again next month, or when an admin raises it; a higher plan has more |

Every error carries a `requestId`. Give it to the person when they contact support.

## Where things are in the portal

- Agents: the list of agent cards. Each card has **Open chat**, **Share** (chat link, QR codes, Add to website) and **Manage**.
- Manage: Overview with the "Get your agent ready" checklist, Results (Business report), Knowledge (Knowledge & Answers, Document Library), Settings (Greeting & buttons, Agent settings), Connections.
- Billing: plans per agent, billing details, invoices.
- Developers: API keys, Connected apps, the sandbox agent, logs.
- Settings: account, sign-in methods, closing the account.

## Help

- Guide: www.not-a-bot.ai/integrations/claude
- Developer docs: developers.not-a-bot.ai
- Email: hello@not-a-bot.ai
