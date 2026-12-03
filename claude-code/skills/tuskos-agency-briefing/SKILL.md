---
name: tuskos-agency-briefing
description: Compile a grounded weekly executive or agency briefing from TUSKOS studio overview, multi-location brand rollups (Agency), Google Business Profile review trust scores, and Studio Inbox action items ($0).
---

# TUSKOS Weekly Agency & Brand Briefing

Use this skill when a studio owner or agency manager asks for a weekly status report, multi-location rollup summary, review health check, or prioritized inbox triage.

## Workflow

1. **Gather live studio signals (`$0`)**
   - Call `get_studio_overview`, `list_studio_inbox`, and `list_businesses`.
   - Remember: non-admin members do not receive studio credit balances; never guess credit totals.

2. **Pull multi-location brand rollups (Agency plan, `$0`)**
   - If `planTier` is `"agency"`, call `list_location_groups`.
   - For each relevant brand group, call `get_location_rollup(groupId)` to capture average organic visibility, score delta, leading vs. lagging markets, engine-by-engine mention rates, cross-market competitors, and Playbook completion.

3. **Check Google Business Profile review health (Pro & Agency, `$0`)**
   - For priority businesses (or any business flagged in the Inbox), call `get_gbp_reviews(businessId)`.
   - Highlight the AI Review Trust Score (0–100), star rating, owner response rate, recurring customer themes, and any unanswered ≤ 3-star reviews.
   - Never offer to auto-post a Google review reply from the AI app — direct the user to the Studio Reviews tab to review and post replies.

4. **Deliver a concise, grounded executive briefing**
   - **Portfolio / Brand Summary:** exact stored scores, deltas, leading & lagging markets.
   - **Urgent Human Actions (Studio Inbox):** pending drafts awaiting approval, Watcher blockers, and unanswered low-star reviews with direct Studio links.
   - **Recommended Focus This Week:** top 3 high-impact plays across businesses.
   - Cite only exact figures returned by TUSKOS tools; never invent metrics or projections.
