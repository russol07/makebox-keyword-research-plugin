---
name: compare-keywords
description: Compare a list of Etsy keywords or tags by estimated searches and competing listings, and say which to keep, swap or drop. Use when a seller pastes tags or keywords, asks which is better, or wants to check the tags of a listing.
---

# Compare keywords

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so search and competition figures and your saved list are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Take the phrases as the seller wrote them. If they gave a listing, use its tags and also look at whether they fit that item. Read a listing by ID once, with `etsy_get_listing`, only when they gave an ID or link instead of text.

Signed in: one `check_keywords` call for up to 40 phrases. More than 40: remove duplicates and phrases that do not fit first, then use a second call if needed. Not signed in: compare by meaning only and give no figures.

Follow the [keyword rules](../../references/keyword-rules.md).

## Answer

A table with every phrase: searches a month, competing listings, fits the item, and one of **keep**, **swap** or **drop** with a reason of a few words. For each swap give the replacement; check replacements in one more call at most.

Then one sentence on the biggest gain. Then show the result in [the window](../../references/window.md) if this app can.

Say when the difference is too small to matter. Two estimates that are close are a tie.
