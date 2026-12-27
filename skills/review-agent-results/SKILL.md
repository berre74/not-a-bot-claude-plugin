---
name: review-agent-results
description: Review how a not-a-bot.ai AI agent performed over a period. Use when someone asks "how did my agent do this week", "weekly review", "monthly report on my agent", "how many leads did the agent bring in", "what are visitors asking about", "is the agent worth it", or wants figures to share with a manager or team.
---

# Review an agent's results

Turn the agent's figures into a short review a business owner can act on. Numbers first, then what they mean, then what to do.

## Get the figures

1. If there are several agents and none was named, call `list_agents` and ask which, or offer one line per agent.
2. Call `get_insights` with `from` and `to` as days (YYYY-MM-DD) in the agent's time zone. "This week" is the last 7 days ending today; "this month" the last 30 unless they mean the calendar month. Keep `compare` on: the answer then holds the previous period of the same length.
3. Read `metrics`, `previous.metrics`, `series` (per day) and `unansweredQuestions`.

Conversations are counted once they were analysed, a few minutes after they go quiet. Today's last conversations may be missing: say so if the period ends today and the numbers look low.

## If you may read conversations

Only when the connection has that permission, and only as far as the review needs: call `list_conversations` for the same period, filtered by an `outcome` worth understanding (for example conversations that ended without an answer), and read two or three with `get_conversation`. Conversations hold visitors' personal data: use them to understand a pattern, and never put a visitor's name, email address or phone number in the review.

Without that permission, do the review from the figures and say that reading a few conversations would sharpen it.

## Write the review

Keep it to one screen. In this order:

1. **The headline**: one sentence. "42 conversations and 6 leads this week, up from 31 and 4."
2. **Results against the period before**: conversations, leads, quotes or bookings if any, how many conversations got their answer. Give each change as a number, not only a percentage, when the base is small: "from 2 to 4" says more than "+100%".
3. **What visitors asked about**: the top subjects.
4. **What went wrong**: the questions it could not answer, with counts, and any drop in quality or feedback.
5. **Return**, if the agent has ROI figures: value, cost and net. Say that these rest on the values the organisation set in the portal's Statistics.
6. **Three things to do**, concrete and ordered by effect. For each, say who does it: you now ("I can add these four answers to the FAQ"), or them in the portal.

Rules:

- Report the figures as given. Do not estimate a figure the tools did not return, and do not explain a change with a cause you cannot see.
- With few conversations, say that the period is too short to draw conclusions, and suggest a longer one.
- Plain words. No jargon, no hype.

## Offer the next step

- Gaps in knowledge: offer to draft the answers (the `improve-agent-knowledge` skill).
- Leads waiting: offer to list them (the `follow-up-leads` skill), if the connection may read leads.
- A recurring review: suggest asking again each week, or scheduling it if Claude can schedule tasks for them.
- A review for someone else: offer it as a short document or message they can forward.
