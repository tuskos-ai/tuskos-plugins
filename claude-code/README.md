# Tuskos AI

Tuskos AI shows how AI search answers describe and recommend your business, and helps you fix what is missing. This plugin connects Claude Code, Claude.ai and Cowork to your Tuskos AI studio through the remote MCP server at `https://tuskos.ai/api/mcp`. You sign in with OAuth 2.1 and pick one studio on the consent screen.

## What you can do

- Read your latest AI visibility report: which buyer questions mention you, which competitors appear instead, and which sources get cited.
- See visibility trends and a weekly studio briefing with Inbox action items and Google Business Profile review health.
- Pull confirmed Business Facts and ready-to-paste llms.txt, LocalBusiness and FAQPage JSON-LD and robots.txt fixes, apply them in your codebase, then check the fix live on your site.
- Score a page for answer-first readiness and validate grounded Q&A copy.
- Triage Playbook plays and draft outreach emails, social posts, site content or directory listings. Drafts are saved to your studio for a person to approve.

## Install

```bash
/plugin marketplace add tuskos-ai/tuskos-plugins
/plugin install tuskos@tuskos-marketplace
```

On Claude.ai and Cowork, open **Settings → Connectors → Add custom connector** and paste `https://tuskos.ai/api/mcp`.

## Included skills

- `tuskos-visibility-audit`: visibility score, per-engine status, missed buyer questions, competitors, and confirmed audit launches.
- `tuskos-fix-site-geo`: apply grounded llms.txt, JSON-LD and robots.txt fixes from confirmed Business Facts, then verify them live.
- `tuskos-answer-first`: live-page answer-first readiness scoring and grounded FAQ copy with FAQPage JSON-LD validation.
- `tuskos-playbook`: Playbook triage, live fix checks, and drafting where you choose who writes the draft.
- `tuskos-agency-briefing`: weekly studio rollups, review health and Inbox priorities.

## Data and network use

The plugin runs no local code. It only talks to `https://tuskos.ai` (the MCP server and its OAuth endpoints). Requests send the questions and inputs you give the tools, scoped to the studio you approved. Some tools ask the Tuskos AI server to fetch your own public website to check a fix or score a page. Privacy policy: https://tuskos.ai/privacy

## Safety

The tools never send emails, post to social accounts, publish website or CMS changes, or post Google review replies. Every draft waits for approval in TUSKOS Studio. Launching an audit or a Tuskos-written draft always asks you to confirm the credit cost first.

You need a Tuskos AI account. Support: hello@tuskos.ai · https://tuskos.ai/ai-apps
