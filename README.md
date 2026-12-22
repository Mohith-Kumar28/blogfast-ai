<img src="assets/logo.png" alt="BlogFast" width="72">

# BlogFast for AI apps

Run your [BlogFast](https://getblogfast.com) blog from the AI app you already use. Plan the week, research a topic, draft and publish posts, add images, and read your analytics by chatting.

This repository holds the connection settings and the agent skill. The service itself runs at `https://mcp.getblogfast.com/mcp`. You need a BlogFast account, and you sign in with OAuth, so there is no key to copy.

## Install

**Claude Code**

```sh
claude plugin marketplace add Mohith-Kumar28/blogfast-ai
claude plugin install blogfast@blogfast
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/Mohith-Kumar28/blogfast-ai
```

**Cursor:** add this to `~/.cursor/mcp.json`, then sign in when Cursor asks.

```json
{ "mcpServers": { "blogfast": { "url": "https://mcp.getblogfast.com/mcp" } } }
```

**Any other app that supports remote MCP servers:** add `https://mcp.getblogfast.com/mcp`.

## What it can do

- Plan: this week's posts, topics, research and the Content Plan
- Write: draft with BlogFast, or write with your own model and save
- Publish: preview, schedule, publish and take down, always after you say yes
- Media: upload images or generate them
- Read: traffic, posts, search queries and Search Console

Some tools use the AI credits in your BlogFast plan. The skill tells your AI to say the price first.

## What it can access

You choose the permissions when you sign in: read, write, publish and spend credits. Billing, members and API keys are never available. Remove access at any time in BlogFast under **API & access**.

[Guide](https://getblogfast.com/docs/mcp) · [Privacy](https://getblogfast.com/legal/privacy) · [Terms](https://getblogfast.com/legal/terms) · support@getblogfast.com
