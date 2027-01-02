---
name: add-agent-to-website
description: Get the website code of a not-a-bot.ai AI agent and explain how to put it on a website or share it another way. Use when someone asks "how do I add the agent to my site", "embed the chat", "install it on WordPress", "Elementor", "Wix", "Shopify", "Squarespace", "Google Tag Manager", "give me the embed code", or wants a link or QR code for their agent.
---

# Put the agent on a website

Get the code with `get_website_code` and give the person the exact steps for their kind of site, short and in order. Ask what the site is built with if you do not know.

You hand over the code; putting it on the site is the person's step. The one exception: you are working in the site's own source code and the person asks you to add it there. Then add it, show the change, and leave publishing to them.

## Before anything else

- The agent must exist and, for real visitors, be **live**. An agent in test mode only answers through its test link, for its admins. Going live happens in the portal: choose a plan and enter billing details.
- `get_website_code` says so itself: read `answersVisitors` and `note`, and tell the person when visitors would get no answer yet. The code can go on the site now; it starts answering when the agent goes live.
- No `get_website_code` tool, or it is refused: the same code is in the portal at portal.not-a-bot.ai, Agents, the agent's card, **Share**, **Add to website**.

## Any website: the website code

1. Choose how the chat shows. Use bubble unless the person wants something else:
   - **bubble**: a closed chat at the bottom right, with the agent's card on a desktop. The usual choice.
   - **compact**: the small round button on every screen. Good on busy pages.
   - **open**: the chat window is open when the page loads.
   - **full**: the chat fills a part of the page, for a contact or help page. Its width and height are set in the code.
2. Call `get_website_code` with that `mode`.
3. Give the person the `code` in one code block, **exactly as it came back**: every character, nothing shortened, renamed or tidied. It is long; that is normal. If you can make files, offer it as a file too.
4. They paste it just before the closing body tag of every page where the agent should appear. Most site builders have a place for this, often called custom code, footer code or embed.
5. They open the site in a private window and send a test message.

The chat loads once the page has loaded, so it does not slow the page down. Only when asked for something else, use `loadAfter`.

The colour is part of the code (`websiteColor`). To change it: the portal, Share, Add to website, **Website color**. Then get the code again and replace the old one.

## WordPress and Elementor

1. In WordPress, go to Plugins, Add New Plugin, search for **not-a-bot.ai**, install and activate.
2. Give them the agent's **chat link**: `wordpress.chatLink` from `get_website_code`.
3. In WordPress, open Settings, not-a-bot.ai, and paste the link. The plugin shows the agent's name and picture when the link is right.
4. Choose where it shows: every page, only some pages, or every page except some. For a chat inside a page, add the "not-a-bot.ai AI agent" block (block editor) or widget (Elementor), or the shortcode for other page builders.

No code and no theme changes are needed.

## Wix, Squarespace, Shopify, Webflow and other builders

Use the website code from `get_website_code`. Where to paste it:

- **Wix**: Settings, Custom code, add code to the body end, all pages.
- **Squarespace**: Settings, Advanced, Code injection, footer.
- **Shopify**: Online Store, Themes, Edit code, the theme layout file, just before the closing body tag.
- **Webflow**: Site settings, Custom code, footer code.

Menu names change over time. If the person cannot find the place, tell them to look for custom code or code injection in the site's settings.

## Google Tag Manager

Add a Custom HTML tag with the website code, with the trigger All Pages, and publish. The chat can also send its events (chat opened, new lead) to the site's own analytics, without personal data: the portal's Statistics, Tag Manager tab has a ready container to import.

## No website, or a place where code cannot go

- The agent's **chat link**, for an email signature, a social profile or a button: `chatLink` from `get_website_code`.

In the portal, the **Share** menu on the agent's card also has:

- A **QR code**, for print, a shop window, a reception desk or packaging.
- For agents on WhatsApp, the WhatsApp link and its QR code.

## When it does not show

Go through these in order:

1. Is the agent live? `get_website_code` says it in `answersVisitors`. A test-mode agent does not answer the public.
2. Is the code on the page? View the page source and search for `nab-agent-chat`.
3. Was the code pasted as text instead of code? In a site builder it must go in a code or embed field.
4. Does a consent or cookie tool block it until the visitor agrees? Then it appears after consent.
5. Is a caching plugin serving an old page? Clear the cache.

Still stuck: hello@not-a-bot.ai, with the page address.
