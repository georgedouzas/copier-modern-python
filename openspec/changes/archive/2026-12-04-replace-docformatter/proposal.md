## Why

In generated projects, `nox -s formatting` cannot satisfy both of its tools (#21). docformatter 1.7.8 removes the
two blank lines that black 26.10.1 requires after a function whose body is only a docstring. black then puts
them back, so the two never agree. `--black` does not help. The fixes upstream (PyCQA/docformatter#350, #354,
#383, #420) are unreleased, and docformatter's last release was 1.7.8 on 2026-04-28.

pydocstringformatter 1.0.0 (2026-07-04) is a stable release. In a reproduction, it leaves the same file unchanged,
and black passes on the result.

## What Changes

- **pydocstringformatter replaces docformatter.** It takes docformatter's place in the PDM `formatting` group and
  the uv `dev` group.
- **Its config replaces docformatter's.** A `[tool.pydocstringformatter]` table replaces `[tool.docformatter]`,
  keeping the 120 character width and closing quotes on their own line.
- **The formatting session runs the docstring formatter first.** With the `all` argument, it now runs before black,
  so black's output is final.
- **The generated docs follow.** The generated README badge and the contributing guide's wording name
  pydocstringformatter.
- **This repository's README follows.** Its description of the template's tooling names pydocstringformatter too.
- **A golden check catches the conflict.** It runs the formatting tools on the generated code of each layout, and
  fails if either tool would change a file.

This applies to every layout, all four git providers and both package managers. The session's arguments (`all`,
`code`, `docstrings`) stay the same.

### Out of scope

- Reformatting users' existing projects. `copier update` brings the new tool, and its first run may reformat
  docstrings.
- Docstring linting. ruff's `D` rules stay as they are.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `project-layouts`: A new requirement makes the formatting task idempotent and consistent with itself, so the code
  formatter and the docstring formatter agree on every file of a fresh project.

## Impact

- `project/pyproject.toml.jinja`: both dependency groups and the tool table.
- `project/noxfile.py.jinja`: the `formatting` session.
- `project/README.md.jinja`, `project/CONTRIBUTING.md.jinja` and `README.md`.
- A new golden check: an integration bats case, or a script run by `make tests-integration`.
- Fixtures: all 55 are regenerated.
