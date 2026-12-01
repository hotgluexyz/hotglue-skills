---
name: recording-target-smoke-tests
description: >-
  Colocated VCR smoke tests for hotglue Singer targets via hotglue-smoke-test
  (record, generate, run). Use when adding or updating __smoke-tests__,
  record-vcr.py, test cases, cassette scrub rules, expected_output/state.json,
  CI smoke workflows, or debugging target smoke test failures across target-* repos.
---

# Target smoke tests (colocated)

Hotglue **target** repos run offline regression tests from `__smoke-tests__/` using the PyPI package **`hotglue-smoke-test`** and a repo-specific `record-vcr.py`.

## Mental model

| Mode | Network | Writes | Purpose |
|------|---------|--------|---------|
| `record` | Live API | `fixtures/vcr.yaml` **and** `data.singer` (scrub) | Capture HTTP; rewrite Singer + cassette with one value map |
| `generate` | VCR replay | `expected_output/state.json` | Refresh golden target stdout |
| `run` | VCR replay | `test_runtime/state.json` | Compare runtime vs golden (CI) |

Pipeline: **record → generate → run**. CI only runs **`run`**. `hotglue-smoke-test run` with no case name is the same as `'*'`.

Targets replay **`data.singer` on stdin** and capture **stdout** to `state.json` (not tap catalogs).

**Record rewrites `data.singer` in place.** Live values go in before record; commit the **scrubbed** `data.singer` + `vcr.yaml` pair. Do not restore live IDs. Record **exits** if `data.singer` already contains `Fake-` or `-Fallback-scrubbed-`.

## Repo layout

```
target-<name>/
├── <package>/
├── pyproject.toml / setup.py
├── .secrets/                  # Live creds (gitignored); copy into case config.json only for record
└── __smoke-tests__/
    ├── record-vcr.py          # Required: subclass VCRTargetTestRunner
    └── <entity>_<scenario>_test/
        ├── config.json        # Required: --config for target CLI (committed = scrubbed)
        ├── data.singer        # Required: stdin (live for record, scrubbed after)
        ├── test-config.json   # Optional: freeze_time, env, stream filters, preserve_*, token_keys
        ├── fixtures/vcr.yaml  # VCR cassette
        ├── expected_output/state.json   # Golden (commit)
        └── test_runtime/state.json      # Ephemeral (gitignore)
```

Case names must be a single path segment ending in `_test`, or use `*` for all cases.

## Prerequisites

From repo root (Python 3.10 typical):

```bash
python -m venv .venv && source .venv/bin/activate
pip install .
pip install 'hotglue-smoke-test>=1.1.6'
export TZ=America/New_York   # CLI sets default if unset
```

PyPI **1.1.5** lacks `target_scrub`, the live-Singer guard, and in-place `data.singer` scrub — pin **≥1.1.6** (latest **1.1.10**).

`hotglue-smoke-test` resolves `__smoke-tests__/record-vcr.py`, sets `PYTHONPATH` to the connector root, and `SMOKE_TEST_MODE` per subcommand.

## Commands

```bash
# One case
hotglue-smoke-test run customer_create_test --connector-directory .

# All cases (CI; omitting the case name is equivalent)
hotglue-smoke-test run --connector-directory .
hotglue-smoke-test run '*' --connector-directory .

hotglue-smoke-test generate customer_create_test --connector-directory .
hotglue-smoke-test generate '*' --connector-directory . --force

hotglue-smoke-test record customer_create_test --connector-directory .
hotglue-smoke-test record customer_create_test --connector-directory . --force
```

| Flag | When |
|------|------|
| `--force` (record) | Wipe `fixtures/`, `expected_output/`, `test_runtime/` then re-record. Does **not** restore live `data.singer`. |
| `--force` (generate) | Required when that case already has `expected_output/state.json`. Wipes that case’s `expected_output/` and `test_runtime/` only. |
| `--no-scrub` (record) | Debug only; case must be `unsanitized_*_test`; path should be gitignored |

Low-level (single case, no pytest compare):

```bash
cd __smoke-tests__
SMOKE_TEST_MODE=run PYTHONPATH=.. python record-vcr.py customer_create_test
```

## `record-vcr.py` (per target)

Subclass `hotglue_smoke_test.vcr.target.VCRTargetTestRunner`:

1. **`module()`** — import path of target module (e.g. `target_quickbooks`).
2. **`launch()`** — import and call the target’s `.cli()` (lazy import avoids side effects).
3. Override **`PRESERVE_KEYS`** / **`PRESERVE_VALUES`** only when scrub breaks replay. Keep the lists **small**: lookup/routing keys and enum literals the code branches on — not display names (`city`, labels).
4. **Do not copy `vcr_use_cassette()` by default.** Use the base class. Override only if replay matches the wrong interaction (REST + same URL, different JSON: add `"body"` to `match_on`). If you override, keep `before_record_request` and `before_record_response`. JSON-only targets (e.g. QuickBooks) sometimes omit `before_record_request`; XML/SOAP targets should not. Copy an existing target’s `record-vcr.py` rather than inventing one.

Minimal template and scrub details: [reference/reference.md](reference/reference.md).

