---
name: set-up-corinaai
description: Set up a team's CorinaAI AI agent. Use when the person wants to start with CorinaAI, connect a channel, add the website chat to their site, add knowledge from their site or docs, create procedures, or turn the AI agent on.
---

# Set up CorinaAI

1. Call `list_teams`. If the person is on no team, ask what to name their team, then call `create_team`. If they are on several teams, ask which one, and send its ID as `team_id` in every call.
2. Call `get_team` to see what's done. Skip any step that's already done.
3. Work through the steps in this order, one at a time. Before each change, say what you'll do and wait for a yes.
   1. **Connect a channel:** `connect_email` returns a sign-in link for the mailbox. For the website chat, follow "Add the website chat to the site".
   2. **Add knowledge:** follow "Add knowledge from the site".
   3. **Create procedures:** use the `write-a-procedure` skill.
   4. **Set the tone and rules:** `set_tone` and `add_rule`. A rule is one thing the AI agent must never say or do.
   5. **Turn it on:** `set_procedure_on` for each procedure, and `set_channel_on` for each channel. Customers get answers straight away, so confirm first.
4. Finish with what's on, what's off, and what's still to do.

## Add the website chat to the site

1. Call `save_website_chat`. In `websites`, list each domain the chat loads on, without `https://`. To test on the person's computer, also list `localhost` with the port, such as `localhost:3000`.
2. Call `get_team` and read the website chat's `key`. The code to add is:

   ```html
   <script src="https://server.corinaai.com/chat/widget.js" data-chat-key="KEY" async></script>
   ```

3. If you can read the site's code, find how the site is built before you add the tag. Read the package file, the config files and the folder layout; don't guess. The tag goes in the one place that every page shares, just before `</body>`:

   | Site | Where the tag goes |
   | --- | --- |
   | Next.js, App Router | The root `app/layout` file, as a `next/script` `Script` with `strategy="afterInteractive"` and the `data-chat-key` prop |
   | Next.js, Pages Router | `pages/_app`, as a `next/script` `Script` |
   | Astro, Nuxt, SvelteKit, Remix | The root layout or the app's HTML template |
   | Vite, Create React App, plain HTML | `index.html`, or each HTML page when there is no shared one |
   | Docusaurus, Fumadocs, VitePress, MkDocs | The site config's scripts or head setting |
   | WordPress, Shopify, Webflow, Wix, Squarespace, Google Tag Manager | The platform's custom code or theme footer setting. Give the person the tag and the exact menu path; you can't paste it for them |

   If the site sets a Content Security Policy, allow `https://server.corinaai.com` in it.
4. If you can't read the site's code, give the person the tag and say where it goes.
5. Show the change and wait for a yes before you edit a file. Don't commit or deploy unless the person asks.
6. The chat loads only after `set_channel_on` turns the `chat` channel on. Turn it on in the "Turn it on" step, then ask the person to open the site and check that the chat shows.

## Add knowledge from the site

The AI agent answers only from the team's knowledge. Find where the business's information lives, then add each kind the way that fits:

1. **A documentation or help website:** look for a docs folder, a docs link in the site's menu, or a `docs.` or `help.` address. Call `set_up_documentation` with its address. A team has one documentation website, and the team's plan sets how many times it can be read, so confirm the address first.
2. **Information written into the site itself:** FAQs, pricing, opening hours, policies, shipping and returns, and contact details that sit in the site's pages, components or content files. Read them from the code, or from the live pages when you can't read the code. Write each subject as one Markdown file in plain words, with no markup or code from the site, and add it with `add_file`. Name the file for its subject, such as `pricing.md`. The team's plan sets how many files it can have, so put related facts in one file.
3. **Notion or Confluence:** `list_available_articles`, then `add_articles`. The app must be connected first.

Add only what the site says. Don't write facts the site doesn't state, and leave out anything the site marks as internal or a draft.

When the knowledge is added, call `get_knowledge` to see each source's status. Then call `search_knowledge` with a question a customer would ask, to check that the answer is found.
