# TUSKOS.AI Plugin for Claude Code, Claude.ai & Cowork

Connect your **TUSKOS.AI** studio directly to Claude Code, Claude.ai, Desktop, and Cowork over OAuth 2.1 Streamable HTTP MCP (`https://tuskos.ai/api/mcp`).

## Install

### Claude Code (CLI / IDE)
```bash
/plugin marketplace add tuskos-ai/tuskos-plugins
/plugin install tuskos@tuskos-marketplace
```

Or connect just the remote MCP server directly:
```bash
claude mcp add --transport http tuskos https://tuskos.ai/api/mcp
```

### Claude.ai, Desktop & Cowork
Open **Settings → Connectors → Add custom connector**, paste `https://tuskos.ai/api/mcp`, and pick your studio on the TUSKOS OAuth 2.1 consent screen. (This bundle intentionally omits `bin/` so it installs cleanly across Claude Code, Claude.ai, and Cowork.)

## Included Skills
- `tuskos-visibility-audit` — Organic AI visibility score, per-engine live/error status, missed buyer questions, competitors, and confirmed audit launches.
- `tuskos-fix-site-geo` — Pull confirmed Business Facts and apply exact grounded `llms.txt`, JSON-LD (`LocalBusiness`/`FAQPage`), and `robots.txt` rules in your codebase, then verify live at `$0`.
- `tuskos-answer-first` — Free `$0` 6-check live-page Answer-First readiness scoring plus your choice of TUSKOS Page Optimizer or `$0` Claude drafting with grounded `FAQPage` JSON-LD validation.
- `tuskos-playbook` — Playbook triage, `$0` live `Check My Fix`, and user-choice drafting (TUSKOS Playmaker for designed drafts & branded visuals vs. Claude at `0` TUSKOS credits with full server-side grounding & safety checks).
- `tuskos-agency-briefing` — Grounded weekly agency rollups, GBP review trust scores, and Studio Inbox priorities.

## Safety Guarantee
Connected AI apps can **never** send emails, post to social accounts, live-publish CMS changes, post Google review replies, or spend credits without your explicit confirmation. Every draft lands in Studio Inbox awaiting human approval.
