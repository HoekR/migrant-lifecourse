# Lifecourse → timeline pipeline

End-to-end flow from the Excel workbook to per-person HTML pages under `personen/`.
All paths are resolved through `data_manifest.toml` (see [DATA.md](DATA.md)); never
hardcode disk locations in new code.

## Entrypoints

| Command | Code |
|---------|------|
| `uv run make-site` | `migrant_lifecourse/build_site.py` → `build_site()` / `main()` |
| `uv run python scripts/make_site.py` | Thin wrapper around `build_site.main` |

Legacy / exploratory surfaces (hardcoded paths): `scripts.py`, `make_site.ipynb`.
The compliant path is `make-site`.

## Flow

```mermaid
flowchart LR
  subgraph inputs [hot tier]
    WB[lifecourses_workbook]
    NM[person_names]
  end
  subgraph transform [migrant_lifecourse]
    S2T[Sheet2Timeline per sheet]
    FR[frames: lifeline / profile / family]
  end
  subgraph outputs
    JL[timeline_events.jsonl + .meta.toml]
    HTML[timeline_pages / personen/*.html]
  end
  WB --> S2T
  NM --> S2T
  S2T --> FR
  FR --> JL
  FR --> HTML
```

1. **Load inputs** — `pd.ExcelFile(resolve("lifecourses_workbook"))` and
   `readnames(resolve("person_names"))`.
2. **Per-person transform** — For each `(slug, sheet_name)`, `Sheet2Timeline` parses
   the sheet and produces HTML fragments.
3. **Semi-structured export** — `flatten_events()` writes one JSON object per timeline
   row via `save_semi_structured(..., logical_name="timeline_events", ...)`.
4. **Render** — `render_pages()` writes `{slug}.html` into `resolve("timeline_pages")`
   (default `personen/`).

### `person_names` (`data/names.json`)

The manifest dataset `person_names` is a JSON object: **keys** are URL-safe slugs (output
filenames under `personen/`), **values** are the **exact** Excel sheet tab titles.

```json
{
  "frances_larder": "Frances Larder (NL-AU)",
  "johnny-young": "Johnny Young"
}
```

A typo in the sheet title yields an empty sheet parse and that person is omitted from
`build_frames()`. After adding a person in the workbook, append a matching entry here
before re-running `uv run make-site`.

## Workbook schema (per sheet)

After normalization in `Sheet2Timeline.__init__`, column headers are lowercased,
spaces become underscores, and `Unnamed:*` columns are dropped. Rows with empty
`event` are removed.

**Core columns used by the pipeline:**

| Column | Role |
|--------|------|
| `event` | Event label (required); drives timeline rows |
| `day`, `month`, `year` | Combined into `date` via `mkdate()` |
| `family_name`, `first_name`, `interpositions` | Build display name `nm` |
| `event_type` | Optional link to exhibition scheme pages (see below) |
| `notes`, `migrant_quotes` | Event body text; quotes wrapped in `<em>` |
| `source_online` | External or YouTube URLs in notes |
| `migration_card` | Migrant card image links (filename → site path) |
| `item_id_naa` | National Archives barcode → RecordSearch image URL |
| `relation` | Family relationship; used for family list and to exclude duplicate birthday rows from the timeline |
| `location`, `nationality`, `religion`, `occupation` | Person card (`Birthday` row without `relation`) |

**Timeline vs family:** Rows where `event == 'Birthday'` and `relation` is set are
family members; they feed `make_family()` but are removed from the scrolling
timeline (`sheet2timeline()`). Remaining rows alternate `left` / `right` for layout.

## `Sheet2Timeline` and HTML assembly

- **`make_event()`** — Row-wise `concat_evnt()` builds `eventtext`: event title,
  scheme links, quoted text, YouTube embeds (`pat1`), migration cards, and NAA
  thumbnails.
- **`make_personcard()`** — `<dl>` from the main subject's `Birthday` row.
- **`make_family()`** — `<ul>` of related birthdays via `concat_famevents()`.
- **`render()`** — Returns the timeline DataFrame with `date`, `eventtext`, `lr`.

`build_site.build_frames()` collects `lifeline`, `profile`, and `family` per slug;
empty sheets are skipped.

## Exhibition scheme links (`settings.schemes`)

`event_type` values (compared case-insensitively) map to path segments on
`https://migrant.huygens.knaw.nl/`:

| Workbook value (examples) | Path segment |
|---------------------------|--------------|
| `nama` | `NAMA` |
| `ngas` | `NGAS` |
| `ex-servicemen` | `empire-and-allied-ex-servicemen-scheme-1948-1955` |
| `youth program`, `visa 457`, `working holiday` | `working-holiday-scheme` |

Add new schemes in `migrant_lifecourse/settings.py` when the exhibition site gains pages.

## NAA and external links

- **YouTube** — `source_online` containing `youtube` is parsed with `pat1`
  (`v=(?P<nr>.*)`), embedded via `youtubetempl`.
- **NAA barcode** — `item_id_naa` is matched with `pat2` (`[0-9]{4,10}`), then
  linked as  
  `https://recordsearch.naa.gov.au/SearchNRetrieve/Interface/ViewImage.aspx?B={barcode}`  
  (see `templates.naa_templ`). Barcodes are often harvested with the notebooks in
  `national_archives/` (see [national_archives/README.md](../national_archives/README.md)).

## Templates and static assets

String templates live in `migrant_lifecourse/templates.py` (`tmplt`, `toptmpt`,
`container`, card/thumbnail markup). The full page wraps timeline chunks in
`container`, which references `data/timeline.css` (committed under `data/`).

## JSONL event shape

Each record from `flatten_events()` includes:

- `person_key` — slug from `names.json`
- `name`, `date`, `event` — from the lifeline row
- `event_html` — rendered `eventtext`
- `side` — `left` or `right`

Provenance sidecar `.meta.toml` is written automatically by `data_io`.

## Operational notes

- Run **`uv run python -m data_io.check`** after manifest or tier edits. A missing
  `scratch/timeline_events.jsonl` before the first build is expected (status
  `MISSING` for `timeline_events`).
- **`uv run make-site`** prints counts: people processed, event records, JSONL path,
  pages directory, pages written.
- Re-build overwrites HTML in `personen/` and refreshes the scratch JSONL; commit
  HTML only when exhibition content intentionally changes.
- **pandas &lt; 3** is required today because `Sheet2Timeline` uses
  `Series.fillna(inplace=True)` on DataFrame columns (see `AGENTS.md`, `PLAN.md`).

## Related docs

- [DATA.md](DATA.md) — tiers, datasets, `data_io` API
- [PLAN.md](../PLAN.md) — project status and follow-ups
- [AGENTS.md](../AGENTS.md) — agent constraints and layout