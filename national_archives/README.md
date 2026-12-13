# National Archives of Australia — RecordSearch harvesting

Companion notebooks scrape structured metadata from [NAA RecordSearch](https://recordsearch.naa.gov.au/)
for exhibition research (e.g. Dutch Bonegilla files). Results feed the main lifecourse
pipeline indirectly: barcodes land in the workbook column `item_id_naa`, which
`migrant_lifecourse/helpers.py` turns into thumbnail links (see [docs/PIPELINE.md](../docs/PIPELINE.md)).

## Setup

From the **repository root**:

```bash
uv sync --extra notebook --extra scraper
```

Optional dependencies (`pyproject.toml`):

| Extra | Packages | Use |
|-------|----------|-----|
| `notebook` | Jupyter, IPython | Run `.ipynb` files |
| `scraper` | `recordsearch-data-scraper`, `python-slugify` | HTTP harvest |

`python-slugify` replaces the legacy Python 2.7-only `slugify` package referenced in
older GLAM Workbench examples.

## Notebooks

| Notebook | Purpose |
|----------|---------|
| `bonegilla.ipynb` | Bonegilla-focused harvest (early example; may contain local `pip install` cells from prior machines) |
| `harvesting_items_from_a_search.ipynb` | General pattern: `RSItemSearch`, image/PDF URLs, export — adapted from [GLAM Workbench recordsearch](https://github.com/GLAM-Workbench/recordsearch/blob/master/harvesting_items_from_a_search.ipynb) |

Upstream tool docs: [RecordSearch Data Scraper](https://wragge.github.io/recordsearch_data_scraper/).

## Cache (`cache_db.sqlite`)

The scraper persists results in `national_archives/cache_db.sqlite` so interrupted
harvests can resume without re-fetching. To force a full refresh, delete this file
before re-running the harvest cells.

The cache is committed in-repo today for convenience; consider gitignoring it if
harvests grow large. Optionally register it as a manifest dataset if it becomes a
canonical input (`PLAN.md` follow-up).

## Typical workflow

1. Define search parameters in the notebook (see scraper docs for `RSItemSearch`).
2. Run harvest cells; re-run safely after interruption thanks to the SQLite cache.
3. Copy relevant **barcodes** into the lifecourse workbook `item_id_naa` column
   (4–10 digits; `isolate_barcode()` in the main pipeline extracts them from free text).
4. Rebuild timelines: `uv run make-site`.

Image URLs used in notebooks follow NAA patterns, e.g.  
`https://recordsearch.naa.gov.au/NaaMedia/ShowImage.asp?B={identifier}&S={page}&T=P`  
The exhibition HTML uses the ViewImage interface in `templates.naa_templ`.

## Provenance and etiquette

- RecordSearch has no official bulk API; scraping is for research-scale use. Respect
  rate limits and NAA terms of use.
- Do not commit harvested personal data beyond what the exhibition already publishes.