---
name: niche-report
description: "Study a product niche on Etsy: demand, competition, leading listings and shops, and listing ideas, from a saved MakeBox report or a quick free look. Use when a seller asks if a niche is worth it, what to sell, or wants product research."
---

# Niche report

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so search and competition figures and your saved list are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Two sizes

**Quick look.** No extra cost beyond normal use:

1. `search_keywords` once for the product, sorted by opportunity.
2. `search_top_listings` once with the best phrase and `limit: 20`.

**Full report.** `start_niche_report` reads up to 600 public listings and saves a report with keywords, leading products and shops, and three listing ideas. It needs an active Pro or Studio plan and uses 2 listing credits. No Etsy shop has to be connected.

Start with the quick look unless the seller asks for the full report.

## Full report

1. Tell the seller that it uses 2 listing credits and ask for a clear yes.
2. Call `start_niche_report` once with `product`, `confirmCost: 2` and a new UUID as `idempotencyKey`. Keep the key. After a timeout use the **same** key, never a new one.
3. Read `get_niche_report` every ten seconds or slower until it is done. A failed report gives the credits back.

An identical report from the last 24 hours opens again without cost.

## Read it honestly

- Searches are estimates. Listings, prices, views and reviews are a sample of public pages.
- Etsy does not publish sales of a listing. Favourites and reviews are not sales.
- Many listings mean a crowded niche, not a bad one. Few listings with few searches are not a gap.
- Follow the [keyword rules](../../references/keyword-rules.md), also for brands.

## Answer

First: what speaks for the niche and what against it, one sentence each. Then a table: phrase, searches, competing listings. Then the usual price range of similar items and what the leading listings have in common. Then up to three product ideas, each with the figure it is based on and what the seller must be able to make.

Whether to enter is the seller's choice. Do not promise sales or income. Costs are missing here; say so.

Not signed in: describe how to judge the niche and which phrases to check. Give no figures.
