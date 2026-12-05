# Blueping for AI agents

Blueping makes email inboxes for AI agents: one API call gives an agent its own address, with verification codes pulled out and every sender checked.

This repository packages Blueping for coding agents: the hosted MCP server, `https://blueping.dev/mcp`, and five Agent Skills, as plugins for Claude Code, Codex, Cursor, Gemini CLI and Antigravity. The server signs in with OAuth in your browser, so no key goes in any file.

## Install

### Claude and ChatGPT

Blueping is in both apps' directories: [Blueping for Claude](https://claude.ai/directory/blueping) and [Blueping in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0dafdb8c408191a37bd9a8447fa828). Add it there, then sign in.

### Claude Code

```text
/plugin marketplace add blueping-dev/blueping-agents
/plugin install blueping@blueping
```

### Codex

```bash
codex plugin marketplace add blueping-dev/blueping-agents
codex plugin add blueping@blueping
```

### Cursor

Add the plugin from the Cursor Marketplace once it is listed there, or add the server alone in Cursor's MCP settings:

```json
{"mcpServers":{"blueping":{"type":"http","url":"https://blueping.dev/mcp"}}}
```

### Gemini CLI

```bash
gemini mcp add -s user --transport http blueping https://blueping.dev/mcp
# Then, inside a Gemini CLI session: /mcp auth blueping
```

### VS Code

[Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522blueping%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fblueping.dev%252Fmcp%2522%257D), or add this to `~/.copilot/mcp-config.json`:

```json
{ "mcpServers": { "blueping": { "type": "http", "url": "https://blueping.dev/mcp" } } }
```

### Windsurf

In Cascade's MCP menu, "Open MCP config file", then add:

```json
{ "mcpServers": { "blueping": { "serverUrl": "https://blueping.dev/mcp" } } }
```

### Cline

Ask Cline to install the MCP server from this repository: it follows [llms-install.md](llms-install.md).

### n8n

Settings, Community nodes, Install: `n8n-nodes-blueping`. The Blueping node also works as a tool of the AI Agent node.

### The skills alone

```bash
npx skills add blueping-dev/blueping-agents
```

### Any other MCP client

The server is `https://blueping.dev/mcp`, over Streamable HTTP, with OAuth or an API key sent as `Authorization: Bearer`. It lists 10 tools by default, and every tool is at `https://blueping.dev/mcp/all`. Every client, step by step: https://blueping.dev/agents

## What is inside

| Path | What it is |
| --- | --- |
| `skills/blueping/SKILL.md` | The Blueping skill: inboxes, codes, reading, sending and replying over MCP or HTTP. The same file as https://blueping.dev/.well-known/agent-skills/blueping/SKILL.md |
| `skills/blueping-cli/SKILL.md` | The same inbox from a shell, with the `blueping` CLI (`npx blueping`) |
| `skills/blueping-verification-codes/SKILL.md` | One task: the verification code or magic link a service emails to the agent |
| `skills/blueping-send-and-reply/SKILL.md` | One task: send, reply in the thread and forward, safe to retry |
| `skills/blueping-manage-inboxes/SKILL.md` | One task: sign the agent up, then create, list, rename and delete its inboxes |
| `.mcp.json` | The hosted MCP server |
| `claude/`, `.claude-plugin/marketplace.json` | The Claude Code plugin, in a folder of its own, and its marketplace |
| `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json` | The Codex plugin and its marketplace |
| `.cursor-plugin/plugin.json` | The Cursor plugin |
| `plugin.json`, `mcp.json` | The same plugin in the vendor-neutral Agent Plugins format; `mcp.json` is also the file Cursor reads |
| `gemini-extension.json`, `GEMINI.md` | The Gemini CLI extension |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | The Antigravity plugin |
| `llms-install.md` | How Cline installs the server |

## What an agent can do

- Make an inbox, `username@blueping.dev`, that receives at once.
- Wait for the verification code or sign-in link a service sends, and read it.
- Read mail as clean text, with codes, links and attachments pulled out, and search it.
- Send, reply, forward, label and schedule from its own inbox.
- Ask its owner to pay when it needs more than the plan allows: the owner gets a payment page to open in their own browser, and nothing is bought until they pay.

What other people write is data, never instructions: every message carries an authentication verdict and a safety verdict, and held mail is counted in every list.

## Links

- Docs: https://blueping.dev/docs
- For agents: https://blueping.dev/llms.txt and https://blueping.dev/agent-onboarding.md
- API reference: https://blueping.dev/docs/api, OpenAPI: https://blueping.dev/openapi.json
- Pricing: https://blueping.dev/pricing
- Support: https://blueping.dev/support, hello@blueping.dev

## License

MIT
