# Tasks

## 1. Add vulture to the checks (feat, one commit with its fixtures)

- [x] 1.1 Add `vulture>=2.16` to the PDM `checks` group and the uv `dev` group in `project/pyproject.toml.jinja`.
  Verify with `grep -c vulture` on a rendered PDM and uv `pyproject.toml`.
- [x] 1.2 Add a `[tool.vulture]` table with `paths = ["src", "tests"]`, `min_confidence = 60`, and the
  per-layout `ignore_names` and `ignore_decorators` from design.md. Verify that `vulture` passes with no
  findings in a rendered project of each of the five layouts.
- [x] 1.3 Run vulture in the `checks` session under `quality` and `all`, once, when `file == 'src'`. Verify that
  `nox -s checks -- quality` runs vulture once in a rendered uv project and once in a rendered PDM project.
- [x] 1.4 Describe the check, and how to declare a name used dynamically, where the generated project documents
  its checks. Verify the documented config entry works by following it in a rendered project.
- [x] 1.5 Run `make regen-fixtures`, and confirm the diff touches only `pyproject.toml`, `noxfile.py` and the
  documentation file in all 55 fixtures.
- [x] 1.6 Run `make tests` and confirm it passes. Commit as `feat` with a body that closes #20.

## 2. Verify by execution

- [x] 2.1 In a rendered `library` project, add an unused function to the package. Confirm that
  `nox -s checks -- quality` fails and names the function, file and line. Then remove it.
- [x] 2.2 In the same project, import `TMP_DIR` in a test. Confirm vulture stays quiet. Then remove `TMP_DIR`
  from `ignore_names`, confirm vulture still stays quiet because the test uses it, and restore the entry.
- [x] 2.3 Run `make tests-integration` and confirm every case passes, which runs the full checks of every layout.
- [x] 2.4 Run `openspec validate add-dead-code-check --strict` and confirm it passes.

## Workflow follow-up

- Archive the change and open a PR that closes #20.
