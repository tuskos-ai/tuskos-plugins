# TUSKOS.AI Agent Plugin (ChatGPT, Codex, Google Antigravity, Cursor & VS Code)

Portable **Agent Plugins 1.0.0** package connecting **ChatGPT**, **Codex**, **Google Antigravity**, **Cursor**, and **VS Code** to TUSKOS.AI via OAuth 2.1 Streamable HTTP MCP (`https://tuskos.ai/api/mcp`).

## Install

### ChatGPT (Web, Desktop & Mobile)
Open **Settings → Apps & Connectors → Add custom MCP server**, enter `https://tuskos.ai/api/mcp`, and authenticate with **OAuth**. Supports multi-studio switching (`get_profile`), Deep Research (`search`/`fetch`), and Enterprise OIDC `/api/oauth/userinfo`.

### Codex CLI & IDE
```bash
codex plugin marketplace add tuskos-ai/tuskos-plugins
```
Or add directly to `~/.codex/config.toml`:
```toml
[mcp_servers.tuskos]
url = "https://tuskos.ai/api/mcp"
```

### Google Antigravity
Install this plugin package from the Antigravity Plugin Marketplace (or load `./plugins/agent-plugin` locally) and authorize via OAuth 2.1 or an admin-issued Studio API key (`Settings → AI Apps`).

## User-Choice Drafting & Safety
Before generating any Playbook play or Answer-First Q&A draft, the AI asks you whether to use:
1. **TUSKOS Playmaker / Page Optimizer (1–2+ credits)** — purpose-optimized and eval-tested for designed drafts and branded social visuals.
2. **Your own AI app (`0` TUSKOS credits / `$0`)** — cheaper using your own AI subscription while still verified by TUSKOS server-side grounding, HMAC-signed recipient research, listing/FAQ checks, and strict toxicity moderation before saving to Studio for human approval.

TUSKOS MCP tools can never send emails, post to social accounts, live-publish CMS updates, or post Google review replies.
