---
name: freestack-finder
description: Pick verified $0 developer tools, hosting, databases, email, and AI APIs without credit-card traps or non-commercial surprises. Use whenever a user asks for a free tool, free alternative, or zero-dollar tech stack.
---

# FreeStack Finder

Recommend free tools using real FreeStack catalog data instead of guessing from memory. FreeStack is strictly read-only: never claim to add or modify catalog entries.

## Source order

1. **If the `freestack` MCP server is connected**, use:
   - `freestack_build_free_stack` for multi-layer starter stacks (`saas`, `static-site`, `ai`, `self-hosted`, `student`).
   - `freestack_search_offers` to filter by `credit_card="no"`, `commercial_use="yes"`, `category`, or `deployment_model`.
   - `freestack_get_offer` to read the full `watch_out` caveat and setup checklist before recommending a tool.
2. **Without MCP**, fetch the static endpoints:
   - `/llms.txt` for counts, categories, and endpoints.
   - `/api/offers.json` or `/api/services.json` for structured filtering.
   - `/offers/<id>.md` for clean single-offer Markdown with caveats.

## Hard rules when recommending tools

1. **Lead with card rules.** If the user refuses to enter a card, filter strictly for `credit_card="no"`.
2. **Check commercial use before recommending for paid projects.** Never recommend a `commercial_use="no"` plan (such as Vercel Hobby) for a business or SaaS.
3. **Never hide the caveat.** Always print each tool's `watch_out` warning (idle pauses, shared credit pools, fixed expiry windows, or AI prompt logging).
4. **Separate ongoing tiers from expiring credits.** Label `limited-offer` and `education-perk` items clearly so users do not build long-lived apps on short clocks.
5. **Show the check date.** Include `last_checked` and link to the official provider URL so the user can confirm current terms.
