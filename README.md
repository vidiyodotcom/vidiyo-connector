# Vidiyo connector

[Vidiyo](https://vidiyo.com) runs free TV channels made by independent creators. This repo holds the plugin manifests that point AI assistants at Vidiyo's MCP server:

```
https://mcp.vidiyo.com/mcp
```

Ask what's on now, look up a channel's schedule, find a show, follow channels and keep a watchlist. Creators who sign in can run their own channel: titles, schedules, publishing and earnings. Finding shows needs no account. Sign in with your Vidiyo account (OAuth) to follow, save or manage a channel.

**Cursor:** search, what's on now and channel schedules work without an account. Following channels, the watchlist and the creator tools need a sign-in, which isn't available in Cursor yet.

## Add it

| Client | How |
| -- | -- |
| Claude Code | `claude plugin marketplace add vidiyodotcom/vidiyo-connector`, then `claude plugin install vidiyo@vidiyo`. Or `claude mcp add --transport http vidiyo https://mcp.vidiyo.com/mcp` |
| Claude, ChatGPT, Grok | Add a custom connector with the server URL. |
| Cursor | Import this repo as a plugin, or put `mcp.json` in `.cursor/mcp.json`. Signed-out features only for now. |
| Gemini CLI | `gemini extensions install https://github.com/vidiyodotcom/vidiyo-connector` |
| OpenClaw | Install this repo as a plugin bundle (it reads the Claude and Cursor manifests), or `openclaw mcp add vidiyo --url https://mcp.vidiyo.com/mcp --transport streamable-http --auth oauth` |

Step-by-step setup for each client: [vidiyo.com/developers/connect](https://vidiyo.com/developers/connect).

## Files

- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`: Claude Code plugin and marketplace
- `.cursor-plugin/plugin.json`, `mcp.json`: Cursor plugin
- `gemini-extension.json`: Gemini CLI extension

The server itself isn't in this repo. It's listed in the MCP Registry as `com.vidiyo/vidiyo`.
