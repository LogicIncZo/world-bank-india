# World Bank in India — Critical Review

A data-grounded critical review of the World Bank's lending in India, 1949–2026, built by CashlessConsumer.

- **Data:** 1,113 projects · 26,704 documents · ~$140B in tracked commitments (as of the latest snapshot)
- **Perspective:** political-economy / Marxist reading of multilateral lending
- **Sources:** World Bank `search.worldbank.org` API v3 (project universe) + v2 (status, lending instrument enrichment)
- **Repo:** https://github.com/LogicIncZo/world-bank-india

## Site

React 19 + TypeScript + Vite + Tailwind CSS 4 + Recharts.

- `/` — overview, headline numbers and charts
- `/projects` — searchable/filterable project explorer
- `/analysis` — lending by decade, sector, status, instrument and document counts
- `/about` — method and perspective

## Data pipeline

Static JSON in `public/data/` is exported from the workspace dataset pipeline (not stored in this repo):

```
Datasets/world-bank-india/
├── raw/                 raw JSON from World Bank APIs
├── data.duckdb          enriched DuckDB database
├── enrich_v2.py         backfill status/lending instrument from v2 API
└── export_enriched.py   DuckDB → static JSON

public/data/
  summary.json           totals (projects, documents, commitment range)
  projects.json          project universe + enrichment
  project_list.json      lightweight project list
  by_year.json, by_decade.json, by_sector.json, by_status.json, by_lending.json
  doc_counts.json, doc_types.json, timeline.json, top_projects.json
```

## Development

```sh
npm install
npm run dev       # Vite dev server
npm run build     # tsc -b && vite build → dist/
npm run lint
npm run preview
```

`zosite.json` defines the Zo site entrypoint/build. Deploy by pushing to `main`; the site is a static SPA (`dist/`), so routing fallback is required.

## Notes

Every figure shown on the site is computed from the exported JSON. Project amounts are commitments in nominal USD; 518 of 1,113 projects carry no amount in the source data. When refreshing, rerun `export_enriched.py` from the workspace dataset and commit the updated `public/data/*.json`.

Maintained by CashlessConsumer under the LogicIncZo org.
