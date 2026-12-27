---
name: follow-up-leads
description: List and follow up the leads a not-a-bot.ai AI agent captured. Use when someone asks "show my new leads", "who contacted us today", "who should I call back", "draft a reply to this lead", "what did this person ask the agent", or wants a summary of recent leads.
---

# Follow up leads

A lead is a person who left their details with the agent so the business can come back to them. This skill shows who is waiting and helps write the follow-up. The person sends it: you never contact a lead yourself.

## Permission

Leads hold personal data, so `list_leads` and `get_lead` exist only when the person ticked "Read leads" while connecting. If those tools are missing, say so and explain how to add them: disconnect in the portal under Developers, Connected apps, connect again and tick "Read leads" (and "Read conversations" to see what was said).

## Show who is waiting

1. Call `list_leads` for the agent, newest first, for the period asked ("today", "this week"; by default the last 7 days).
2. Give a short list, most urgent first: name, what they want (`subject` and `summary`), when, the channel, and how to reach them.
3. Flag what needs attention: a lead whose email or CRM `delivery` failed (the team may never have seen it), a lead older than a day, a request with a date or deadline in it.

Keep the list to what was asked. Do not copy leads into files, tables or other tools unless the person asks, and then only the fields they need.

## Understand one lead

For a lead worth a closer look, call `get_lead`. If you may read conversations and the lead has a `conversationId`, call `get_conversation` to see what the person asked and what the agent already told them. Summarise in three lines: what they want, what they were told, what is still open.

`contentDeleted: true` means the retention period passed: the details are gone and only the record remains. Say so; nothing can bring them back.

## Draft the follow-up

Write a reply the person can send as themselves:

- In the lead's language, and in the business's tone.
- Start from what the lead asked. Do not repeat what the agent already answered: build on it.
- One clear next step: a time to call, a quote, a document, a booking link.
- Only facts you have. Do not promise a price, a date or availability that the business has not confirmed: leave a marked gap for them to fill, such as `[price]`.
- Short. An email of five to eight lines, a WhatsApp message of two or three.

Offer two versions when the tone matters. Then stop: sending it, calling, or marking it done is theirs.

## Care with personal data

- Use a lead's details only for following up that lead.
- Do not look a lead up elsewhere on the web or build a profile of them.
- If the person asks to delete a lead or a conversation, that is done in the portal; tell them where (the agent's chats, or the organisation's settings for a full deletion).
