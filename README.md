# CorinaAI plugin for Claude and Codex

Set up and run [CorinaAI](https://corinaai.com), the AI agent for customer support, from Claude or Codex.

The plugin adds:

- **The CorinaAI connector:** the MCP server at `https://server.corinaai.com/mcp`.
- **Three skills:** set up CorinaAI, write a procedure, and check conversations.

## Install in Claude

1. In Claude, open **Customize > Plugins**.
2. Click **Add**, then **Add marketplace**, and enter `Servflow/corinaai-plugin`.
3. Install **CorinaAI**.
4. When Claude asks, sign in with your CorinaAI account, or create one.

In Claude Code, run:

```
/plugin marketplace add Servflow/corinaai-plugin
/plugin install corinaai@corinaai
```

## Install in Codex

1. Run `codex plugin marketplace add Servflow/corinaai-plugin`.
2. In the ChatGPT desktop app, open the **Plugins Directory**, choose the **CorinaAI** marketplace, and install **CorinaAI**.
3. When asked, sign in with your CorinaAI account.

## Accounts

Each person signs in with their own CorinaAI account and sees only their own teams. A person with no account can create one on the sign-in page, and Claude then creates their team.

Claude Code listens on port `8914` of your computer for the sign-in's answer. If another program uses that port, close it, then sign in again.

Claude Code signs in with no other setup. If Claude on the web or the desktop can't sign in on its own, add the connector by hand with the **MCP URL** and **Client ID** from **Settings > API access** in the CorinaAI app.

## Layout

- `claude/` holds the Claude plugin: its manifest, the connector, and the skills.
- The repository root holds the Codex plugin, which uses the same skills.

## Support

Write to help@corinaai.com.