```python
from hotglue_smoke_test.vcr.target import VCRTargetTestRunner

class TargetExampleTestRunner(VCRTargetTestRunner):
    def module(self) -> str:
        return "target_example"

    def launch(self):
        from target_example.target import TargetExample
        TargetExample.cli()

if __name__ == "__main__":
    TargetExampleTestRunner.main()
```

## `test-config.json` (common fields)

```json
{
  "freeze_time": "2025-06-11 00:00:00",
  "filter_query_parameters": [],
  "ignore_streams": [],
  "include_streams": [],
  "env": {},
  "preserve_keys": [],
  "preserve_values": [],
  "token_keys": [],
  "filter_headers": []
}
```

Use **`freeze_time`** when the target or mappers depend on “now”. Stream filters exercise a subset of sinks. `preserve_*` / `token_keys` / `filter_headers` are **unioned** with `record-vcr.py` for that case only.

## Agent workflows

### Add a new test case

1. Copy an existing `*_test` folder; rename (must end in `_test`).
2. Remove the copied `fixtures/vcr.yaml` **and** `expected_output/state.json`, or replace them with case-scoped `record --force` then `generate --force`.
3. Put **live** values in `data.singer` (create: **new** `externalId` / numbers; update: IDs that **already exist** in the sandbox). Prefer **synthetic** sandbox values so ids/dates that scrub keeps are not real PII.
4. Copying the folder already copies `config.json`. That file is usually **already scrubbed** (`***` in token fields). Record **refuses** those placeholders — overwrite the case `config.json` with live creds from `.secrets/config.json` (or equivalent) before record. After record, `hotglue-smoke-test` redacts `TOKEN_KEYS` in that same file; commit the scrubbed `config.json`.
5. **record**. Redirect stdout/stderr to a gitignored file (e.g. `.secrets/record.log`); use only the process exit code. Do **not** paste record logs into chat — after scrub the harness prints live `TOKEN_KEYS` to stdout. If those values already appeared in agent output, tell the user to rotate them.
6. **generate** (`--force` if `expected_output/state.json` exists).
7. Review `data.singer`, `fixtures/vcr.yaml`, `config.json`, and `expected_output/state.json` for tokens **and** leftover personal data, then **run**. Commit the case minus `test_runtime/` and secrets.


### Target code change (cassettes still valid)

1. `hotglue-smoke-test run <case> --connector-directory .`
2. If the `state.json` diff is intentional: `hotglue-smoke-test generate <case> --connector-directory . --force` (required when that case already has `expected_output/state.json`; only that case is wiped).
3. Re-run **run**; commit updated `expected_output/state.json` only.

### API / request shape change

1. Restore **live** `data.singer` if it is already scrubbed, then **record** (`--force` for that case if the cassette is stale).
2. **generate** (`--force` if `expected_output/state.json` still exists).
3. Review `data.singer`, `fixtures/vcr.yaml`, `config.json`, and `expected_output/state.json` for leaked secrets and leftover personal data, then **run**.

### Add smoke tests to a target that has none

1. Add `__smoke-tests__/record-vcr.py` (copy from a sibling target or the starter in [reference/reference.md](reference/reference.md)).
2. Add a `*_test` case, then record → generate → run.
3. CI: `pip install . 'hotglue-smoke-test>=1.1.6'` then `hotglue-smoke-test run --connector-directory .`.

### Debug a failing **run**

1. Read pytest / DeepDiff on `state.json`.
2. Compare `test_runtime/state.json` vs `expected_output/state.json`.
3. HTTP / VCR mismatch or stale cassette → restore live Singer, **record**.
4. Cassette replays, mapper/output only changed → **generate `--force`** for that case.
5. Target error in state (`Record already exists`, workflow lock) is **sink/payload**, not VCR. Fix code or use the right create vs update record.

## Gotchas

| Topic | Rule |
|-------|------|
| Create vs update | Create needs unused `externalId` / document numbers. Update must find an existing record. “Record already exists” means the sink refused PATCH — not a cassette bug. |
| Replay vs golden | VCR “no matching request” → re-record / `match_on`. DeepDiff with a matching cassette → generate. |
| `--force` | Wipes fixtures **and** expected output. Does not un-scrub `data.singer`. |
| Body matching | Many REST targets already override `match_on` to include `body`. Centralizing that in the framework is cleanup, not a new behavior for those repos. |

## CI (GitHub Actions)

See [reference.md](reference/reference.md#github-actions). Keep Python aligned with `pyproject.toml`. Typical job: `hotglue-smoke-test run` (all cases).

## Do not commit

- Live tokens in `config.json` after failed scrub
- Record logs that may contain printed live credentials (e.g. `.secrets/record.log`)
- Real personal data in committed `data.singer` / `vcr.yaml` / `state.json` (scrub keeps numbers, dates, UUIDs)
- Live (unscrubbed) `data.singer` after a successful record
- `test_runtime/` (unless the repo explicitly tracks it)
- `unsanitized_*_test` cassettes without `--no-scrub` guardrails
- `.DS_Store` in case folders (prefer gitignore)

## Related

- Package CLI source of truth: `hotglue_smoke_test.cli` (`record` | `generate` | `run`).
- Target scrub: `hotglue_smoke_test.vcr.target_scrub` (value-first map across Singer + cassette).
- ETL repos use `record-etl.py`; this skill is **targets only** (`record-vcr.py`).
