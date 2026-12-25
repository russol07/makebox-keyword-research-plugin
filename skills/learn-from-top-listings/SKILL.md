---
name: learn-from-top-listings
description: See how the top Etsy listings for a search phrase write their titles and tags and what they charge, and find words for the seller's own product. Use when a seller asks what ranks for a keyword, how the first results do it, or wants to check a phrase before using it.
---

# Learn from top listings

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so search and competition figures and your saved list are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

## Read

`search_top_listings` once with the phrase a buyer would type and `limit: 20`. It returns the listings in Etsy's own order with title, price, tags, views, favourites and shop. This is one look at one moment; a buyer can see another order.

## Is it the right phrase

Look at what the listings are. If most of them are another kind of product, buyers mean something else by this phrase. Say it plainly: "Most results are metal signs, yours is acrylic." Then suggest a more exact phrase and check it with one `check_keywords` call.

## Count

- Tags that several listings share, with the number: "11 of 20".
- Words at the start of the titles.
- Price range of the similar items, in one currency.

Common is not the same as good. A tag can be there out of habit.

## Choose for the seller

Suggest only what is true for their item. Leave out brands, characters and shop names. Do not copy a title; use the words for the item and write their own. Follow the [keyword rules](../../references/keyword-rules.md).

You cannot see why a listing is on top. Do not claim that a tag put it there, and do not state or estimate its sales.

## Answer

One sentence: does the phrase fit the product. A table with up to ten words or tags: phrase, how many listings use it, fits yours, estimated searches if you checked them. Then the three to try first. Then show the result in [the window](../../references/window.md) if this app can.

Offer to save them with [keep-keyword-list](../keep-keyword-list/SKILL.md).

Not signed in: work from titles and tags the seller pastes.
