# Retrieving listings in a browser

Centris is **not** retrieved this way. It keeps the procedure in `listings.md`: web search, then
one fetch per listing quoted. This file covers only the two sites that refuse a plain fetch and
therefore need the Playwright MCP browser: **DuProprio** and **Realtor.ca**.

The browser is the author's own Chrome, driven through the `playwright` MCP server declared in
`.mcp.json` (`--extension` mode). It is an agent-time tool: no script in `scripts/` can call it,
so this step happens during the run, never in the pipeline. If the server is not connected, say
so and fall back to Centris-only; do not block the report on it.

## Extract with JavaScript, not snapshots

`browser_snapshot` on a search page runs over a thousand lines and buries the figures. Use
`browser_evaluate` and return a compact object instead:

```js
() => {
  const count = document.body.innerText.match(/Results:\s*([\d,]+)/);
  const cards = [...document.querySelectorAll('a[href^="/real-estate/"]')]
    .map(a => (a.getAttribute('aria-label') || a.innerText || '').replace(/\s+/g, ' ').trim())
    .filter(t => t.length > 20);
  return { results: count ? count[1] : null, sample: [...new Set(cards)].slice(0, 10) };
}
```

## DuProprio

For-sale-by-owner, so its inventory is **not** on MLS and overlaps neither Centris nor
Realtor.ca. This is the source that actually widens coverage.

| | |
|:---|:---|
| For sale | `https://duproprio.com/en/montreal/<borough-slug>` |
| For rent | `https://duproprio.com/en/rental/montreal/<borough-slug>` |
| More pages | append `?pageNumber=N` |
| Listing page | `/en/montreal/<borough-slug>/<type>-for-sale/hab-<address>-<id>` |

Borough slugs follow the city's own names: `villeray-st-michel-parc-extension`,
`mercier-hochelaga-maisonneuve`, `rosemont-la-petite-patrie`,
`cote-st-luc-hampstead-montreal-ouest`. The borough is the finest granularity the URL offers and
there is no bedroom filter in it, so filter the cards yourself.

- **Never take the bedroom count from a search card.** A card badge read `2 2` for a condo whose
  listing page confirmed three bedrooms. Open the listing page for every listing quoted.
- **Both the sale and the rental borough pages leak other boroughs.** The Rosemont sale page
  returned Mercier, Plateau and Villeray cards; the Villeray rental page returned Rosemont,
  Ahuntsic and Ville-Marie. Filter on the **URL path**, not the card's neighbourhood label — the
  path always carries the right borough, and a label-based filter silently drops good rows
  (it found 3 where the path found 27 on the same page).
- **Rental URLs encode the size**, Québec style: `/3-1-2-for-rent/` is a 3½ (one bedroom),
  `/5-1-2-for-rent/` a 5½ (three bedrooms). Filter the list on `5-1-2` or larger before opening
  anything; it is the bedroom filter the sale pages lack.
- The listing page also carries the **municipal assessment**, the year of construction and
  room-by-room dimensions. The assessment is worth quoting beside the asking price: it is the
  same quantity `@tbl-cost` reports island-wide, for this one property. It is still an
  assessment, not a market price, and the post says so.

## Realtor.ca

The MLS feed, so its inventory is **the same as Centris's**. It earns its place by being
precisely queryable, not by adding properties. Its map search takes geography and filters
directly in the URL hash, which suits the kilometre circle `zone_stats.py` already works in.

```
https://www.realtor.ca/map#view=list&Sort=6-D&PropertyTypeGroupID=1
  &TransactionTypeId=2        # 2 = for sale, 3 = for rent
  &PropertySearchTypeId=0
  &BedRange=3-0               # 3 or more bedrooms
  &LatitudeMin=…&LatitudeMax=…&LongitudeMin=…&LongitudeMax=…
  &ZoomLevel=14&CurrentPage=1
```

Derive the bounds from the anchor chosen in Layer 1. At Montreal's latitude one kilometre is
about 0.0090° of latitude and 0.0128° of longitude, so a 1 km box around `(lon, lat)` runs
`lat ± 0.009`, `lon ± 0.0128`. A rectangle around a circle spills into neighbouring quartiers;
that is harmless, because `listings_assign.py` geocodes each listing and attributes it to the
nearest school anyway.

- **Reload after every change to the hash.** Changing only the fragment does not re-run the
  search: a rent query issued that way returned the identical 64 **sale** listings, with no error
  and nothing on screen to show it had been ignored. After `browser_navigate`, call
  `browser_evaluate` with `() => { location.reload(); }` and read the results only then. Check
  that the prices match the side asked for — monthly figures for rent, six-figure for sale —
  before recording anything.
- **`BedRange=3-0` admits `2 + 1`.** Realtor.ca writes `3 + 1 Bedrooms` where the `+ 1` is an
  extra room, often a basement, and a `2 + 1` home passes a nominal three-bedroom filter. Read
  the first number; treat `2 + 1` as two bedrooms and drop it.
- Some asking prices read `+ GST + QST`, which marks new construction and is not comparable with
  a resale price. Keep the suffix in the table.
- Cards carry price, full civic address, bedrooms, bathrooms, square feet and the brokerage.
- **For a plex, the card and the listing page disagree.** A duplex on avenue De Gaspé showed
  `3 Bedrooms` in the result list and `Bedrooms 2` on its own page, because what matters for a
  plex is the unit actually available, not the building. Prefer single dwellings for the tables
  and say in the post that plexes were excluded, as the old Layer 3 did for the opposite reason.
- On the listing page the summary strip puts each **number before its label**, so a naive
  "label then next line" read returns the following field's value. Read the line *before*
  `Bedrooms`. The labelled detail table below it is the reliable source for building type,
  square footage and year built.

## Check the distance before quoting anything

Street names mislead: in the first run three candidates that read as local — on Marquette and
Saint-André, streets that do run past the schools — geocoded 1.2 to 1.3 km out and had to be
dropped. Geocode each shortlisted address with `scripts/geocode.py` and compute the distance to
the nearer school before it reaches a table.

Nominatim **ignores the civic number** when the query is just a street and a city: "7694 rue
Saint-André, Montréal" returns a Plateau street centroid 1.3 km from the real address. Always
qualify with the borough or the quartier — "7694 rue Saint-André, Villeray, Montréal" — and
sanity-check that the returned borough is the one asked for.

## Recording what was found

Fill the usual columns (`listings.md` for the school report,
`quartier-report/references/listings.md` for the quartier one) with `source` set to `Centris`,
`DuProprio` or `Realtor.ca` exactly, since `listings_assign.py` ranks on those names when it
collapses duplicates. `url` is the listing page. The volume caps do not change and are counted
**across all three sources**, not per source.

Because Centris and Realtor.ca publish the same MLS listings, expect most Realtor.ca rows on the
buy side to collapse into their Centris twin; `listings_assign.py` reports how many it dropped.
That is the expected outcome, not a bug.
