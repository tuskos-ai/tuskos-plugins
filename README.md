# TUSKOS.AI plugins

Connect your AI app to your [TUSKOS.AI](https://tuskos.ai) studio over OAuth 2.1 MCP (`https://tuskos.ai/api/mcp`).
Audit AI search visibility, apply confirmed-facts llms.txt and JSON-LD fixes, verify fixes live, and draft Playbook plays.
Nothing is ever sent or posted from your AI app: every draft waits in TUSKOS Studio for a person to approve it.

| App | Folder | Install |
| --- | --- | --- |
| Claude Code, Claude.ai, Cowork | [`claude-code/`](claude-code/) | `/plugin marketplace add tuskos-ai/tuskos-plugins` then `/plugin install tuskos@tuskos-marketplace` |
| ChatGPT, Codex, Google Antigravity | [`agent-plugin/`](agent-plugin/) | `codex plugin marketplace add tuskos-ai/tuskos-plugins` |
| Gemini CLI | [tuskos-ai/tuskos-gemini](https://github.com/tuskos-ai/tuskos-gemini) | `gemini extensions install https://github.com/tuskos-ai/tuskos-gemini` |

Any MCP client can also connect directly to `https://tuskos.ai/api/mcp`.

This repository is generated from the TUSKOS.AI app repository. Please open issues at hello@tuskos.ai.
