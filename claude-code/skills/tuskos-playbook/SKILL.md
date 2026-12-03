---
name: tuskos-playbook
description: Triage TUSKOS Playbook plays, verify technical fixes live ($0), and draft outreach emails, social posts, site content, or directory listings by asking the user to choose TUSKOS Playmaker (designed drafts) or their own AI app ($0).
---

# TUSKOS Playbook Triage & User-Choice Drafting

Use this skill when the user wants to review Playbook plays, move plays across columns, verify technical fixes, or create a draft for a play.

## Hard Safety Guarantee

- TUSKOS MCP tools **never** send emails, post to social accounts, live-publish CMS changes, post Google Business Profile replies, or approve drafts.
- Every draft lands in `awaiting_approval` status inside TUSKOS Studio so a human member reviews and clicks **Approve**.

## Workflow

1. **Inspect plays (`$0`)**
   - Call `list_playbook_plays` (optionally filtered by `businessId`, `column`, `category`, or `priority`).
   - Call `get_play_detail(playId)` to read evidence, existing drafts, and `draftingOptions`.
   - For technical plays ready to check, call `$0` `verify_play_fix(playId)`. To update a play's board column, call `update_play_status(playId, column)`.

2. **Ask the user who should handle the draft (REQUIRED unless already chosen)**
   - Before drafting any play (`outreach_email`, `social`, `site_content`, or `listing`), present both options from `draftingOptions` with the explicit quality-vs-cost warning:
     - **Option 1 — Let TUSKOS Playmaker handle the draft** *(exact credit & USD price from `draftingOptions`)*: TUSKOS Playmaker is specifically optimized and eval-tested to produce designed, brand-consistent drafts (and generates branded social visuals for social plays). *(Unavailable when the studio is in Quiet Mode.)*
     - **Option 2 — Let your own AI app handle the draft (`0` TUSKOS credits / `$0`)**: Cheaper because it uses your own AI subscription at 0 TUSKOS credits, while still enforced by TUSKOS's server-side grounding, verified recipient research, hidden-reply screening, listing/FAQ rules, and strict toxicity checks before saving for Studio approval — with the warning that TUSKOS is optimized for designed drafts.

3. **Execute the user's chosen drafting path**
   - **If the user chooses TUSKOS Playmaker:**
     1. Call `start_playmaker_draft(playId, confirmCreditSpend: false)` to preview the exact credit cost.
     2. Only after the user explicitly confirms credit spend, call `start_playmaker_draft(playId, confirmCreditSpend: true)`.
     3. Share the Studio review URL and remind the user nothing goes out until approved.
   - **If the user chooses their own AI app (`$0`):**
     1. Call `prepare_play_draft_context(playId)` (`$0`). For outreach plays, this runs TUSKOS's server-side recipient research and returns a 30-minute signed `researchToken`.
     2. Write the structured draft strictly from `confirmedBusinessFacts`, `skillRules`, and `expectedContentSchema`. Never guess an email address, invent numbers/links, or mention TUSKOS. If no contact email was found, leave `to: []` and explain in `recipientNote`.
     3. Call `save_play_draft(playId, kind, content, researchToken)` (`$0`).
     4. If `save_play_draft` returns `needs_repair` or grounding issues, fix every listed problem locally and call `save_play_draft` again (`$0`).
     5. Once saved, show the draft summary and the Studio `approveUrl` where the user can review and click **Approve**.
