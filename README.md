# CorinaAI plugin for Claude

Set up and run [CorinaAI](https://corinaai.com), the AI agent for customer support, from Claude.

The plugin adds:

- **The CorinaAI connector:** the MCP server at `https://server.corinaai.com/mcp`.
- **Three skills:** set up CorinaAI, write a procedure, and check conversations.

## Install

1. In Claude, open **Customize > Plugins**.
2. Click **Add**, then **Add marketplace**, and enter `Servflow/corinaai-plugin`.
3. Install **CorinaAI**.
4. When Claude asks, sign in with your CorinaAI account.

In Claude Code, run:

```
/plugin marketplace add Servflow/corinaai-plugin
/plugin install corinaai@corinaai
```

Each person signs in with their own CorinaAI account and sees only their own teams.

If Claude can't sign in on its own, add the connector by hand with the **MCP URL** and **Client ID** from **Settings > API access** in the CorinaAI app.
