---
name: tuskos-fix-site-geo
description: Pull confirmed Business Facts and exact grounded llms.txt, LocalBusiness/FAQPage JSON-LD, and robots.txt AI-crawler fixes from TUSKOS.AI, apply them cleanly to the local website codebase, and verify them live for free ($0).
---

# TUSKOS Technical GEO / AIO Site Fixes

Use this skill when working inside a website repository to fix missing `/llms.txt`, structured data (`LocalBusiness` / `FAQPage` JSON-LD), AI crawler access in `robots.txt`, or technical Playbook plays.

## Hard Grounding Rules

- **Zero invented facts:** Every business name, address, phone number, service, service area, hour, and FAQ written into `llms.txt` or JSON-LD MUST come exclusively from `get_business_facts_and_assets`. Never invent a street address, phone number, rating, review count, award, or price.
- **No silent live publishing:** Make edits locally in the user's workspace (or show exact files to deploy) so the user reviews and deploys them cleanly.

## Workflow

1. **Load confirmed facts, grounded assets, and technical plays (`$0`)**
   - Call `list_businesses` to confirm the target `businessId`.
   - Call `get_business_facts_and_assets(businessId)` to fetch the exact confirmed facts, `llms.txt`, `<script type="application/ld+json">` tag, and `robots.txt` guidance.
   - Call `list_playbook_plays(businessId, category: "technical")` to see every open technical play (`tech:llms`, `tech:schema`, `tech:bots`, `tech:crawl`, and site health plays).

2. **Detect the local web framework and apply exact grounded files**
   - Inspect the project root to identify the stack:
     - **Next.js App Router:** add `public/llms.txt` (or `app/llms.txt/route.ts`), inject the JSON-LD `<script type="application/ld+json">` into the root layout `<head>` (or business landing page), and update `app/robots.ts` or `public/robots.txt`.
     - **Next.js Pages Router / Astro / Vite / Static HTML:** place `llms.txt` and `robots.txt` in `public/` (or web root) and embed the `<script type="application/ld+json">` inside the main `<head>` template.
     - **WordPress theme / Shopify Liquid:** place JSON-LD in `header.php` or `theme.liquid` `<head>` and document `/llms.txt` route/plugin or Studio Website-tab sync.
   - Keep `llms.txt` and JSON-LD byte-consistent with the confirmed facts from TUSKOS.AI. If a fact (like a street address) is missing, tell the user to add it in TUSKOS Studio Business Facts rather than guessing it.

3. **Verify live after deployment (`$0` Check My Fix)**
   - Once the user confirms the changes are deployed to their live site, call `verify_play_fix(playId)` for each technical play.
   - TUSKOS will re-fetch the live site for free (`$0` / 0 credits) and automatically move confirmed plays to `done` (`audit_verified`).
   - If a check is still `not_live`, share the exact diagnostic message and help fix the remaining gap.
