# ETL patterns (add when building, not at scaffold)

## Comments

Follow the **Comments** section in [SKILL.md](SKILL.md): section-level flow in `map_*`, thin branch notes in `etl.py`, no redundant line comments.

## `drop_redundant`

Use when the tap is **non-incremental** and you want to skip unchanged rows after mapping. Add in `etl.py` when needed:

```python
pk = reader.get_pk(stream) or []
df = gs.drop_redundant(df, stream, SNAPSHOT_DIR, pk=pk)
```

## Reference data / `pick`

Use **`snapshots/`** for lookup tables. When you need `pick` or `other_data`, load explicitly in `etl.py` or `utils.py` — not scaffolded by default.

## Smoke tests

After the script runs locally on real job artifacts, colocate tests with **hotglue-smoke-test-elt** (`__smoke-tests__/`, `record-etl.py`). Do not invent `sync-output`; use job download or user-provided fixtures.

## Local run

```bash
uv venv --python 3.10 --seed .venv
uv pip install --python .venv/bin/python -r requirements.txt
ROOT_DIR="$JOB_DIR" JOB_TYPE=read .venv/bin/python etl.py
```

`JOB_TYPE=read` — connector → ETL → target. `JOB_TYPE=write` — source → ETL → connector.

## Debugging failed jobs

`hotglue jobs download <job-root>` and reproduce with that `sync-output/` before another remote run.

## Deploy

Deploy `etl.py`, stream modules (`streams/` or `read_streams` / `write_streams`), `utils.py`, and `requirements.txt` from a clean directory.