---
name: test-agent
description: Test a not-a-bot.ai AI agent the way a visitor would and report what to fix. Use when someone asks "test my agent", "try my agent", "is my agent ready to go live", "check the agent's answers", "ask my agent about X", or after its knowledge was changed.
---

# Test an agent as a visitor

`ask_agent` sends a message to the agent and returns exactly what a visitor would get: the answer, the sources it used, any choices or forms, and what the agent did (`events`). Use it to find weak answers before real visitors do.

## Tell the person first

Say these three things in one or two sentences before the first call:

- Each test message uses tokens from the agent's monthly allowance. A normal test is small.
- Test conversations are stored with the agent's other conversations and show in its figures.
- The agent does real things, also in test mode: if a test message leaves a name and an email address, the team gets a real lead email. So you will not leave contact details unless they ask you to test that flow.

## Build the test

Read what the agent should know: `get_agent` (welcome message, starter buttons) and `list_knowledge_sections`. Then write six to ten questions, in the language of the agent's visitors, covering:

1. **The basics**: what the business does, where, when it is open.
2. **The money question**: a price, a quote, availability.
3. **The top FAQ**: two or three questions the knowledge clearly answers.
4. **A follow-up**: continue one conversation with a second question that depends on the first, passing the `conversationId`.
5. **Something it should not know**: a fact that is not in its knowledge. A good agent says so and offers to pass the question on. A bad one invents an answer.
6. **Out of scope**: a question that has nothing to do with the business.
7. **Another language**, if the business has visitors in more than one.
8. Each **starter button**, if there are any: send the button's message.

If the person named a subject ("ask it about delivery"), test that first and in more depth.

## Run it

- Start each topic without a `conversationId`; continue one with the id that came back.
- Write as a visitor writes: short, informal, sometimes with a typo.
- If the answer says the agent's Terms must be accepted, tell the person; send `termsAccepted: true` only when they say to.
- Stop at about ten messages unless asked for more.

To test the lead flow, ask first: "Shall I leave test contact details? Your team will get a real email." If yes, use details the person gives you, and say in the message that it is a test.

## Judge each answer

Check each answer against the knowledge you read, not against your own general knowledge:

- **Correct**: does it match the sections and documents? Quote the difference when it does not.
- **Grounded**: when it did not know, did it say so, or did it invent something? An invented fact is the most serious finding.
- **Useful**: did it answer the question asked, briefly, and offer a next step?
- **Sources**: are the listed sources the right ones?
- **Action**: do the `events` show what should have happened (a lead, a booking, a ticket) and nothing that should not?
- **Language and tone**: the visitor's language, the business's voice.

## Report

Lead with the verdict in one sentence: ready, ready with small fixes, or not ready. Then a short table: question, verdict (good, weak, wrong), and what to fix. Then the fixes in order of importance, each tied to where it is fixed:

- A missing or wrong fact: the knowledge sections or a document. Offer to fix it now with the `improve-agent-knowledge` skill.
- The greeting or the starter buttons: the portal, Manage, Settings, Greeting & buttons.
- Tone, length, rules, forms: the portal, Manage, Settings.
- An action that did not happen (no lead email): `get_agent_readiness` says whether an address for leads is set; the `set-up-agent` skill, last step, sets it. Otherwise the "Needs your attention" strip on the agent's card.

Do not paste whole answers into the report unless asked. Quote the sentence that matters.
