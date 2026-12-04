## Why

Every generated project's docs build crashes on Python 3.14 (#17). The `gallery` plugin comes from
`mkdocs-gallery`, whose latest release (0.10.4, September 2024) uses `ast.Str`, which Python 3.14 removed.
There is no fixed release to pin. The template already supports 3.14, so a project that runs its docs session on
its newest Python fails before anything renders. The fixture docs gate did not catch it because it builds with
whatever Python uv picks, which in CI is 3.13.

## What Changes

- **The examples are rendered without `mkdocs-gallery`.** Two new files in the generated `docs` directory replace
  the plugin. `generate_examples.py` is a `gen-files` script that turns each example script into a Markdown page.
  `example_runner.py` runs one cell of an example and renders its output.
  - Example scripts keep the gallery format: a docstring, then `# %%` cells. ruff still checks them.
  - The docstring becomes the page title and introduction. Each cell becomes its text plus a code block.
  - `markdown-exec` runs the code blocks, in one session per page.
  - The runner shows what each cell prints, the HTML of its last value (so a DataFrame renders as a table), and
    any matplotlib figures as inline SVG. When matplotlib is not installed it skips figures, so the template adds
    no plotting dependency.
  - The script also writes the examples index page and a literate-nav `SUMMARY.md` for the examples section.
  - A failing example still fails the strict build, the way the gallery did.
- **Generated projects ship one example.** A short `docs/examples/basic_usage.py` imports the package and shows a
  value. That way every generated project, and every fixture's docs build, exercises the whole examples pipeline
  instead of rendering an empty section.
- **Dependencies and configuration follow.** `mkdocs-gallery` leaves the docs dependencies of both package
  managers. In `properdocs.yml`, the `gallery` plugin is removed, the new script joins the `gen-files` scripts, and
  the nav entry `Examples: generated/gallery` becomes `Examples: generated/examples/`.
- **Examples may print and import per cell.** The ruff per-file ignores for `docs/examples` gain `T201` and
  `E402`, since a cell-style example prints its output and imports what each cell needs.
- **The fixture docs gate builds on Python 3.14.** The gate creates its environment with Python 3.14, the newest
  version every layout supports, so a docs dependency that breaks on that version fails `make tests`.

This applies to every branch of the matrix: all five layouts (`library`, `script`, `service`, `ml`, `dataeng`),
all four git providers and both package managers. The docs files and `properdocs.yml` changes don't depend on the
provider. The dependency change is applied to the PDM `docs` group and to the uv `dev` group alike.

### Out of scope

- Python 3.15 for the `ml` and `dataeng` layouts (#13). It stays blocked on Metaflow and Kedro releases and gets
  its own change.
- A link from each example page to its source on the git provider. The URL format differs by provider, and
  `gen-files` already sets each page's edit path.
- Migrating projects already generated from the template. `copier update` carries the change like any other.
- Other docs dependencies, such as the `pandas` entry in the docs group.

## Capabilities

### New Capabilities

- `project-docs-examples`: How a generated project turns its example scripts into documentation pages. This
  covers the script format, what a rendered page shows, the examples navigation, and how a broken example fails
  the build.

### Modified Capabilities

- `fixture-docs-gate`: The gate builds the docs with a fixed Python version, the newest every layout supports,
  instead of whatever the environment provides.

## Impact

- Template:
  - `project/properdocs.yml.jinja`
  - `project/pyproject.toml.jinja` (the docs dependencies, under both package managers)
  - New `project/docs/generate_examples.py.jinja`, `project/docs/example_runner.py` and
    `project/docs/examples/basic_usage.py.jinja`
- Repository:
  - `scripts/check_docs.py`
- Fixtures: all 55 under `tests/expected` are regenerated. Their `properdocs.yml`, `pyproject.toml` and `docs`
  directories change. Fixtures have no lock file, so nothing else moves.
- Dependencies: generated projects drop `mkdocs-gallery` and its transitive dependencies. They add none.
