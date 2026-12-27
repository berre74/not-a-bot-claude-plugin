---
name: improve-agent-knowledge
description: Improve what a not-a-bot.ai AI agent knows. Use when someone asks "what can't my agent answer", "update my agent's FAQ", "my prices or opening hours changed", "add this to my agent", "the agent gave a wrong answer", "keep my agent up to date", or wants to add, replace or remove a document in the agent's library.
---

# Improve an agent's knowledge

An agent is as good as what it knows. This skill finds the gaps and fills them, with the person approving every change.

## Find what is missing

Pick the route that fits the request.

**"What can't it answer?"** Call `get_insights` (the default period is the last 30 days) and read `unansweredQuestions`: real questions visitors asked that the agent could not answer, with how often. Group near-duplicates and rank by count.

**"Something changed."** The person tells you the new fact (a price, an hour, a product, a policy). Find every place the old fact appears: `list_knowledge_sections` for the sections, `search_knowledge` for the documents.

**"It gave a wrong answer."** Ask for the question, or the conversation if you may read conversations. Ask the agent the same question with `ask_agent` to see the answer and its `sources`, then find the text behind it. The cause is usually one of: the fact is missing, it is out of date, two places disagree, or a document says something the sections contradict.

**"Check it against my website."** Read the site with your own web tools and compare it with the sections. List what the site says that the agent does not know, and what the agent says that the site no longer does.

## Propose, then save

1. Call `list_knowledge_sections` and keep each section's `version`.
2. Draft the change. Rules:
   - Facts only, from the person, their site or their documents. Mark anything unsure as `[to confirm]`. Never fill a gap with a guess: an agent that states a wrong price is worse than one that says it will ask a colleague.
   - Put each fact in one place. If the FAQ and another section both state it, make them agree or keep it in one.
   - FAQ entries: the question as visitors ask it, then a direct answer of one to three sentences, in the agent's language.
   - Keep the rest of the section word for word. You are editing, not rewriting.
3. Show the person what will change: the section, the old text and the new text, or the new entries. Wait for a yes.
4. Save with `update_knowledge_section`, sending the complete new text of the section and the `version` you read. This replaces the whole section. A section holds at most 20,000 characters.
5. A `version_conflict` means someone or something changed the section since you read it (the portal, or the website auto-update). Read it again, apply your change to the new text, and show the person again before saving.

## Check the change worked

Ask the agent the question again with `ask_agent`. It uses the new text from its next message. Report the before and after in one line each.

## Documents

- `list_documents` shows the library, with each file's status.
- `upload_document` adds a file (PDF, Word, Excel, PowerPoint, text, CSV, pictures; at most 10 MB). Plans limit the number: Basic 1, Advanced 3. A file with the same name is refused: to replace one, ask first, then `delete_document` the old one and upload the new one.
- `delete_document` cannot be undone. Name the file and ask before every delete.
- Tags: `downloadable` lets visitors download the file from an answer; `hidden` keeps it out of the sources shown under an answer.

Prefer a knowledge section for short facts that change (hours, prices of a few services) and a document for long reference material.

## Product file

For agents with the product matcher, `upload_product_file` replaces the product CSV. Always run it with `dryRun: true` first, show the summary, warnings and errors, and upload for real only after the person agrees.

## If the agent is updated from the website automatically

Some agents refresh sections from the organisation's website on a schedule. A change you save to such a section may be overwritten at the next refresh. If a section keeps reverting, tell the person to fix the fact on the website itself, or to change the auto-update in the portal.
