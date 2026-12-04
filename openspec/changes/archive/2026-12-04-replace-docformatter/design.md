# Design

## Context

The `formatting` nox session takes `all`, `code` or `docstrings`. It runs black for `code`, then docformatter for
`docstrings`, on each entry of `FILES` (`src`, `tests`, `docs`, `noxfile.py`). docformatter reads
`[tool.docformatter]`:

- `in-place`
- `recursive`
- `close-quotes-on-newline`
- `wrap-descriptions = 120`
- `wrap-summaries = 120`

A reproduction with docformatter 1.7.8 and black 26.10.1 confirms the issue: docformatter strips the blank lines
before a top-level call, and `black --check` then fails. pydocstringformatter 1.0.0 leaves the file alone, and
black passes.

## Decisions

### pydocstringformatter rather than waiting for docformatter

The issue offers both options. The docformatter fixes have stayed unreleased across several upstream issues, and
the conflict breaks a fresh project's formatting task today. pydocstringformatter is stable at 1.0.0, it only
touches docstrings, and it never touches the blank lines between statements, which is the cause of the conflict.

### Configuration

The `[tool.pydocstringformatter]` table sets:

- `write = true`
- `max-line-length = 120`
- `linewrap-full-docstring = true`, to keep docformatter's wrapping
- the default style, `pep257`
- `split-summary-body = false`. With it on, a summary longer than the width is cut mid-sentence, and the rest
  becomes a body paragraph, such as a lone `set.`. With it off, the summary wraps as docformatter wrapped it, and
  ruff's docstring rules ask the author to shorten it.

Closing quotes on their own line are the default for multi-line docstrings. Task 1.2 confirms that the Google
sections (`Args:`, `Returns:`) survive wrapping. If they don't, `linewrap-full-docstring` is turned off and the
summary width rule is kept.

### Docstrings before code

In `all`, the docstring formatter runs first and black second. Even if a later release of either tool disagrees
again, black's layout is what lands on disk.

### A golden formatting check

The fixture suite only compares rendered text, so it cannot see this conflict. An integration case runs
`nox -s formatting` on one generated project per layout and asserts `git diff --exit-code`. That is the
"no file changes" scenario.

## Risks / Trade-offs

- **pydocstringformatter rewraps some existing docstrings differently from docformatter.** Regenerating the
  fixtures shows every rendered change, and the template sources are fixed to the new form.
- **The project could be abandoned upstream.** It is a single formatter behind one session argument, so it is
  cheap to swap again.
