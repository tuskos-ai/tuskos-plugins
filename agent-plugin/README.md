# Tuskos AI

Connects your AI app to your Tuskos AI studio through the OAuth 2.1 Streamable HTTP MCP server at `https://tuskos.ai/api/mcp`.

## What it does

- Read AI visibility reports and trends: which buyer questions mention the business, which competitors appear instead, and which sources get cited.
- Pull confirmed Business Facts and grounded llms.txt, LocalBusiness/FAQPage JSON-LD and robots.txt fixes, then check a fix live.
- Score pages for answer-first readiness and validate grounded Q&A copy.
- Triage Playbook plays and draft outreach emails, social posts, site content or directory listings for approval in Tuskos AI.

## Data and network use

The plugin runs no local code. It only talks to `https://tuskos.ai` (the MCP server and its OAuth endpoints), scoped to the studio you approve at sign-in. Some tools ask the Tuskos AI server to fetch your own public website to check a fix or score a page. Privacy policy: https://tuskos.ai/privacy

## Install

Install Tuskos AI from your app's plugin directory, or add `tuskos-ai/tuskos-plugins` as a plugin marketplace. Apps that take a remote MCP server directly can add `https://tuskos.ai/api/mcp` and sign in with OAuth. Setup steps for each app: https://tuskos.ai/ai-apps

## Drafting and safety

Before drafting a Playbook play or answer-first copy, the plugin asks whether TUSKOS should write the draft or whether to write it in the chat. Either way, TUSKOS checks the draft server-side (grounding in confirmed facts, recipient research, listing and FAQ rules, moderation) before saving it to the studio for human approval. Launching an audit or a TUSKOS-written draft always asks you to confirm first.

TUSKOS MCP tools never send emails, post to social accounts, publish website or CMS changes, or post Google review replies.
