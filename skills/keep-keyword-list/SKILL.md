---
name: keep-keyword-list
description: Save, show or clean up the seller's own Etsy keyword list in MakeBox, including phrases pasted from an eRank export. Use when a seller wants to save keywords, import an eRank CSV, see saved keywords or remove some.
---

# Your keyword list

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so search and competition figures and your saved list are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

The list lives in MakeBox. It does not change any Etsy listing.

## Save

Show how many phrases will be saved and any you leave out. If the seller has just picked these phrases and asked to save them, that is the yes. Use `add_my_keywords`, up to 200 per call, and pass `source`: `search` for MakeBox results, `paste` for typed phrases and files, `competitor` or `generator` when that is where they came from.

Pass `search_volume` and `competition` only when they came from the seller's file or from a tool in this conversation. Leave them out otherwise.

## From an eRank export

Read the columns by their headings. Tell the seller which column you use as searches and which as competition; if a heading is unclear, ask. Text such as "< 20" or "Unknown" is not a number, so leave that figure out. Remove other companies' brands and say which. For a big file start with the phrases that fit the seller's products and ask before saving the rest.

## Show or remove

`list_my_keywords` with a query shows part of the list. Before `remove_my_keywords`, name the exact phrases or give their number with examples and ask for a yes. Their saved figures are deleted too.

Not signed in: clean up the pasted list, return it as text the seller can keep, and say that it is not saved.

## Answer

Say how many were added, updated or removed, from the tool's result. For more than 20 phrases show the best 20 and the total.
