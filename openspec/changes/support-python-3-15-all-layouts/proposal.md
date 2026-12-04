## Why

The `ml` and `dataeng` layouts still stop at Python 3.14 while the other three layouts reach 3.15 (#13). Metaflow
2.19.41 fails to import on 3.15 because it uses `typing.no_type_check_decorator`, which 3.15 removed. Kedro 1.8.0
raises `KedroPythonVersionWarning`, which the generated pytest config turns into an error (kedro-org/kedro#5851).
This change raises the two layouts to 3.15 as soon as both projects publish releases that work there.

**This change is blocked.** As of 2026-12-03, Metaflow is at 2.19.41 and Kedro is at 1.8.0, and neither supports
3.15. Group 1 of the tasks checks for those releases, and no other task starts until it passes.

## What Changes

- **The `ml` and `dataeng` layouts support Python 3.15.** Their newest supported version in `copier.yml` becomes
  15, like the other layouts. So their default range becomes `>=3.11, <3.16`, and a range up to `<3.16` is no
  longer rejected.
- **The generated minimum dependency versions follow.** The `metaflow` and `kedro` lower bounds in the generated
  `pyproject.toml` rise to the first releases that work on 3.15, so a fresh lock cannot pick a release that
  breaks there.
- **The per-layout ceiling stays.** Every layout now has the same newest version, but the mechanism remains in
  `copier.yml` for the next time one layout's dependencies lag behind.

The change affects the `ml` and `dataeng` layouts, on all four git providers and both package managers. `library`,
`script` and `service` are unchanged, since they already reach 3.15.

### Out of scope

- Python 3.16 for any layout.
- The pytest setting that turns warnings into errors. It stays, since it is how the version warning was caught.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `python-version-support`: The newest supported version is 3.15 for every layout, so the scenarios that describe
  the older `ml` and `dataeng` ceiling change.

## Impact

- `copier.yml`: the `python_newest_supported` default.
- `project/pyproject.toml.jinja`: the `metaflow` and `kedro` lower bounds.
- `tests/test_copier.bats`: the rejection cases for `ml` and `dataeng`.
- Fixtures: the 16 `ml` and `dataeng` fixtures under `tests/expected` are regenerated, covering `requires-python`,
  the classifiers, the nox versions, the CI matrices and the dependency bounds.
- The docs gate, if `replace-mkdocs-gallery` has landed: it picks the newest Python every layout supports, so it
  moves to 3.15. The docs toolchain must build on 3.15.
