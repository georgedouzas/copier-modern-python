# Tasks

## 1. Reproduce the failure

- [x] 1.1 On a copy of `layout-library-git-provider-github-package-manager-uv`, build the docs in a uv environment
  created with `--python 3.14` and the fixture's docs dependencies, and confirm the build fails with
  `AttributeError: module 'ast' has no attribute 'Str'` from `mkdocs_gallery`. Keep the command, so 2.7 can rerun it.

## 2. Render examples without mkdocs-gallery (fix, one commit with its fixtures)

- [x] 2.1 Add `project/docs/generate_examples.py`, generalised from sports-betting as design decision 1 describes.
  Sections are discovered from subdirectories that have a `README.md`, every `*.py` file is an example, and there is
  no source URL. Verify that `ruff check` and `mypy` pass on it inside a rendered project.
- [x] 2.2 Add `project/docs/example_runner.py`, with matplotlib optional as design decision 2 describes. Verify that
  `ruff check`, `mypy` and `bandit -c pyproject.toml` pass on it inside a rendered project.
- [x] 2.3 Add `project/docs/examples/basic_usage.py.jinja`, as design decision 3 describes. Verify that it runs with
  `PYTHONPATH=src python docs/examples/basic_usage.py` in a rendered project, and that ruff passes on it.
- [x] 2.4 In `project/properdocs.yml.jinja`:
  - remove the `gallery` plugin,
  - add `docs/generate_examples.py` to the `gen-files` scripts in every layout,
  - point the nav at `Examples: generated/examples/`.
  Verify by rendering one fixture per layout and diffing `properdocs.yml`.
- [x] 2.5 Remove `mkdocs-gallery` from the PDM `docs` group and from the uv `dev` group in
  `project/pyproject.toml.jinja`. Verify that `grep -r mkdocs-gallery project` finds nothing.
- [x] 2.6 Run `make regen-fixtures`, and confirm the diff touches only these paths in all 55 fixtures:
  - `properdocs.yml`
  - `pyproject.toml`, the `mkdocs-gallery` line only
  - `docs/generate_examples.py`
  - `docs/example_runner.py`
  - `docs/examples/basic_usage.py`

  Confirm with `git diff --stat` and a path filter.
- [x] 2.7 Rerun the 1.1 command against the regenerated fixture and confirm the build passes on 3.14. Confirm the
  Examples index and the `Basic usage` page render with the package docstring shown under the second cell.
- [x] 2.8 Verify each scenario of the `project-docs-examples` spec by execution in one rendered uv library project
  built with `--strict` on 3.14:
  - print plus a value shows `hello` and `2`,
  - a pandas DataFrame renders as a `<table>`,
  - state is shared across cells,
  - an underlined docstring title becomes the page heading,
  - a `plotting/` subdirectory with its own `README.md` becomes a subsection in the index and the nav.
  Record what the built HTML shows for each.
- [x] 2.9 In the same project, add a cell that raises `ZeroDivisionError`. Confirm that
  `properdocs build --strict` exits non-zero and names the page and the error. Then remove the cell.
- [x] 2.10 Confirm the build works both without and with matplotlib:
  - without matplotlib installed, it passes,
  - with matplotlib installed and a cell that draws a figure, the page shows an inline `<svg>`.
- [x] 2.11 Add `T201` and `E402` to the ruff per-file ignores for `docs/examples/*` in `project/pyproject.toml.jinja`,
  since cell-style examples print and import per cell. Verify that ruff passes on an example that prints and
  imports in a later cell.
- [x] 2.12 Generate one uv project and one PDM project, and run `nox -s docs -- build` in each on 3.14. Confirm
  both pass, which shows the project's own docs session works and not only the gate.
- [x] 2.13 Run `make tests` and confirm the golden suite, the parse checks and the docs gate all pass. Then commit
  the template change and the regenerated fixtures together as a `fix` commit that closes #17.

## 3. Build the docs gate on the newest Python every layout supports (tests, separate commit)

- [x] 3.1 In `scripts/check_docs.py`, derive the Python version from the fixtures' `requires-python` upper bounds,
  as design decision 4 describes, and pass it to `uv venv --python`. A fixture without a `<3.N` bound exits with a
  prerequisite message.
  Verify:
  - the gate prints or uses 3.14,
  - a scratch copy of a fixture with `requires-python = ">=3.11"` produces the prerequisite message, not a docs
    failure.
- [x] 3.2 Verify the gate catches a 3.14-only breakage while running under a different Python:
  - temporarily put `mkdocs-gallery` and the `gallery` plugin back into one fixture copy,
  - run the gate with `python3.13`,
  - confirm it fails and names that fixture,
  - restore the fixture.
- [x] 3.3 Update the gate's docstring and `CONTRIBUTING.md` wherever they describe the gate environment. Verify
  that `grep -n "uv venv" CONTRIBUTING.md scripts/check_docs.py` matches the new behaviour.
- [x] 3.4 Run `make tests` and confirm it passes, then commit as a `tests` commit.

## 4. Integration

- [x] 4.1 Run `make tests-integration` and confirm every case passes. That includes the checks session, which runs
  ruff, mypy and bandit on the new `docs` files of generated projects.
- [x] 4.2 Run `openspec validate replace-mkdocs-gallery --strict` and confirm it passes.

## Workflow follow-up

- Archive the change once it is reviewed, confirming the fixtures were regenerated in the same commit as the
  template edit.
- Open a PR that closes #17. #13 stays open.
- In the changelog for the release, note that gallery-only features (thumbnails, `sphx_glr` directives) are gone.
