---
name: find-keywords
description: Find Etsy keywords and tag ideas for a product, with estimated searches and competing listings when signed in. Use for research before or without writing a listing, when a seller asks for keyword ideas, search terms, low-competition phrases, or what buyers type for an item.
---

# Find keywords

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so search and competition figures and your saved list are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Understand the product

Item, material, style, use, who it is for. If the seller gave only one word, go on with it and ask one question at the end.

## Look up

Signed in:

1. `list_my_keywords` with a short query, once.
2. `search_keywords` for one to three phrases that name the item, up to 50 results each. For "less crowded" set `max_competition`; for "popular" use `sort: "searches"`. If a search returns almost nothing, try a shorter phrase once.
3. `check_keywords` once with your own ideas, up to 40.

Then stop. These tools read the MakeBox keyword base and do not touch Etsy.

Not signed in: give phrases by meaning, say they are not measured, and write no figures.

## Choose

Follow the [keyword rules](../../references/keyword-rules.md). Fit to the product comes before any figure. Remove phrases that describe another item, other companies' brands and near-duplicates.

## Answer

1. One sentence: the phrase to build the listing around and why.
2. Up to 13 picks in a table: phrase, searches a month, competing listings, characters. Longer phrases than 20 characters fit a title, not a tag; mark them.
3. Two or three popular phrases you left out, and why.

Then show the result in [the window](../../references/window.md) if this app can. Put 10 to 25 fitting phrases on the map and preselect your picks.
