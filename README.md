# AI Front Office by not-a-bot.ai

Set up an AI agent for your website from a conversation with Claude.

[not-a-bot.ai](https://www.not-a-bot.ai) gives your business an AI agent that answers visitors on your website, on WhatsApp and by email, and passes leads, tickets and bookings to your team. This plugin connects Claude to your not-a-bot.ai account and teaches it the jobs around that agent: filling its knowledge from your site, testing it as a visitor would, putting it on your pages, and reading what it brought in.

Say **"Set up an AI agent for my site"** and Claude takes it from there.

## What you can ask

| You say | Claude does | Skill |
| --- | --- | --- |
| "Set up an AI agent for my site" | Creates the agent from your website, checks and completes what it knows with you, tests it, sets where the leads go, and gives you the code for your pages | `set-up-agent` |
| "Put my agent on my website" | Gives you the website code and the steps for your site: any website builder, WordPress or Elementor, Google Tag Manager, a link or a QR code | `add-agent-to-website` |
| "What can't my agent answer?" | Finds the questions visitors asked that the agent could not answer and drafts the missing answers for your approval | `improve-agent-knowledge` |
| "Test my agent before we go live" | Asks the agent the questions your visitors ask, checks the answers against your knowledge and reports what to fix | `test-agent` |
| "How did my agent do this week?" | Summarises conversations, leads, subjects and quality against the period before, with three improvements | `review-agent-results` |
| "Who should I call back today?" | Lists new leads with what each person asked, and drafts follow-up messages for you to send | `follow-up-leads` |
| "Why can't Claude see my agent?" | Explains plans, test and live agents, permissions and the common errors | `not-a-bot-guide` |

## What you need

1. **A not-a-bot.ai account.** Create one at [portal.not-a-bot.ai/register](https://portal.not-a-bot.ai/register). Your first agent is free for 14 days. You do not need an agent yet: Claude can create it from your website address in about a minute.
2. **To be an admin of your organisation.** Only an organisation admin can connect an app such as Claude.
3. **For agents you already have:** agents in test mode work on every plan, live agents on the Advanced and Enterprise plans. Prices are on the [pricing page](https://www.not-a-bot.ai/pricing/).

## Install and connect

1. Add the plugin. In Claude Code, version 2.1.275 or later:

   ```
   /plugin install not-a-bot-front-office --marketplace berre74/not-a-bot-claude-plugin
   ```

   In Claude on the web or in the desktop app, add it from Claude's directory once it is listed there. Until then, add the connector by its address: Customize, Connectors, add a custom connector, `https://mcp.not-a-bot.ai/mcp`.
2. The first time Claude uses a not-a-bot.ai tool, it sends you to not-a-bot.ai. Sign in with your portal account.
3. Choose **live or test agents**, tick the agents Claude may use, and tick what it may do. With **Create new agents** ticked, Claude can build an agent for you, and you can connect before you have one. Permissions that show your visitors' personal data (conversations and leads), and the one to change which email addresses get your leads, are not ticked for you: tick them only if you want that.
4. Choose **Allow**. You are back in Claude.

You can disconnect Claude at any time in the portal, under Developers, Connected apps. The connection stops at once.

If you already added the not-a-bot.ai connector to Claude, the plugin uses that same connection: you see one set of tools, not two.

## What the plugin contains

- **A connection to the not-a-bot.ai MCP server** at `https://mcp.not-a-bot.ai/mcp` (Streamable HTTP, sign-in with OAuth). Nothing runs on your computer: the plugin has no scripts, no hooks and no local server.
- **Seven skills**, plain Markdown files in the skills folder, that tell Claude how to do each job well and when to ask you first.

### Tools Claude gets

Which tools appear depends on the permissions you ticked when you connected.

| Tool | What it does | Changes something? |
| --- | --- | --- |
| `get_me` | Shows the organisation, permissions and agents of this connection | No |
| `list_agents`, `get_agent` | Lists your agents and reads an agent's profile | No |
| `get_website_code` | Gives the code for your website, the chat link and the link for WordPress | No |
| `get_agent_readiness` | Shows what is done and what is left before the agent is ready | No |
| `update_notification_emails` | Replaces the email addresses that get the agent's leads and alerts | Yes, Claude asks first |
| `create_agent` | Creates a new agent from a website or a short description | Yes, Claude asks first |
| `ask_agent` | Sends a message to an agent and returns its answer, as a visitor would get it | Starts or continues a conversation |
| `list_knowledge_sections`, `search_knowledge` | Reads what the agent knows | No |
| `update_knowledge_section` | Replaces the text of one knowledge section | Yes, Claude asks first |
| `list_documents`, `get_document` | Lists the agent's documents and their status | No |
| `upload_document` | Adds a document to the agent's library | Yes |
| `delete_document` | Deletes a document | Yes, Claude asks first |
| `upload_product_file` | Checks or replaces the agent's product file | Yes, Claude asks first |
| `get_insights` | Reads the figures of the business report | No |
| `list_conversations`, `get_conversation` | Reads conversations (personal data) | No |
| `list_leads`, `get_lead` | Reads leads (personal data) | No |

The full reference is at [developers.not-a-bot.ai](https://developers.not-a-bot.ai/claude/).

## Privacy Policy

- The plugin itself collects nothing and stores nothing. It sends data to one service only: not-a-bot.ai, through the connection you approve.
- Claude sees only the agents and the kinds of data you ticked when you connected. Conversations and leads hold your visitors' personal data, so those two permissions are off until you turn them on.
- When Claude tests an agent, its test messages are stored as a conversation of that agent, like any other conversation, and follow the agent's retention period.
- When you let Claude change which addresses get your leads, every address you approve receives your visitors' details by email from then on.
- Every call Claude makes is in your request log in the portal, under the app's name.
- not-a-bot.ai is operated by BASOK bv, Belgium, and its platform runs in the European Union. The full policy: [www.not-a-bot.ai/privacy](https://www.not-a-bot.ai/privacy/). Terms: [www.not-a-bot.ai/terms](https://www.not-a-bot.ai/terms/).

## Good to know

- Claude proposes changes to your agent's knowledge and waits for your yes before it saves them.
- A test conversation uses tokens from the agent's monthly allowance, and an agent in test mode still does real things: if a test message leaves contact details, your team gets a real lead email.
- A new agent starts in test mode, free during your trial. If your organisation already has billing details, a new agent goes live at once on the Advanced plan and is invoiced like one you create in the portal: Claude tells you before it creates one.
- When Claude creates an agent from your website, not-a-bot.ai reads the public pages of that site.
- Creating your account, choosing a plan, going live, connecting WhatsApp or a mailbox, and changing the look of the chat happen in the portal. Claude tells you where.

## Support

- Guide for business users: [www.not-a-bot.ai/integrations/claude](https://www.not-a-bot.ai/integrations/claude/)
- Developer docs: [developers.not-a-bot.ai/claude](https://developers.not-a-bot.ai/claude/)
- Email: hello@not-a-bot.ai

## Licence

MIT. The not-a-bot.ai name and logo are trademarks of BASOK bv. Claude is a trademark of Anthropic, PBC; this plugin is made by not-a-bot.ai.
