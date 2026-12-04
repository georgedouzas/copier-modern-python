# Tasks

## 1. Confirm the upstream releases (blocking)

- [ ] 1.1 Find the first Metaflow release that imports on Python 3.15. Verify with
  `uv run --isolated --python 3.15 --with metaflow==<version> python -c "import metaflow"`, and record the
  version in `design.md`.
- [ ] 1.2 Find the first Kedro release that works on Python 3.15 without `KedroPythonVersionWarning`. Verify with
  `uv run --isolated --python 3.15 --with kedro==<version> python -W error -c "import kedro"`, and record the
  version in `design.md`. Check that kedro-org/kedro#5851 is closed.

## 2. Raise the ml and dataeng layouts to 3.15 (feat, one commit with its fixtures)

- [ ] 2.1 Set the `python_newest_supported` default in `copier.yml` to 15 for every layout. Keep the expression
  per layout. Verify by rendering an `ml` and a `dataeng` project with defaults and checking that
  `requires-python` is `>=3.11, <3.16`.
- [ ] 2.2 Raise the `metaflow` and `kedro` lower bounds in `project/pyproject.toml.jinja` to the versions from
  group 1. Verify by rendering and reading the dependency lines.
- [ ] 2.3 Update the `ml` and `dataeng` rejection cases in `tests/test_copier.bats` to the scenarios in the
  delta spec:
  - `<3.17` is rejected with "up to 3.15",
  - `<3.16` is accepted,
  - `>=3.12` derives 3.12 to 3.15.
  Verify that the bats file passes.
- [ ] 2.4 Run `make regen-fixtures`. Confirm with `git diff --stat` that only the 16 `ml` and `dataeng` fixtures
  move, and only in their Python version lines and dependency bounds.
- [ ] 2.5 Run `make tests` and confirm it passes, including the docs gate on the Python version it now picks.
  Commit as `feat` with a body that closes #13.

## 3. Verify by execution

- [ ] 3.1 Generate an `ml` project and a `dataeng` project, each with uv and with PDM. Run `install`, `checks`
  and `tests` on 3.15 in each, and confirm all pass.
- [ ] 3.2 Run `make tests-integration` and confirm every case passes on every version in the default range.
- [ ] 3.3 Run `openspec validate support-python-3-15-all-layouts --strict` and confirm it passes.

## Workflow follow-up

- Run the Tests workflow with `workflow_dispatch` on the branch, so integration runs on 3.15 in CI.
- Archive the change and open a PR that closes #13.
