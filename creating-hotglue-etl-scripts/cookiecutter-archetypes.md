# ETL cookiecutter archetypes

Repo: [etl-cookiecutter](https://github.com/hotgluexyz/etl-cookiecutter)

Cookiecutter **≥ 2.3** uses nested prompts (use `./cookiecutter-etl`, `./scaffold`, or fix PATH so `cookiecutter --version` is not 2.1.x).

## Prompt flow

1. **What kind of script?**
   - **Simple** (`basic`) — minimal `etl.py`, no field mapping scaffold
   - **Transform** (`transformation`) — mapping-driven layout + `utils.py`

2. **Transform only — does data move one way or both?**
   - **One direction** (`one-way`) — single job (import *or* export)
   - **Both directions** (`bidirectional`) — separate **import** and **export** jobs (`JOB_TYPE` `read` / `write`)

3. **Where do field mappings live?** (`mapping_style`)

| Menu label | Value | Repo behavior |
|------------|-------|----------------|
| **Fixed mapping** — field maps live only in this repo | `fixed_mapping` | `mapping` dict per stream in `streams/*.py` or `read_streams` / `write_streams` |
| **Hotglue widget custom mapping** — user-defined field mapping set in the widget | `widget_custom_mapping` | Same + merge `hotglue_mapping` from `tenant-config.json` at runtime |
| **Hotglue unified accounting schema** | `unified_schema_accounting` | Above + `validate_unified_records` via `load_unified_model(output_stream)` |
| **Hotglue unified CRM schema** | `unified_schema_crm` | Same |
| **Hotglue unified ecommerce schema** | `unified_schema_ecommerce` | Same |

For unified schemas, **each output stream name must match the Pydantic class name** in `hotglue-models-*` (e.g. `Account`, `Invoice`, `Contact`) — validation uses that name per stream.

4. **Systems and streams** (plain language in the wizard)
   - One-way: upstream/downstream names + comma-separated input/output stream names (paired by position)
   - Bidirectional: same for **import** job, then again for **export** job (`write_*` keys in cookiecutter)

Prefer `python generate_etl.py` when Cookiecutter cannot nest prompts.

## Layout by choice

| Simple (`basic`) | Transform one-way | Transform bidirectional |
|------------------|-------------------|-------------------------|
| `etl.py` passthrough | `streams/<name>.py` | `read_streams/` + `write_streams/` |
| No `utils.py` | `utils.py` | `utils.py` + `JOB_TYPE` branch in `etl.py` |

Each stream module: `map_<stream>(reader, output_dir)` and a module-level `mapping` dict (optional `output_stream` when export name ≠ tap stream).

## Reference data

Use `snapshots/` when you add lookup/`pick` logic; not scaffolded by default.

## Export

Templates use `gs.to_export` (Singer default). Env `DEFAULT_EXPORT_FORMAT` = `csv` or `parquet` if needed.

## Agent rules

- Prefer `gs.map_fields` / declarative maps over custom Python.
- Do not invent API fields; use catalog or job `sync-output`.
- Keep stable **external id** on exports for target mapping.
- Decode nested Parquet/JSON in the ETL, not in the target.