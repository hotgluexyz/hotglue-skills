# ETL patterns (add when building, not at scaffold)

## Comments

Follow the **Comments** section in [SKILL.md](SKILL.md): section-level flow in `map_*`, thin branch notes in `etl.py`, no redundant line comments.

## `drop_redundant`

Use when a tap stream is **non-incremental** and you want to skip unchanged rows after or before mapping.

```python
pk = primary_key or reader.get_pk(stream)
df = gs.drop_redundant(df, stream, SNAPSHOT_DIR, pk=pk)
```

## Local run

Job folder layout: [SKILL.md § Job folders](SKILL.md#job-folders-runtime-layout).

```bash
uv venv --python 3.10 --seed .venv
uv pip install --python .venv/bin/python -r requirements.txt
ROOT_DIR="$JOB_DIR" JOB_TYPE=read .venv/bin/python etl.py
```

`JOB_TYPE=read` — runs `read_streams/` in bidirectional scaffolds (import job). `JOB_TYPE=write` — runs `write_streams/` (export job, default). Set the same value as the hotglue job you are reproducing.

## Debugging failed jobs

`hotglue jobs download <job-root>` and reproduce with that `sync-output/` before another remote run.

## Deploy

Deploy `etl.py`, stream modules (`streams/` or `read_streams` / `write_streams`), `utils.py`, and `requirements.txt` from a clean directory.