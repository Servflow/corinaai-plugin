# CorinaAI plugin for Claude

Set up and run [CorinaAI](https://corinaai.com), the AI agent for customer support, from Claude.

The plugin adds:

- **The CorinaAI connector:** the MCP server at `https://server.corinaai.com/mcp`.
- **Three skills:** set up CorinaAI, write a procedure, and check conversations.

## Install

In Claude, open **Customize > Plugins**, click **Add**, then **Add marketplace**, and enter `Servflow/corinaai-plugin`. Then install **CorinaAI**.

In Claude Code, run:

```
/plugin install corinaai --marketplace Servflow/corinaai-plugin
```

## Data the plugin sends

The plugin runs no code on your machine. It connects Claude to the CorinaAI MCP server. When you ask Claude to read or change something in CorinaAI, Claude sends that request to `https://server.corinaai.com/mcp`, under your CorinaAI sign-in. The server returns data from your own teams only.

When Claude asks, sign in with your CorinaAI account, or create one. Claude Code listens on port `8914` of your computer for the sign-in's answer.

Sign-in goes through `https://auth.servflow.io`. See the [privacy policy](https://corinaai.com/policies/privacy).

## Support

Write to help@corinaai.com.
