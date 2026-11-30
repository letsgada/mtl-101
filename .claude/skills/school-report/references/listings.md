# Layer 3: the listings snapshot

A parent wants to know what a family-sized home costs near the school right now, to buy and to
rent. The assessed values in `@tbl-cost` are a lagging proxy; this section shows a handful of
real, current listings. It is a snapshot, not a statistic, and the post must say so.

Three sources, read two different ways. **Centris** is unchanged: web search, then one fetch per
listing quoted. **DuProprio** and **Realtor.ca** refuse a plain fetch, so they are read in a
browser through the `playwright` MCP server; the recipes, URL shapes and traps are in
`browser-listings.md`. DuProprio is the only one that adds inventory — Realtor.ca publishes the
same MLS listings as Centris, and most of its buy-side rows collapse into their Centris twin.

## What is allowed

- Web search (the `WebSearch` tool) for current listings, then opening **only the individual
  listing pages you will quote** (at most five for sale and five for rent) to confirm price,
  bedrooms and type.
- Browser retrieval of DuProprio and Realtor.ca search pages and the listing pages quoted from
  them, following `browser-listings.md`.
- Quoting, per listing: price, bedrooms, property type, street or sector, the link, and the
  date seen. Nothing else is stored.
- Attribution: "Listings as seen on Centris.ca on <date>" (or DuProprio.com, Realtor.ca).

## What is not allowed

- Automated or repeated fetching of **Centris** search results, pagination, or any scraping
  script. Centris pages are copyrighted and their terms forbid bulk use; the project brief
  records this decision, amended on 2026-11-30 for the other two sites only.
- Storing listing data in `data/` beyond the per-run CSV the tables are built from, or quoting
  more than the handful shown. The caps are counted **across all three sources**, not per source.
- Presenting listing prices as a median or a market rate. A browser makes it easy to page
  through every result; that does not make the handful quoted a sample. The Centris statistics
  tool's borough medians may be quoted separately, by hand, with attribution, if the user asks.

## Procedure

1. Name the search area from the anchor: the borough and the neighbourhood the school's site
   or borough page uses (e.g. "Le Plateau-Mont-Royal", "Villeray", "Tétreaultville",
   "Pointe-Saint-Charles"). Use the anchor the user chose in Layer 1 (permanent or temporary
   site).
2. Search Centris, in French and English, e.g.:
   - `site:centris.ca <neighbourhood> 3 chambres à vendre`
   - `site:centris.ca <neighbourhood> 3 chambres à louer`
   - `centris <neighbourhood> "3 chambres" plex OR condo OR maison`
3. Then the two browser sources, both sides each, per `browser-listings.md`: DuProprio by
   borough slug, Realtor.ca by a bounding box around the anchor. If the `playwright` server is
   unavailable, note it in the sources section and carry on with Centris alone.
4. Pick 3 to 5 per side **in total across the three sources** that are within about the zone
   radius of the anchor and have at least three bedrooms. Prefer variety of type (plex unit,
   condo, house) and of source over the cheapest.
5. Open each chosen listing once to confirm the figures; if a page will not load, quote only
   what the search result showed and mark it `unverified`. Bedroom counts come from the listing
   page, never from a search card.
6. Record the date seen (today) and the source site per listing, spelled `Centris`, `DuProprio`
   or `Realtor.ca` exactly.

## Table format for the post

```markdown
::: {.column-page}
| Type | Bedrooms | Street or sector | Asking price | Source, date seen |
|:---|---:|:---|---:|:---|
| Plex unit (upper) | 3 | rue X, near the school | $749,000 | [Centris](https://…), 2026-09-18 |

: For sale, 3+ bedrooms, within about 1 km of the anchor {#tbl-for-sale}
:::

::: {.column-page}
| Type | Bedrooms | Street or sector | Monthly rent | Source, date seen |
|:---|---:|:---|---:|:---|

: For rent, 3+ bedrooms, within about 1 km of the anchor {#tbl-for-rent}
:::
```

Follow with a `callout-warning` titled "Listings expire": these are the listings found on the
date shown, chosen for variety, not a sample; prices are asking prices; the section is not
refreshed when the post is republished. If fewer than three were found on one side, say so in
the caption and the callout.
