# Spec Delta

## MODIFIED Requirements

### Requirement: Coverage derives from the fixtures

The gate MUST discover its fixture set by listing `tests/expected/` and MUST derive the toolchain
it installs from the docs dependency groups the fixtures themselves declare, restating neither.
Builds run in one shared environment provisioned by uv, in temporary copies of the fixtures, with
`PYTHONPATH=src`, and never write to the repository tree. The environment MUST use the newest Python
that every layout supports, currently 3.14, whatever Python runs the gate.

#### Scenario: A fixture is added

- **WHEN** the fixture regeneration script adds or removes a fixture
- **THEN** the gate's coverage follows with no edit to the gate

#### Scenario: Docs dependencies change

- **WHEN** a fixture's docs dependency declaration changes
- **THEN** the gate installs the new toolchain with no edit to the gate

#### Scenario: A docs dependency breaks on the newest Python

- **WHEN** a docs dependency fails to import on Python 3.14 and the gate runs under Python 3.13
- **THEN** the gate still builds with Python 3.14, and `make tests` fails naming the fixtures whose build broke
