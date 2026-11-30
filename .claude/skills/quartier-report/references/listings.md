# Layer 3 for a quartier: listings per school

Same rules and the same three sources as `school-report/references/listings.md` (Centris by web
search; DuProprio and Realtor.ca in a browser per `school-report/references/browser-listings.md`;
open a listing page at most once to confirm, quote price, bedrooms, type, street or sector, link
and date seen, never store beyond what is quoted, never present as a statistic). What differs:
the search is done **per school**, the volume is **2 to 3 per side per school across all three
sources**, and every listing is **attributed to the school whose building is nearest** so it
appears once even though neighbouring kilometres overlap.

A quartier run multiplies the browser work by the number of schools, so keep to Centris plus one
browser source per school unless the user asks for all three; eight schools over two sides and
three sources is close to fifty queries, each needing its own page load.

## The CSV the skill fills

`data/derived/area_<slug>_listings.csv`, one row per listing:

```
side,type,bedrooms,street_or_sector,address,price,url,source,date_seen,school_hint
buy,Condo,3,"rue Lajeunesse, near Jarry","7272 rue Lajeunesse",539000,https://…,Centris,2026-10-07,762107
rent,Apartment,3,"rue Drolet","7372 rue Drolet",2350,https://…,Centris,2026-10-07,762107
```

- `side` is `buy` or `rent`; `price` is the asking price or the monthly rent, digits only.
- `address` is what the listing shows (civic number and street); it is geocoded by
  `listings_assign.py` through Nominatim (cached, one request per second). When a listing only
  gives a sector, leave `address` empty and fill `school_hint` with the code of the school it
  was searched for; the script then uses that school.
- `url` is the listing page when it has one, otherwise the neighbourhood search page it was
  read on; duplicates by `url` are dropped, so prefer listing pages.
- `source` is the site name, spelled `Centris`, `DuProprio` or `Realtor.ca` exactly:
  `listings_assign.py` ranks on those names when it collapses a property found on two sites
  (Centris wins, then Realtor.ca, then DuProprio) and reports how many it dropped.

## Searching per school

Use the school's address and the quartier name, in French and English, for example
`site:centris.ca Villeray "3 chambres" à vendre rue Sagard OR Saint-Barthélemy`, then the
rent equivalent. Aim for variety of type across the quartier rather than the cheapest. Stop at
3 per side per school; fewer is fine and the tables say which schools got none.

## In the post

`listings_assign.py` emits `tbl-for-sale` and `tbl-for-rent` grouped by school, plus a line
naming the schools with no listing on each side. Follow them with the `callout-warning`
"Listings expire" from the school-report template, adapted: the date, "chosen for variety",
"asking prices", "each listing shown once under its nearest school", "not refreshed".
