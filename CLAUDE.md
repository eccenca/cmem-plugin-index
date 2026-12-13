# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

`cmem-plugin-index` is **tooling, not a Corporate Memory plugin** — it ships no
`WorkflowPlugin`/`TransformPlugin` classes and depends on no `cmem-plugin-base`.
It is a small Click CLI that crawls pypi.org for packages named `cmem-plugin-*`
and writes their metadata to a JSON file.

Two consequences shape everything here:

- **`data/plugins_info.json` is a committed build artifact.** The
  `update-plugins.yml` GitHub Action regenerates it daily at 00:00 UTC and
  commits it as `Update CMEM plugin information [<date>]`. Nearly every commit
  on `main` is that bot. Do not hand-edit the file — change the code or the
  ignore list and regenerate it.
- **cmemc does not read this repository.** It fetches
  `https://download.eccenca.com/cmem-plugin-index/cmem-plugin-index.json`,
  which a separate pull cronjob copies from here at 01:00 daily. The upload
  step in `update-plugins.yml` is commented out on purpose; that indirection is
  why a code change takes up to a day to reach users.

The package is never published (`pypi: false`, `Private :: Do Not Upload`), so
there is no release flow to worry about and the repository carries no tags and
no `CHANGELOG.md` — the changelog rule in `.claude/rules/copier-template.md`
has nothing to apply to here.

## Commands

```sh
task                 # list all tasks
task check           # ruff + mypy + deptry + trivy + pytest — the same suite CI runs
task check:pytest    # tests only (writes reports and badges into dist/)
task format:fix      # ruff format + safe autofixes
poetry run pytest tests/test_plugin_info.py::test_cli   # one test
poetry run cmem-plugin-index data/plugins_info.json     # regenerate the index
```

**Every test hits pypi.org over the network.** There are no fixtures and no
mocking, so an offline run fails rather than skips, and the suite is slow —
`get_package_names()` downloads the full pypi.org simple index (~600k names)
once per process and is `@cache`d for exactly that reason. `test_cli` runs the
whole crawl end to end.

Tests also assert against **live PyPI state**: `KNOWN_NR_OF_PLUGIN_PACKAGES`
and the expected summary/version of `cmem-plugin-python` are lower bounds on
reality. A failure there may mean the world moved, not that the code broke.

## Architecture

Three files, and the split matters when changing behaviour:

- `plugin_info.py` — all PyPI access. `get_package_names()` scrapes the HTML
  simple index with BeautifulSoup; `get_package_details()` reads the JSON API
  per package. `fetch_all_details()` applies the filtering.
- `cli.py` — argument handling and file writing only, plus the
  `IGNORED_PACKAGES` list.
- `data/plugins_info.json` — output, see above.

**Filtering happens in two places with different mechanisms**, which is easy to
miss: `IGNORED_PACKAGES` in `cli.py` is a hand-maintained deny list (each entry
carries a comment saying *why* — unmaintained, test-only, vulnerable,
deprecated; keep that convention), while `fetch_all_details()` additionally
drops any package whose latest version contains `rc`. A plugin that is only
available as a release candidate therefore vanishes from the index silently.

Failure handling is deliberately lossy: `get_package_details()` swallows a
`requests.RequestException` and returns `None`, and the caller logs a warning
and carries on. A partial index is preferred over a failed daily run. Note the
consequence for tests — `get_package_details("cmem-plugin-index")` returning
`None` is the assertion that this package is *not* on PyPI.

## Template-owned files

This repository is generated from
[cmem-plugin-template](https://github.com/eccenca/cmem-plugin-template)
(`.copier-answers.yml`, `project_type: generic`). `Taskfile.yaml`,
`.github/workflows/check.yml` and everything under `.claude/` are rendered from
it — read `.claude/rules/copier-template.md` before editing any of them.
`update-plugins.yml` is **not** templated and is this project's own.

A PostToolUse hook runs `task format:fix` after every Edit/Write, so formatting
is already applied by the time you look at a diff.
