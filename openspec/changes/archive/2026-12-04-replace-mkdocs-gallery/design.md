# Design

## Context

- **Current docs setup.** The template's `properdocs.yml` enables `gallery` with `docs/examples` as its source
  and `docs/generated/gallery` as its output. The nav points `Examples` at `generated/gallery`. The template
  ships no example script, only `docs/examples/README.md`, so today's Examples section is just that README.
- **Plugins already present.** `markdown-exec`, `gen-files`, `literate-nav` and `section-index` are already
  enabled in every layout, and `generate_api.py` is a `gen-files` script.
- **What checks the docs.** The checks session runs ruff, mypy and bandit on `docs`.
  - `docs/examples/*` has ruff ignores for ANN, D and B018.
  - mypy excludes `docs/examples/` and `docs/generated/`.
  - deptry looks only at `src` and `tests`.
  - `.gitignore` and `clean` already cover `docs/generated`.
- **The gate.** `scripts/check_docs.py` creates its environment with a bare `uv venv`, so the Python version
  depends on the machine.
- **Prior art.** sports-betting already replaced the gallery this way, in `docs/generate_examples.py` and
  `docs/example_runner.py`. Its version hard-codes that project's section names, its GitHub source URL, and a
  `plot_` file prefix, and it imports matplotlib unconditionally.

## Goals / Non-Goals

**Goals:**
- Port the sports-betting approach as a generic template file that needs no edit per project.
- Make the gate pick its Python from the fixtures, so it can't drift from what the template supports.

**Non-Goals:**
- Feature parity with `mkdocs-gallery`: thumbnails, download buttons, timing tables and backreferences.
- A plotting dependency in generated projects.

## Decisions

### 1. Port the two-file design from sports-betting, generalised

`generate_examples.py` reads `docs/examples` and writes pages under the virtual `generated/examples/` path.
`example_runner.py` is imported by the first exec block of each page. Three things change from the original:

- **Sections are discovered, not listed.** Scripts at the top of `docs/examples` go under the index's main
  heading. Each subdirectory with a `README.md` becomes a section, in sorted order. Every `*.py` file counts as an
  example, not only `plot_*.py` files, because a new project's author should not have to learn a naming rule.
- **No source URL.** The page ends without a "source of this example" link. The URL format differs across the
  four providers, and Azure DevOps and Bitbucket have no docs URL. The `gen-files` edit path already points back
  to the script.
- **matplotlib is optional.** The runner checks `importlib.util.find_spec('matplotlib')` once. If it is missing,
  the runner skips figure rendering and never imports it. Otherwise it switches to the `Agg` backend and renders
  the open figures as SVG, as in sports-betting.

Alternatives considered:
- Pin an old `mkdocs-gallery` and cap the docs Python. This blocks 3.14, which the template already supports.
- Vendor a patched `mkdocs-gallery`. That is a large fork with no upstream.
- `mkdocs-jupyter` with jupytext scripts. That needs a kernel and a new dependency, and today it only covers the
  ml layout.

### 2. The runner file is plain Python, not a template

`example_runner.py` has nothing project specific, so it ships without a `.jinja` suffix and is byte identical in
every fixture. That keeps the 55-fixture diff readable. `generate_examples.py` also needs no answers, so it is
plain too. Only `basic_usage.py` is a template, because it imports the package by name.

The runner lives in `docs`, which the checks session runs ruff, mypy and bandit on. Two lines need targeted
suppressions:
- the `exec` call: `# noqa: S102` and `# nosec B102`
- the `eval` call: `# noqa: S307` and `# nosec B307`

Both run code the author wrote in their own examples, so this is not a security boundary. The page imports the
runner with `sys.path.insert(0, 'docs')`, as sports-betting does, because the docs build runs from the project
root.

### 3. The shipped example is minimal and layout independent

`docs/examples/basic_usage.py` has:
- a gallery-style underlined title,
- one cell that imports the package,
- one cell that ends with the package docstring as a bare expression.

Every layout's `__init__.py` imports nothing heavy, so the example runs on PDM and uv alike, and in the gate where
the package comes from `PYTHONPATH=src` rather than an install. A richer example would differ by layout, which
creates matrix work this change does not need.

### 4. The gate derives its Python from the fixtures

`check_docs.py` reads each fixture's `requires-python`, takes the exclusive upper bound `<3.N`, and uses the
smallest `3.(N-1)` across fixtures, which is 3.14 today. It then runs `uv venv --python 3.14`. This keeps the
fixture-docs-gate rule that the gate restates nothing. When the ml and dataeng bounds rise, the gate follows with
no edit.

If a fixture's `requires-python` has no `<3.N` bound, the gate exits with a prerequisite message rather than
guessing.

uv downloads the interpreter if it is missing, so CI needs no new setup step.

Alternatives considered:
- Hard-code 3.14. This drifts silently.
- Use the Python running the gate. That is how 3.14 slipped through.
- Build each fixture on its own newest version. That needs two environments and doubles the gate's time, for no
  benefit while every docs toolchain is shared.

## Risks / Trade-offs

- **A transitive docs dependency also breaks on 3.14.** The new gate is the mitigation: it runs on 3.14, so the
  first `make tests` after the switch shows it.
- **markdown-exec rebinds `print` in the exec namespace.** The runner points `print` at its buffer while a cell
  runs and restores it afterwards, as sports-betting does. That project's build output confirms it works.
- **Rich HTML from examples is injected into the page unescaped.** The HTML comes from the author's own objects'
  `_repr_html_`, as in Jupyter, so this is accepted.
- **Fixture churn.** All 55 fixtures change, and the changes are near identical. The regen task confirms that
  only the four docs paths and the docs dependency lines move.

## Migration Plan

Existing projects receive the change through `copier update`. A project with its own gallery-format scripts keeps
working: underlined titles and `# %%` cells are read as before. A project that relied on gallery-only features,
such as thumbnails or `sphx_glr` directives, loses them. The changelog entry for the release says so.
