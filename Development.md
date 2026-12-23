The repository's rules are in [AGENTS.md](https://github.com/m4bwav/fetchwright/blob/main/AGENTS.md). In short:

- Each script stays one standard-library file.
- No request may carry Google Search.
- The key is never printed or written.
- Every change has a test on invented responses.

## Layout

| path | what it is |
|---|---|
| `skills/fetchwright/` | the reader skill: SKILL.md, `references/route.md`, and the scripts `fetchwright.py`, `pagedata.py` and `yt.py` |
| `skills/fetchwright-setup/` | the key and tier advisor: SKILL.md, `references/gemini-api.md` |
| `tests/test_*.py` | offline tests |
| `tests/smoke_live.py` | one live read, skipped without a key |
| `scripts/budget.py` | the size budget |
| `evals/` | trigger, decoy and action cases for `claude plugin eval` |
| `ai-docs/` | handoff, decisions, solutions, the log |

Each skill also carries its evergreen files (RESEARCH, CHANGELOG, LEARNINGS, TESTS, MAINTENANCE, `evergreen.json`), which keep its research on models, prices and terms current.

## Tests

```sh
python -m unittest discover -s tests
```

```text
.............................................................
----------------------------------------------------------------------
Ran 61 tests in <seconds>s

OK
```

The tests replace the network call with responses built in the shape the API returned on 2026-10-15, with invented text. They need no key and no network. The run time, shown as `<seconds>`, is a few seconds.

<!-- snippets: skip (live call to Google; not run by the verification) -->
```sh
python tests/smoke_live.py
```

This reads one public Wikipedia article for real, with your key. It skips when no key is set, which is how it runs in CI, and passed on 2026-10-15.

## Size budget

```sh
python scripts/budget.py
```

```text
longest skill description, characters (always loaded; cut at 1,536)       732  green<=1000  yellow<=1300  green  fetchwright
both skill descriptions, characters                                      1348  green<=1800  yellow<=2400  green  
largest SKILL.md, tokens (loaded on every use)                           2041  green<=2500  yellow<=3500  green  fetchwright
largest reference file, tokens (loaded on demand)                        1417  green<=2000  yellow<=3000  green  fetchwright/route.md
readable markdown in skills/, KB (evals and fixtures excluded)             73  green<=100   yellow<=175   green  
installed skills folder KB (info: scripts run, not read)                  130  green<=5120  yellow<=5120  info   
tracked repository KB (info)                                              833  green<=20480 yellow<=20480 info   
largest file under skills/ KB (info)                                       25  green<=1024  yellow<=1024  info   fetchwright/scripts/fetchwright.py
fetchwright.py, lines (info: run, not read)                               546  green<=20480 yellow<=20480 info   
budget: GREEN
```

That is 0.4.1. CI fails at red; the rows marked `info` only inform. The skill descriptions are loaded in every session of every user who installs the plugin, which is why they have the tightest limits.

## CI

`.github/workflows/tests.yml` runs on every push and pull request:

- the offline tests and the skipped smoke test, on Windows, macOS and Linux with Python 3.10 and 3.14;
- `check --no-call` from a clean checkout;
- the budget.

CI has no Gemini key, and none should be added: it would spend the owner's quota on every push.

## Releasing

A release bumps the version in `.claude-plugin/plugin.json`, `plugin.json`, `VERSION` in `fetchwright.py`, `metadata.version` in both SKILL.md files and `version` in both `evergreen.json` files. `tests/test_versions.py` compares them. It adds a CHANGELOG section, tags `vX.Y.Z` and publishes a GitHub Release with that section as notes.
