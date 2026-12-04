## Why

Generated projects have no check for dead code (#20). Unused functions, classes, methods, attributes and variables
build up unseen, because ruff, mypy and deptry do not look for them. vulture does, and its 2.16 release
(2026-03-25) is current and maintained.

## What Changes

- **vulture joins the checks.** `vulture>=2.16` is added to the PDM `checks` group and the uv `dev` group.
- **The checks session runs it.** The `checks` nox session runs vulture under the `quality` argument (and `all`),
  next to ruff. So `pdm checks`, `uv run nox -s checks` and CI report dead code.
- **One run covers `src` and `tests`.** vulture runs once over both. A helper used only by the tests is then not
  reported, and a test helper nothing uses is.
- **The template's own code passes at vulture's default confidence (60%).** At 60%, vulture reports unused
  functions, classes and variables, which is what the issue asks for. A higher threshold would only report unused
  imports, arguments and unreachable code. Names that the frameworks call by convention are declared in
  `[tool.vulture]`, per layout, so no inline suppression is needed:
  - `service`: routes registered with `@app.get` and the fields of pydantic models
  - `ml`: Metaflow `@step` methods

  The step artifacts of `ml` and Kedro's `create_pipeline` in `dataeng` need no entry, because the generated tests
  use them.
- **The test helpers stay.** `TMP_DIR` and `FIXTURES_DIR` in `tests/__init__.py` are scaffolding for the user's
  tests, so they are declared as used.
- **The contributing guide explains it.** It says how to declare a name that is used dynamically.

This applies to every layout (`library`, `script`, `service`, `ml`, `dataeng`), all four git providers and both
package managers. Only the `[tool.vulture]` declarations differ by layout.

### Out of scope

- Running vulture on `docs` or `noxfile.py`. Those are build scripts, and their entry points are all called
  dynamically.
- The PDM lock strategy note from the issue (`PDM_USE_UV=false pdm lock`). It is about how a user adds a package,
  not about this check.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `project-layouts`: The uniform quality floor gains dead-code detection, and a new requirement says what the check
  covers and that a fresh project passes it.

## Impact

- `project/pyproject.toml.jinja`: the dependency in both package managers' groups, and a new `[tool.vulture]`
  table.
- `project/noxfile.py.jinja`: the `checks` session.
- `project/CONTRIBUTING.md.jinja` or the development docs page, wherever the checks are described.
- Fixtures: all 55 are regenerated.
