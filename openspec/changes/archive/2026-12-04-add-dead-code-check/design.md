# Design

## Context

Running vulture 2.16 at its default confidence over `src` and `tests` of each layout's rendered fixture reports
these names:

| Layout | Findings |
|---|---|
| `service` | `health` (route function) and `status` (pydantic field) in `app.py` |
| `ml` | `start` (`@step` method) in `flow.py` |
| all | `TMP_DIR` and `FIXTURES_DIR` in `tests/__init__.py` |

`library`, `script` and `dataeng` have no findings in `src`. Scanned alone, `src` would also report the `ml` step
artifact `total` and the `dataeng` function `create_pipeline`, but the generated tests use both, so a run that
includes `tests` does not.

The `checks` session loops over `FILES` (`src`, `tests`, `docs`, `noxfile.py`), and already runs some tools only
for one entry, such as interrogate for `src`.

## Decisions

### Default confidence, not 80

vulture gives unused functions, classes and variables 60% confidence, and imports 90%. At `min_confidence = 80`,
it would report none of what the issue asks for. So the threshold stays at 60, and false positives are declared
instead.

### Declare names in `[tool.vulture]`, not a whitelist module

vulture reads `ignore_names` and `ignore_decorators` from `pyproject.toml`. The template renders them per layout:

- `service`: `ignore_decorators = ["@app.get"]` and `ignore_names = ["status"]`
- `ml`: `ignore_decorators = ["@step"]`
- all layouts: `TMP_DIR` and `FIXTURES_DIR`

The alternative, a whitelist module, is one more file in every project, and it must be kept importable. Config
entries are visible next to the other tool settings, and a user extends them the same way.

### One run over `src` and `tests`, once per session

vulture needs both trees in one run, to see that a test uses a source name. The session runs it when
`file == 'src'`, with `paths = ["src", "tests"]` from the config, the same way interrogate runs once.

## Risks / Trade-offs

- **vulture needs whole-program analysis, so a single path misses cross-file uses.** Running it once over both
  trees covers this.
- **Users' dynamic names will need declaring.** The contributing guide shows how to declare one.
