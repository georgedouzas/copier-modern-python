# Spec Delta

## MODIFIED Requirements

### Requirement: Uniform quality floor

The set of task names MUST be the same across layouts, except where a task does not apply, in
which case its absence MUST be documented. Formatting, linting, type checking, security scanning,
docstring coverage, dead code detection, and dependency auditing MUST be applied at the same strictness
to every layout.

#### Scenario: Checks across layouts

- **WHEN** the `checks` task runs in any generated project
- **THEN** the same tools run at the same strictness regardless of layout

## ADDED Requirements

### Requirement: Dead code is reported

The `checks` task of every generated project MUST report unused functions, classes, methods, attributes, variables,
imports and unreachable code in `src` and `tests`, and MUST fail when it finds any. A name used only through a
framework convention MUST be declared once in the project configuration rather than suppressed inline.

#### Scenario: An unused function

- **WHEN** a function that nothing calls is added to the package and the `checks` task runs
- **THEN** the task fails and names the function and its file and line

#### Scenario: A test helper used by a test

- **WHEN** a constant in `tests/__init__.py` is imported by a test
- **THEN** the dead code check does not report it

### Requirement: A fresh project has no dead code findings

Every generated project MUST pass the dead code check immediately after generation, in every layout, including the
names its framework calls by convention.

#### Scenario: Fresh service project

- **WHEN** a `service` project is generated and its `checks` task runs
- **THEN** the health route and the response model's fields are not reported

#### Scenario: Fresh ml project

- **WHEN** an `ml` project is generated and its `checks` task runs
- **THEN** the flow's steps and the artifacts the steps store are not reported
