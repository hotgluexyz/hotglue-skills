# ETL cookiecutter archetypes

Repo: [etl-cookiecutter](https://github.com/hotgluexyz/etl-cookiecutter)

## Entry points

- Clone [etl-cookiecutter](https://github.com/hotgluexyz/etl-cookiecutter) and run **`cookiecutter .`** (nested: Simple/Transform → one-way/bidirectional → mapping style).
- `--no-input` leaf paths: `basic/`, `transformation/one-way/<mapping_style>/`, `transformation/bidirectional/<mapping_style>/`.
- Optional: `python generate_etl.py` in that repo (same scaffold prompts, sets `ETL_COOKIECUTTER_TEMPLATE`).
- Transform templates ship **`tests/test_mappings.py`** + fixtures; post-gen removes stray `test_etl.py` if present. `hooks/mapping_tests/` is the canonical copy for maintenance.

## Prompt flow

### Project folder (`repo_name`)

New directory name for the ETL repo (e.g. `acme-quickbooks-etl`).

### Script kind

| Choice | `cookiecutter` path | Meaning |
|--------|---------------------|---------|
| **Simple** | `basic` | One `etl.py`; loop over sync input; no per-stream mapping scaffold |
| **Transform** | `transformation/*` | `etl.py`, `utils.py`, one Python file per stream, mapping tests |

### Data flow (transform only)

| Choice | Value | Meaning |
|--------|-------|---------|
| One-way | `one-way` | Single job direction (import *or* export) → `streams/` |
| Bidirectional | `bidirectional` | Separate import + export jobs → `read_streams/` + `write_streams/` + `JOB_TYPE` |

### Field mappings (`mapping_style`, transform only)

| Value | Meaning |
|-------|---------|
| `fixed_mapping` | Column maps in repo (`MAPPING` per stream file) |
| `widget_custom_mapping` | Repo defaults + tenant mappings from widget (`tenant-config.json`, `FLOW`) |
| `unified_schema_accounting` | Output rows validated against hotglue-models **accounting** Pydantic classes |
| `unified_schema_crm` | Unified **CRM** models |
| `unified_schema_ecommerce` | Unified **ecommerce** models |

### Systems and streams (transform)

- **Upstream / source** — where sync input comes from (comments/docs; flow wires real connectors).
- **Downstream / target** — where transformed output is destined.
- **`input_streams`** — comma-separated tap/sync names (sync filenames).
- **`output_streams`** — comma-separated `etl-output` names; **pair by index** with input. Empty → same as input.

**Bidirectional** repeats four fields for the export job: `write_source_system`, `write_target_system`, `write_input_streams`, `write_output_streams`.

### Unified output names

Each **output** stream must be the **Pydantic class name** from the matching `hotglue-models-*` package in `requirements.txt` (e.g. `Accounts`, `Invoices`). Generated stream files **import that class** and call `validate_unified_records` in `utils.py`. Optional helper `load_unified_model()` in `utils.py` exists for dynamic lookup; stubs do not use it.

## Layout by choice

| Simple (`basic`) | Transform one-way | Transform bidirectional |
|------------------|-------------------|-------------------------|
| `etl.py` passthrough | `streams/<input>.py` | `read_streams/` + `write_streams/` |
| No `utils.py` | `utils.py` | `utils.py` + `JOB_TYPE` in `etl.py` |
| `SNAPSHOT_DIR` defined | `tests/test_mappings.py` | Same tests |

Each stream module: `map_<input_stream>(reader, output_dir, mapping=None)` and module-level `MAPPING`; export stream may differ via `output_stream` or unified class `__name__`.

Runtime paths (`sync-output/`, `etl-output/`, `snapshots/`, reader/export): [SKILL.md § Job folders](SKILL.md#job-folders-runtime-layout).

## Reference data

Use `snapshots/` for lookup/`pick` logic; not scaffolded by default.

## Agent rules

- Prefer `gs.map_fields` / declarative maps over custom Python.
- Do not invent API fields; use catalog or job `sync-output`.
- Keep stable **external id** on exports for target mapping.
- Decode nested Parquet/JSON in the ETL, not in the target.