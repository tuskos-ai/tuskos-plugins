---
name: tuskos-answer-first
description: Score any live website page for AI Answer-First readiness ($0), let the user choose between TUSKOS Page Optimizer (designed drafts) or their own AI app ($0), and validate grounded Q&A copy plus code-built FAQPage JSON-LD.
---

# TUSKOS Answer-First Page Optimizer

Use this skill when the user wants to improve a specific website page so AI assistants cite it for missed buyer questions.

## Workflow

1. **Analyze the live page for free (`$0`)**
   - Call `list_businesses` (if `businessId` is not known).
   - Call `analyze_page_readiness(businessId, pageUrl)` to get the deterministic 0–100 readiness score across all 6 checks, the list of uncovered missed buyer questions, and `draftingOptions`.
   - Share the current score, failing checks, and top uncovered buyer questions.

2. **Ask the user who should handle the draft (REQUIRED unless already chosen)**
   - Before writing or generating Answer-First Q&A copy, present both options from `draftingOptions` with the explicit quality-vs-cost warning:
     - **Option 1 — Let TUSKOS Page Optimizer handle the draft** *(exact credit & USD price from `draftingOptions`)*: **Warning/Note:** TUSKOS Page Optimizer is specifically optimized and eval-tested to produce designed, brand-matched Answer-First copy and schema. *(Unavailable if the studio is in Quiet Mode.)*
     - **Option 2 — Let your own AI app handle the draft (`0` TUSKOS credits / `$0`)**: Cheaper because it uses your current AI subscription at 0 TUSKOS credits, and TUSKOS still verifies grounding and builds valid `FAQPage` JSON-LD via `validate_answer_first_copy` — with the tradeoff that TUSKOS is purpose-optimized for designed drafts.

3. **Execute the user's chosen path**
   - **If the user chooses TUSKOS Page Optimizer:**
     1. Call `generate_answer_first_copy` with `confirmCreditSpend: false` first to confirm the exact credit price.
     2. Only after the user explicitly confirms credit spend, call `generate_answer_first_copy` with `confirmCreditSpend: true`.
   - **If the user chooses their own AI app (`$0`):**
     1. Draft direct, answer-first Q&A blocks (30–160 words each, answering the question in the first sentence, zero hype or AI jargon, using ONLY confirmed business facts or explicit `[bracketed placeholders]` for missing specifics like exact prices).
     2. Call `validate_answer_first_copy(businessId, pageUrl, whereItGoes, blocks)` (`$0`).
     3. If any `problems` are returned, fix every one locally and call `validate_answer_first_copy` again until clean.
     4. Return the validated Q&A sections, the code-built `FAQPage` JSON-LD (which automatically skips blocks containing `[placeholders]`), and the projected before→after readiness score.

4. **Flag placeholders before publishing**
   - Clearly list any `[bracketed placeholders]` the user must fill in before publishing the page or embedding the `FAQPage` JSON-LD.
