---
name: add-agent-to-website
description: Explain how to put a not-a-bot.ai AI agent on a website or share it another way. Use when someone asks "how do I add the agent to my site", "embed the chat", "install it on WordPress", "Elementor", "Wix", "Shopify", "Squarespace", "Google Tag Manager", "give me the embed code", or wants a link or QR code for their agent.
---

# Put the agent on a website

You cannot place the agent on a site yourself, and the tools do not return the website code. Your job is to give the person the exact steps for their kind of site, short and in order. Ask what the site is built with if you do not know.

## Before anything else

- The agent must exist and, for real visitors, be **live**. An agent in test mode only answers through its test link, for its admins. Going live happens in the portal: choose a plan and enter billing details.
- The code and the links are in the portal: portal.not-a-bot.ai, Agents, the agent's card, **Share**.

## Any website: the website code

1. In the portal, open Agents and choose **Share** on the agent's card, then **Add to website**.
2. Under "Embed the agent on your website", pick the **website colour** so the chat matches the brand, and save it.
3. Choose how the chat shows:
   - **Bubble**: a round button at the bottom right that opens the chat. The usual choice.
   - **Compact**: the small bubble, as on a phone, also on a desktop. Good on busy pages.
   - **Open**: the chat window is open when the page loads.
   - **Full**: the chat fills a part of the page, for a contact or help page.
4. Copy the code and paste it just before the closing body tag of every page where the agent should appear. Most site builders have a place for this, often called custom code, footer code or embed.
5. Open the site in a private window and send a test message.

If the colour is changed later, the code changes too: copy and paste it again.

## WordPress and Elementor

1. In WordPress, go to Plugins, Add New Plugin, search for **not-a-bot.ai**, install and activate.
2. In the portal, choose Share on the agent's card, then Add to website, WordPress, and copy the agent's **chat link**.
3. In WordPress, open Settings, not-a-bot.ai, and paste the link. The plugin shows the agent's name and picture when the link is right.
4. Choose where it shows: every page, only some pages, or every page except some. For a chat inside a page, add the "not-a-bot.ai AI agent" block (block editor) or widget (Elementor), or the shortcode for other page builders.

No code and no theme changes are needed.

## Wix, Squarespace, Shopify, Webflow and other builders

Use the website code. Where to paste it:

- **Wix**: Settings, Custom code, add code to the body end, all pages.
- **Squarespace**: Settings, Advanced, Code injection, footer.
- **Shopify**: Online Store, Themes, Edit code, the theme layout file, just before the closing body tag.
- **Webflow**: Site settings, Custom code, footer code.

Menu names change over time. If the person cannot find the place, tell them to look for custom code or code injection in the site's settings.

## Google Tag Manager

Add a Custom HTML tag with the website code, with the trigger All Pages, and publish. The chat can also send its events (chat opened, new lead) to the site's own analytics, without personal data: the portal's Statistics, Tag Manager tab has a ready container to import.

## No website, or a place where code cannot go

The same **Share** menu has:

- The agent's **chat link**, for an email signature, a social profile or a button.
- A **QR code**, for print, a shop window, a reception desk or packaging.
- For agents on WhatsApp, the WhatsApp link and its QR code.

## When it does not show

Go through these in order:

1. Is the agent live? A test-mode agent does not answer the public.
2. Is the code on the page? View the page source and search for `nab-agent-chat`.
3. Was the code pasted as text instead of code? In a site builder it must go in a code or embed field.
4. Does a consent or cookie tool block it until the visitor agrees? Then it appears after consent.
5. Is a caching plugin serving an old page? Clear the cache.

Still stuck: hello@not-a-bot.ai, with the page address.
