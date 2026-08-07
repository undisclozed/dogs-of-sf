# The Dogs of San Francisco — SIL K9 Census Brief

A single-page data story on San Francisco's dog-license registry — 82,070 license
events, 51,379 unique dogs, 412 breeds, 13,525 names, 26 zip zones — rendered as a
declassified intelligence brief (SIL "fresh/report" template lane).

Inspired by [thedogsofsf.com](https://thedogsofsf.com/) by
[@rmcentush](https://x.com/rmcentush), who obtained the underlying records through a
San Francisco Sunshine Ordinance request. This is a tribute re-reading of their
published aggregate statistics, not an affiliation.

## Data & provenance

- `data/aggregates.json` — the public aggregate payload served by thedogsofsf.com's
  own front page (`/api/aggregates`), fetched **once** on 2026-08-07. No per-dog
  records are held here.
- Their `robots.txt` disallows crawling of `/api/*`; no API enumeration or bulk
  crawling was performed — the single aggregate fetch is the same payload every
  visitor's browser loads.
- San Francisco publishes **no** row-level dog-license open dataset: the DataSF
  inventory lists ACC's "Animal and Tag" / "License History" tables as
  Level 2–4 (internal/protected). A records request for the raw file is drafted in
  [`RECORDS-REQUEST.md`](RECORDS-REQUEST.md); if fulfilled, this site can be rebuilt
  from primary records.

## Run

Static site, no build step:

```sh
python3 -m http.server 8471
# open http://localhost:8471/
```

`index.html` + `data.js` (generated from `data/aggregates.json`) is the whole app.
