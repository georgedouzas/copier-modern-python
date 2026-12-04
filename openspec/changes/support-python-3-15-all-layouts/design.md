# Design

## Context

`copier.yml` derives each layout's newest supported Python from a hidden `python_newest_supported` question. It
is 15 for `library`, `script` and `service`, and 14 for `ml` and `dataeng`. The default range, the validator
message and every derived version list come from it.

## Decisions

### Keep the per-layout expression

Every layout now reaches 15, so the expression could collapse to a constant. It stays per layout, because a
layout's heavy framework lagging behind a new Python release happens every year. With the expression in place,
the next lag is a one-line change.

### Raise the framework floors

A lower bound below the first 3.15-ready release would let a resolver pick a release that breaks on 3.15 when the
project runs there. The floors move to the versions that group 1 records.

## Upstream versions

Filled in by tasks 1.1 and 1.2:

- Metaflow: not yet released (2.19.41 on 2026-12-03 fails to import on 3.15)
- Kedro: not yet released (1.8.0 on 2026-12-03 warns on 3.15)

## Risks / Trade-offs

- [A Metaflow or Kedro transitive dependency also lacks 3.15 wheels] → Task 3.1 runs the full install on 3.15
  with both package managers.
- [The docs toolchain fails on 3.15 once the gate moves there] → Task 2.5 runs the gate as part of `make tests`.
  A failure there is a separate issue to fix before this change lands.
