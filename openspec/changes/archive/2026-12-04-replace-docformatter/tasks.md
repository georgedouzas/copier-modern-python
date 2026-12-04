# Tasks

## 1. Replace docformatter (fix, one commit with its fixtures)

- [x] 1.1 Replace `docformatter` with `pydocstringformatter>=1.0.0` in the PDM `formatting` group and the uv `dev`
  group of `project/pyproject.toml.jinja`. Replace `[tool.docformatter]` with `[tool.pydocstringformatter]` as
  design.md describes. Verify by rendering a PDM and a uv project and reading both.
- [x] 1.2 Change the `formatting` session to run `pydocstringformatter` before `black`. In a rendered project, run
  the session twice and confirm the second run changes nothing. Confirm that a Google-style docstring with `Args:`
  and `Returns:` sections keeps them after formatting.
- [x] 1.3 Reproduce the issue's example in a rendered project: a docstring-only `main` followed by `main()`.
  Confirm that `nox -s formatting` leaves it unchanged and that `black --check` passes.
- [x] 1.4 Update `project/README.md.jinja` (the badge and link), `project/CONTRIBUTING.md.jinja` and `README.md` to
  name pydocstringformatter. Verify with `grep -rn docformatter project README.md`, which should find nothing.
- [x] 1.5 Run `make regen-fixtures`, and confirm the diff touches only `pyproject.toml`, `noxfile.py`, `README.md`
  and `CONTRIBUTING.md` in all 55 fixtures. If any template source is reformatted by the new tool, fix the template
  source instead.
- [x] 1.6 Run `make tests` and confirm it passes. Commit as `fix` with a body that closes #21.

## 2. Guard against the conflict (tests, separate commit)

- [x] 2.1 Add an integration case that generates one project per layout, runs its `formatting` task and asserts
  `git diff --exit-code`. Verify that it fails when the session is pointed back at docformatter 1.7.8 with the
  issue's example in place, and passes with this change.
- [x] 2.2 Run `make tests-integration` and confirm every case passes. Commit as `tests`.
- [x] 2.3 Run `openspec validate replace-docformatter --strict` and confirm it passes.

## Workflow follow-up

- Archive the change and open a PR that closes #21.
- In the release changelog, note that the first formatting run after `copier update` may rewrap docstrings.
