---
name: tuskos-visibility-audit
description: Inspect a business's organic AI search visibility report, per-engine live/error/skipped status, missed unbranded buyer questions, competitors, cited domains, and launch a confirmed new audit in TUSKOS.AI.
---

# TUSKOS AI Visibility Audit & Diagnosis

Use this skill when the user asks how a business shows up in AI assistants, why competitors are recommended instead, what websites AI cites, or asks to run a fresh AI visibility audit.

## Workflow

1. **Identify the studio and business**
   - Call `list_businesses` (or `search` if the user named a specific business or scan).
   - If the studio has multiple businesses and the user did not specify one, list them briefly and confirm which business to inspect.

2. **Pull grounded audit data (no credits)**
   - Call `get_visibility_report(businessId)` and `get_visibility_trends(businessId)`.
   - Never fabricate scores, competitors, or citations.
   - Report every AI engine's true `mode` (`live`, `error`, `skipped`, `dry_run`) honestly. If `isSimulated` is `true`, clearly label the report as simulated.
   - Remember: the organic visibility score and mention rate only count unbranded discovery questions answered live.

3. **Present a clear, actionable diagnosis**
   - **Where the business stands:** organic score (0–100), mention rate, recent trend delta.
   - **Where AI leaves it out:** top missed unbranded buyer questions and which competitors are named instead.
   - **Sources AI trusts:** top cited domains and technical site readiness (`llms.txt`, JSON-LD, AI bot access, site health).
   - **Next steps:** call `list_playbook_plays(businessId)` (Pro & Agency) to highlight the highest-priority plays.

4. **Launching a new audit (credit-spending — two-step confirmation required)**
   - Never launch an audit without explicit confirmation of its credit price.
   - First call `launch_audit` with `confirmCreditSpend: false` to get the exact rate-card preview.
   - Present the estimated credits and USD cost clearly to the user. (Do not invent or guess wallet balances if hidden for non-admin members.)
   - Only after the user explicitly confirms, call `launch_audit` again with `confirmCreditSpend: true` and share the live progress report URL.
