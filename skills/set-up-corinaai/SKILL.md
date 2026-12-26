---
name: set-up-corinaai
description: Set up a team's CorinaAI AI agent. Use when the person wants to start with CorinaAI, connect a channel, add knowledge, create procedures, or turn the AI agent on.
---

# Set up CorinaAI

1. Call `list_teams`. If the person is on several teams, ask which one, and send its ID as `team_id` in every call.
2. Call `get_team` to see what's done. Skip any step that's already done.
3. Work through the steps in this order, one at a time. Before each change, say what you'll do and wait for a yes.
   1. **Connect a channel:** `connect_email` returns a sign-in link for the mailbox, and `save_website_chat` sets up the website chat.
   2. **Add knowledge:** `set_up_documentation` for the help site, `add_file` for files, and `add_articles` for Notion or Confluence.
   3. **Create procedures:** use the `write-a-procedure` skill.
   4. **Set the tone and rules:** `set_tone` and `add_rule`. A rule is one thing the AI agent must never say or do.
   5. **Turn it on:** `set_procedure_on` for each procedure, and `set_channel_on` for each channel. Customers get answers straight away, so confirm first.
4. Finish with what's on, what's off, and what's still to do.
