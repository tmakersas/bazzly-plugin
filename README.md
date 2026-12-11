# Bazzly plugin

The official [Bazzly](https://www.bazzly.ai) plugin for Grok Build and Claude Code, by Bazzly.

It connects your coding agent to Bazzly's hosted MCP server, so the agent can run your Reddit marketing:

- **Opportunities**: the Reddit threads where people ask for a product like yours, scored by fit, including threads that rank on Google.
- **Replies**: drafts in your brand voice, queued only once you approved them.
- **Leads**: people who showed interest, with their status.
- **Reporting**: replies posted, leads found and threads still ranking.

## What is in this plugin

| Component | Path | Purpose |
|---|---|---|
| MCP server | `.mcp.json` | The hosted server at `https://api.bazzly.ai/mcp/connect` |
| Skill | `skills/bazzly/SKILL.md` | How to use the tools: order of calls, costs, what needs the user's yes |

There are no hooks, commands, scripts or local binaries. Nothing runs on your machine besides the agent's MCP client.

## Install

**Grok Build**

Install it from the [Grok Build Directory](https://grok-build.directory), or add this repository as a plugin source.

**Claude Code**

```
/plugin marketplace add tmakersas/bazzly-plugin
/plugin install bazzly@bazzly
```

**Any other MCP client** (Cursor, Codex, VS Code, Gemini CLI, Claude, ChatGPT): add `https://api.bazzly.ai/mcp/connect` as a remote MCP server.

## Sign in

The first time the agent uses a tool, your browser opens bazzly.ai. Sign in with your Bazzly account and click Allow. Nothing is posted on Reddit without a reply you approved.

No account yet? Start on [https://www.bazzly.ai](https://www.bazzly.ai).

## Network endpoints and credentials

- `https://api.bazzly.ai/mcp/connect`: the MCP server. Every tool call goes there.
- Credentials: the OAuth access token issued at sign-in. The plugin reads no files, environment variables or secrets from your machine.

## Links

- Website: [https://www.bazzly.ai](https://www.bazzly.ai)
- Support: support@bazzly.ai

## License

MIT, see [LICENSE](LICENSE).
