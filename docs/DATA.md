# Data layout and manifest

Decouple code from disk layout using `data_manifest.toml` and `data_io`.

## Tiers (edit in `data_manifest.toml`)

| Tier | Role in this repo |
|------|-------------------|
| **hot** | Repo root (`.`) — committed inputs (`data/`) and rendered pages (`personen/`) |
| **scratch** | Ephemeral / intermediate outputs (`scratch/`, gitignored) |

Other tiers (`warm`, `cold`, `collab`) from the template are available if the project
later needs large canonical or archival storage.

## Day-zero checklist

1. `cp data_manifest.toml.example data_manifest.toml` — the defaults use repo-relative roots.
2. Optional: `cp data_manifest.local.toml.example data_manifest.local.toml` for per-machine overrides (gitignored).
3. `uv sync`
4. `uv run python -m data_io.check`
5. Add `[datasets.*]` entries before writing scripts that read/write data.

## Manifest overrides

Resolution order (`data_io.manifest.load_manifest_dict`):

1. **`data_manifest.toml`** in the project root (or path from `DATA_MANIFEST`).
2. **`data_manifest.local.toml`** beside it — deep-merged on top (typical use: redirect
   `warm` / `cold` tier roots on a workstation).
3. **`DATA_MANIFEST_OVERRIDE`** — deep-merged last (CI or one-off experiments).

Re-run `uv run python -m data_io.check` after any override change.

## Datasets

| Logical name | Tier | Phase | Path |
|--------------|------|-------|------|
| `lifecourses_workbook` | hot | explore | `data/Lifecourses NA tentoonstelling.xlsx` |
| `person_names` | hot | explore | `data/names.json` |
| `timeline_events` | scratch | semi | `timeline_events.jsonl` |
| `timeline_pages` | hot | semi | `personen/` |

## Three-phase pipeline

| Phase | Format | Save via |
|-------|--------|----------|
| explore | xlsx, json, ad-hoc notebooks | (read only) |
| semi | jsonl + `.meta.toml` | `save_semi_structured(...)` |
| frozen | parquet + `.meta.json` | `save_parquet(...)` |

Promote to Parquet only after schema review.

## API

```python
from data_io import resolve, load, save_semi_structured, save_parquet

workbook = resolve("lifecourses_workbook")   # -> absolute Path
names = load("person_names")                  # -> parsed JSON dict

save_semi_structured(
    records,
    logical_name="timeline_events",
    parent_sources=["lifecourses_workbook"],
    description="Flattened per-event lifecourse records.",
    script=__file__,
)
```

## Legacy / orphan files

The dighum_template `llm_archivist` tools (`archive-inventory` / `archive-scan`) are **not**
vendored here (no LLM archival need yet). If you migrate legacy exports without `data_io`
sidecars, clone [llm_archivist](https://github.com/HoekR/llm_archivist) and follow
`dighum_template/docs/NEW_REPO.md` §5. Do **not** run archivist tools on `data_io` outputs.

## `data_io.check`

`uv run python -m data_io.check` prints tier roots and every resolved dataset path with
`ok` or `MISSING`. It exits **0** only when every listed path exists on disk.

Before the first `uv run make-site`, `timeline_events` is normally **MISSING** and the
command exits **1** even when inputs are fine. After a successful build, all four dataset
rows should show `ok`.

Use the command after editing `data_manifest.toml`, creating `scratch/`, or copying a
machine-local manifest from the example file.

## Testing

`uv run pytest -q` exercises the vendored `data_io` package (manifest resolution, JSONL +
`.meta.toml` provenance, Parquet sidecars) using temporary manifests in `tests/`. It does
not run the lifecourse HTML build; use `uv run make-site` for an integration smoke test.

## Troubleshooting

| Symptom | Likely cause | Action |
|---------|----------------|--------|
| `timeline_events` shows **MISSING** in `data_io.check` | JSONL is created only by `uv run make-site` | Run `make-site` once, or ignore until first build |
| `data_io.check` exits 1 but only `timeline_events` is **MISSING** | Normal before the first build (see above) | Run `make-site`, or accept exit 1 in CI until scratch JSONL exists |
| `data_io.check` exits 1, tier or input **MISSING** | `data_manifest.toml` missing, wrong `root`, or workbook not present | `cp data_manifest.toml.example data_manifest.toml`; run commands from repo root |
| `TierUnavailableError` for `scratch` | `scratch/` directory does not exist | `mkdir scratch` or adjust `[tiers.scratch].root` |
| `make-site` finds 0 people | Empty sheets or `names.json` keys do not match sheet titles | Align `data/names.json` values with Excel tab names exactly |
| Person page missing family block | No `Birthday` rows with `relation` set | Add family rows in workbook or expect empty `<ul>` |
| Scheme link not clickable | `event_type` not in `settings.schemes` | Add mapping in `migrant_lifecourse/settings.py` |
| NAA thumbnail missing | `item_id_naa` empty or no 4–10 digit barcode | Populate from RecordSearch harvest; see `national_archives/README.md` |

Pipeline behavior (columns → HTML) is documented in [PIPELINE.md](PIPELINE.md).
