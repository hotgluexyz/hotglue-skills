# Target smoke tests — reference

## `record-vcr.py` starter

Prefer the base cassette helper. Copy `vcr_use_cassette` only when replay hits the wrong interaction.

```python
"""Colocated smoke-test runner for target-<name>."""

from hotglue_smoke_test.vcr.target import VCRTargetTestRunner


class TargetExampleTestRunner(VCRTargetTestRunner):
    # Keep small: lookup/routing keys, not display names.
    PRESERVE_KEYS: set[str] = set()
    # Literals the target code branches on (enums, type names).
    PRESERVE_VALUES: set[str] = set()

    def module(self) -> str:
        return "target_example"

    def launch(self):
        from target_example.target import TargetExample

        TargetExample.cli()


if __name__ == "__main__":
    TargetExampleTestRunner.main()
```

### Optional `vcr_use_cassette`

VCR’s default `match_on` is method + URL (`scheme`, `host`, `port`, `path`, `query`) — **no body**. REST APIs that POST different JSON to the same path need `"body"` or replay can return the wrong cassette entry.

If you override, keep both record hooks from the base class (`VCRBaseTestRunner` defines `before_record_request` and `before_record_response`; subclasses inherit them). JSON-only targets sometimes omit `before_record_request`; XML/SOAP targets should wire both like the snippet below.

```python
import vcr

def vcr_use_cassette(self, filter_query_parameters):
    return vcr.use_cassette(
        self.vcr_cassette_path,
        decode_compressed_response=True,
        filter_headers=list(self.FILTER_HEADERS),
        filter_post_data_parameters=list(self.TOKEN_KEYS),
        filter_query_parameters=filter_query_parameters,
        match_on=["method", "scheme", "host", "port", "path", "query", "body"],
        before_record_request=self.before_record_request,
        before_record_response=self.before_record_response,
    )
```

Copy a sibling target’s runner (QBO, NetSuite, HubSpot) instead of inventing extras. HubSpot-style `record_mode` / `allow_playback_repeats` are connector-specific.

### Scrub customization

Scrub is **value-first** (`target_scrub`): one value → fake map applied to `data.singer` **and** `vcr.yaml`. Do not change that behavior. Structural shapes (numbers, UUIDs, dates, URLs, 3-letter currencies) and non-strings stay real — they are **not** treated as PII by the scrubber.

Use **synthetic** live values in `data.singer` (fake names, sandbox ids) so retained fields are not real personal data. After record/generate, review **all** committed artifacts (`data.singer`, `vcr.yaml`, `config.json`, `expected_output/state.json`) for tokens **and** leftover PII, not only `TOKEN_KEYS`.

- **`PRESERVE_KEYS`**: field **names** skipped when collecting PII. Use for lookup/routing keys (`externalId`, `tranId`, SuiteQL fragments, error codes). Singer values under those keys can still be rewritten so request bodies match replay. Do **not** dump every display field (`city`, labels) here.
- **`PRESERVE_VALUES`**: exact string literals that must stay real (enums / types the code branches on: `"Credit"`, `"invoice"`, `"Open"`).
- Base class already strips auth headers and token post fields via `FILTER_HEADERS` / `TOKEN_KEYS`.

When replay fails with “no matching request”, fix `match_on` or re-record. When replay runs but output is wrong **because** a lookup string was faked, add a **narrow** preserve entry and re-record.

## Case file roles

| File | record | generate | run |
|------|--------|----------|-----|
| `config.json` | read (then credential scrub) | read | read |
| `data.singer` | read live, **write scrubbed** | read | read |
| `fixtures/vcr.yaml` | write (then scrub) | read | read |
| `expected_output/state.json` | — | write | read (expected) |
| `test_runtime/state.json` | — | may write | write (actual) |

`SMOKE_TEST_MODE` is set by the CLI; manual runs must export it.

## GitHub Actions

`hotglue-smoke-test run` with no case argument runs every `*_test` folder. `'*'` is equivalent.

```yaml
name: Smoke Test

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  smoke-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.10"

      - name: Install and run smoke tests
        run: |
          python -m venv .venv
          source .venv/bin/activate
          pip install .
          pip install 'hotglue-smoke-test>=1.1.6'
          hotglue-smoke-test run
```

Repo must contain `__smoke-tests__/record-vcr.py` and committed `expected_output/` + `fixtures/` per case. Gitignore `__smoke-tests__/**/test_runtime/` and `__smoke-tests__/unsanitized_*_test/`.

## Legacy `test-framework` mapping

| Old | New |
|-----|-----|
| Checkout `hotgluexyz/test-framework` | Not needed |
| `./bin/smoke_test.sh "$REPO" '*' --tap-directory $PWD target` | `hotglue-smoke-test run --connector-directory .` |
| External test case tree | `__smoke-tests__/<case>_test/` |
| `pip install deepdiff` in CI | Pulled in by `hotglue-smoke-test` |

## Creating a case from scratch (checklist)

```
- [ ] Folder name ends with _test
- [ ] config.json matches target schema; live creds only for record
- [ ] data.singer streams match sinks the target accepts
- [ ] Create: unused externalId / document numbers; update: existing sandbox record
- [ ] test-config.json freeze_time if dates matter
- [ ] record (live data.singer; not already Fake-/Fallback-scrubbed)
- [ ] commit scrubbed data.singer + vcr.yaml together; do not restore live values
- [ ] verify vcr.yaml / config.json / data.singer / state.json have no raw tokens or real personal data (scrub keeps non-strings and structural ids)
- [ ] generate (`--force` if expected_output/state.json already exists) → expected_output/state.json
- [ ] run passes
- [ ] git add fixtures/, expected_output/, data.singer, config.json, test-config.json
```

## Troubleshooting

| Symptom | Likely fix |
|---------|------------|
| `Missing required file` | Add `config.json` and `data.singer` |
| Record refused: already scrubbed Singer | Restore live `data.singer`, then record |
| VCR can't match request | Re-record; add `body` to `match_on` if same URL, different JSON; check `filter_query_parameters` |
| State diff after code change | `generate --force` for that case if cassette still valid |
| Scrub broke a lookup | Narrow `PRESERVE_KEYS` / `PRESERVE_VALUES`; re-record. Do not preserve every field. |
| `Record already exists` / workflow lock | Sink or payload; create vs update; not VCR |
| `SystemExit` during record | Normal for Click CLIs; check cassette/output after run |
| Wrong target module | Fix `module()` and `launch()` imports |
