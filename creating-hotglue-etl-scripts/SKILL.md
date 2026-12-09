---
name: creating-hotglue-etl-scripts
description: >-
  Scaffold and implement Hotglue gluestick/pandas ETL transformation scripts via
  etl-cookiecutter. Use when creating a new transformation from scratch or
  extending an existing etl.py (mappings, streams, bidirectional flows).
---

# Creating Hotglue ETL scripts

**Focus:** new scripts from the cookiecutter and job-ready `etl.py`. For updates to an existing repo, prefer reusing existing patterns; change only the streams/mappings involved.

## Before you code

1. Read **hotglue-docs** MCP (or [docs index](https://docs.hotglue.com/llms.txt)) for gluestick and job layout.
2. Read [cookiecutter-archetypes.md](cookiecutter-archetypes.md) for scaffold prompt choices (Simple vs Transform, one-way vs bidirectional, mapping style).
3. Read [patterns.md](patterns.md) when adding drop_redundant, reference data, smoke tests, or deploy.

## Job folders (runtime layout)

Paths are under **`ROOT_DIR`** (env var, default `.`).

| Folder | Role |
|--------|------|
| `sync-output/` | Tap/sync **input**. `Reader` keys = basename minus extension, then strip the segment after the **last** hyphen (e.g. `customers-20240101.parquet` → `customers`). Multi-hyphen suffixes keep extra hyphens (e.g. `customers-2024-01-01.parquet` → `customers-2024-01`). Use `reader.input_files` if unsure. |
| `etl-output/` | **Output** after transform (`gs.to_export`). Target connector reads here. |
| `snapshots/` | Optional state between runs; **widget mapping** uses `tenant-config.json` here. Basic scaffolds define `SNAPSHOT_DIR`; transform may add lookup/snapshot helpers. |

### Reader and export

- **`gs.Reader(INPUT_DIR)`** — `reader.get(stream_name, catalog_types=True)` reads `sync-output/`; only **`.csv`** and **`.parquet`** by default.
- **`gs.to_export(df, stream_name, output_dir, keys=...)`** — writes under `etl-output/`.
- **`DEFAULT_EXPORT_FORMAT`** env (default **`singer`**): `singer` | `parquet` | `json` | `jsonl` | `csv`. Override per call with `export_format=`.

## Scaffold (new script)

**Cookiecutter ≥ 2.3 is required** — older versions fail against this template. Install or upgrade before scaffolding:

```bash
pip install 'cookiecutter>=2.3'
```

From a clone of [etl-cookiecutter](https://github.com/hotgluexyz/etl-cookiecutter) (nested prompts on **`main`** after the cookiecutter PR merges): **`cookiecutter .`**. Optional: `python generate_etl.py` or `./scaffold` (same repo; sets `ETL_COOKIECUTTER_TEMPLATE` for mapping-test copy).

**Cookiecutter asks in this order:** Simple vs Transform → one-way vs bidirectional → **mapping style** → repo/system/stream questions. Leaf dirs:

- `basic/`
- `transformation/one-way/<mapping_style>/` (e.g. `widget_custom_mapping/`)
- `transformation/bidirectional/<mapping_style>/`

```bash
git clone https://github.com/hotgluexyz/etl-cookiecutter.git
cd etl-cookiecutter
cookiecutter .           # or: python generate_etl.py
```

### Prompt choices → config values

| You choose | Internal | Notes |
|------------|----------|--------|
| Simple | `basic` | Repo name only |
| Transform | `transformation` | Then one-way or bidirectional |
| One direction | `one-way` | `streams/` |
| Both directions | `bidirectional` | `read_streams/` + `write_streams/` |
| Fixed mapping | `fixed_mapping` | Maps in repo Python only |
| Hotglue widget custom mapping | `widget_custom_mapping` | No stream prompts; `etl.py` calls `run_widget_streams()` |
| Hotglue unified * schema | `unified_schema_{accounting,crm,ecommerce}` | + Pydantic validation |

### `--no-input` examples

```bash
cookiecutter .../basic --no-input repo_name=my-etl

cookiecutter .../transformation/one-way/fixed_mapping --no-input \
  repo_name=my-etl source_system=HubSpot target_system=Platform \
  input_streams=contacts output_streams=Contacts

cookiecutter .../transformation/bidirectional/widget_custom_mapping --no-input \
  repo_name=my-etl source_system=... target_system=... \
  write_source_system=... write_target_system=...
```

“Scaffolded repos include AGENTS.md with a link to this skill; don’t treat the cookiecutter README as authoritative.” 

## Generated layout (after cookiecutter)

| Scaffold | `etl.py` | Stream modules |
|----------|----------|----------------|
| **basic** | Loop `reader.input_files`; edit `transform()` | None |
| **one-way** (fixed / unified) | Calls `streams.map_*` | `streams/<input>.py` |
| **one-way widget** | `run_widget_streams(reader, OUTPUT_DIR, FLOW_ID)` | None — pairs from tenant config at runtime |
| **bidirectional** (fixed / unified) | `JOB_TYPE` → `read_streams/` or `write_streams/` | Streams listed at scaffold time |
| **bidirectional widget** | Same as one-way widget | None |

**`JOB_TYPE`** (bidirectional only): `read` runs the **import** branch (`read_streams/`); `write` runs **export** (`write_streams/`). Default is `write`. Match the hotglue job direction when testing locally.

## Choose the right shape

| Need | Cookiecutter |
|------|----------------|
| Custom pandas only | **Simple** (`basic`) |
| Field maps in repo code | **Transform** + **Fixed mapping** |
| Widget field mapping per tenant | **Transform** + **Hotglue widget custom mapping** |
| Import and export as separate jobs | **Transform** + **Both directions** |
| Unified vertical models | **Transform** + unified accounting / CRM / ecommerce schema |

Upgrade **Simple → Transform** without regenerating: add `utils.py`, stream modules under `streams/` (or `read_streams` / `write_streams`), and the loop pattern from `etl_declarative.py` / `etl_bidirectional.py` in the cookiecutter template.

## Implement mappings

- **Fixed mapping:** edit module-level `MAPPING` in each stream file (`streams/` or `read_streams/` / `write_streams/`).
- **Widget custom mapping:** Implement in `utils.py` only (`run_widget_streams`, `tenant_custom_mapping`, `export_stream_for`, …). Read `snapshots/tenant-config.json` via `FLOW`; `stream_name_mapping` + field maps drive which sync files are read and exported (`JOB_TYPE` inverts names on write jobs). Optional sample mapping: `hooks/widget_scaffold_tenant_config.json` copied to `snapshots/` in examples — not required for production jobs.

**Fixed / unified only:** **input** streams you list at scaffold time → sync basenames + `streams/` (or `read_streams` / `write_streams`) modules. **Output** streams → `etl-output` names; lists **pair by index** (empty output → same as input).

### Unified schema

- Each **output** stream you list at scaffold time must be a **Pydantic class name** from the pinned `hotglue-models-*` package (`Accounts`, `Invoices`, …).
- Each **input** stream stays the tap/sync name (`customers`, `invoices`, …).
- Generated stubs: `from hotglue_models_*.<module> import <Class>`, then `validate_unified_records(df, Class)` before export. Resolve `# TODO(agent): Confirm … exists` before shipping.
- Scaffold uses **`etl_unified.py`** (no `FLOW` / widget overrides). Use **widget** or **fixed** archetype if you need tenant overrides with unified validation in stream files.

### Stream modules (fixed / unified)

One file per **input** stream. Default export uses `keys=["id"]` (team standard for targets). **basic** template uses `reader.get_pk(stream)` instead — only use catalog PKs when there's no transformation.

## Implementation checklist (new script)

1. Confirm streams exist in `sync-output/` (from job download or tap run).
2. **Widget:** confirm `tenant-config.json` + `FLOW` cover the streams you expect; no per-stream files to add.
3. **Fixed / unified:** edit stream modules — `MAPPING` dict; unified stubs add validation before export.
4. **Bidirectional (non-widget):** `etl.py` branch matches the job (`JOB_TYPE` `read` vs `write`).
5. Use `reader.input_files` or `reader.get(stream)` — never `eval(str(reader))`.
6. Export via `gs.to_export` (Singer default). Do not pass `allow_objects` — gluestick sets it internally for Singer export.
7. Set stable **external id** on every exported record (default map often `externalId` ← tap `id`).
8. Add Python only where declarative mapping cannot express the rule; shared logic in `utils.py`.
9. Run `tox` / pytest; record smoke tests when the user provides job fixtures.
10. Comment enough to follow the script flow (see **Comments** below).

Pin deps so pandas imports in the job runtime, e.g.:

```text
gluestick>=3.0.22
pandas
```

Use a **dedicated ETL venv**, not tap/target venvs.

## Comments

ETL scripts are read top-to-bottom during reviews and incident debugging. Comment for **flow**, not line-by-line narration.

- **Do:** module docstring stating job direction and output streams; brief section headers before major steps in `map_*` (load inputs, join snapshots, apply business rules, map fields, export); one-line **why** on non-obvious rules (dedup keys, status overrides, snapshot semantics, cross-stream args from `etl.py`).
- **Don’t:** restate obvious code (`# merge on id`), comment every pandas line, or duplicate what the mapping already documents, re-format existing code.
- **`etl.py`:** comment job direction / systems; for fixed+bidirectional, the read vs write branch; for widget, note that mapping is tenant-driven via `run_widget_streams`.

Prefer named helpers over long commented blocks; the helper name plus a short comment on the call site is usually enough.

## Updating an existing script

1. Read `etl.py`, `utils.py`, and stream modules (`streams/` or `*_streams/`).
2. Match existing style; minimal diff.
3. Re-run local job or smoke tests after mapping changes.

### Bidirectional / legacy monolith → streams

When porting a single `etl.py` with `JOB_TYPE` branches (e.g. DonorPerfect ↔ Mailchimp):

| Legacy branch | New layout |
|---------------|------------|
| `JOB_TYPE == "write"` (source tap → target connector) | `write_streams/<output>.py` with `map_<stream>(reader, output_dir)` |
| `JOB_TYPE == "read"` | `read_streams/<output>.py` — name files after **ETL output** stream (e.g. `donors`, `dp_contacts`), not the tap stream |
| Shared pandas/helpers | `utils.py` |
| One-time API/snapshot glue | Stream module that owns it (e.g. `custom_fields`) or `utils.py` |

**`etl.py` stays thin:** resolve cross-stream config once (audience `list_name`, env paths), then explicit calls — no handler dicts:

```python
if os.environ.get("JOB_TYPE", "write") == "read":
    ctx = donors.map_donors(reader, OUTPUT_DIR, allowed_list_ids)
    dp_contacts.map_dp_contacts(reader, OUTPUT_DIR, list_members=ctx, allowed_list_ids=allowed_list_ids)
else:
    custom_fields.map_custom_fields(reader, OUTPUT_DIR)
    contacts.map_contacts(reader, OUTPUT_DIR)
```

Each `map_*` owns read → transform → `gs.to_export`. Pass typed extras (dataframes, frozensets) only when a downstream stream reuses upstream work.

## Related skills

- **understanding-hotglue-jobs** — failed job artifacts
- **hotglue-smoke-test-elt** (plugin) — colocated ETL smoke tests