---
name: creating-hotglue-etl-scripts
description: >-
  Scaffold and implement Hotglue gluestick/pandas ETL transformation scripts via
  etl-cookiecutter. Use when creating a new transformation from scratch or
  extending an existing etl.py (mappings, streams, bidirectional flows).
---

# Creating Hotglue ETL scripts

**Focus:** new scripts from the cookiecutter and job-ready `etl.py`. For updates to an existing repo, reuse the same patterns; change only the streams/mappings involved.

## Before you code

1. Read **hotglue-docs** MCP (or [docs index](https://docs.hotglue.com/llms.txt)) for gluestick and job layout.
2. Read [cookiecutter-archetypes.md](cookiecutter-archetypes.md) for wizard choices (Simple vs Transform, one-way vs bidirectional, mapping style).
3. Read [patterns.md](patterns.md) when adding drop_redundant, reference data, smoke tests, or deploy.

## Scaffold (new script)

```bash
git clone https://github.com/hotgluexyz/etl-cookiecutter.git
cd etl-cookiecutter
cookiecutter --version   # need ≥ 2.3; else use ./scaffold or ./cookiecutter-etl
cookiecutter .           # or: ./cookiecutter-etl
```

Fallback: `python generate_etl.py` (same choices, fewer PATH surprises).

### Wizard labels → config values

| You choose | Internal | Notes |
|------------|----------|--------|
| Simple | `basic` | Repo name only |
| Transform | `transformation` | Then one-way or bidirectional |
| One direction | `one-way` | `streams/` |
| Both directions | `bidirectional` | `read_streams/` + `write_streams/` |
| Fixed mapping | `fixed_mapping` | Maps in repo Python only |
| Hotglue widget custom mapping | `widget_custom_mapping` | User field mapping from widget + `tenant-config.json` |
| Hotglue unified * schema | `unified_schema_{accounting,crm,ecommerce}` | + Pydantic validation |

### `--no-input` examples

```bash
cookiecutter .../etl-cookiecutter/basic --no-input repo_name=my-etl

cookiecutter .../transformation/one-way --no-input \
  repo_name=my-etl mapping_style=fixed_mapping \
  source_system=HubSpot target_system=Platform \
  input_streams=contacts output_streams=Contacts

cookiecutter .../transformation/bidirectional --no-input \
  repo_name=my-etl mapping_style=widget_custom_mapping \
  source_system=... target_system=... input_streams=... output_streams=... \
  write_source_system=... write_target_system=... \
  write_input_streams=... write_output_streams=...
```

Generated repo `AGENTS.md` points here — **this skill is the source of truth**.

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

- Declarative maps: gluestick [MAPPING.md](https://github.com/hotgluexyz/gluestick/blob/main/MAPPING.md) (`lookup`, dot paths, `const`, `pick`).
- **Fixed mapping:** edit `mapping` in each `streams/<name>.py` (or read/write stream modules).
- **Widget custom mapping:** same files; runtime merges `hotglue_mapping` via `utils.tenant_mapping_overrides` / `tenant-config.json`.

One-way stream names: **comma lists pair by index** (1st input → 1st output). For **unified** schemas, each **output** name must equal the hotglue-models class name (`Account`, `Invoice`, …); `load_unified_model(output_stream)` picks the validator per stream module.

## Implementation checklist (new script)

1. Confirm streams exist in `sync-output/` (from job download or tap run).
2. Edit stream modules — each has a `mapping` dict (and optional `output_stream`).
3. Use `reader.input_files` — never `eval(str(reader))`.
4. Export via `gs.to_export` (Singer default); nested objects use `allow_objects=True` when required.
5. Set stable **external id** on every exported record.
6. Add Python only where declarative mapping cannot express the rule; shared logic in `utils.py`.
7. Run `tox` / pytest; record smoke tests when the user provides job fixtures.
8. Comment enough to follow the script flow (see **Comments** below).

Pin deps so pandas imports in the job runtime, e.g.:

```text
gluestick>=3.0.22
pandas
```

Use a **dedicated ETL venv**, not tap/target venvs.

## Comments

ETL scripts are read top-to-bottom during reviews and incident debugging. Comment for **flow**, not line-by-line narration.

- **Do:** module docstring stating job direction and output streams; brief section headers before major steps in `map_*` (load inputs, join snapshots, apply business rules, map fields, export); one-line **why** on non-obvious rules (dedup keys, status overrides, snapshot semantics, cross-stream args from `etl.py`).
- **Don’t:** restate obvious code (`# merge on id`), comment every pandas line, or duplicate what the mapping already documents.
- **`etl.py`:** comment the read vs write branch and anything resolved once for multiple streams (tenant config, audience filters, shared dataframes passed downstream).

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