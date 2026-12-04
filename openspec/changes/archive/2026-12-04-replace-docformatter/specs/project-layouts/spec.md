# Spec Delta

## ADDED Requirements

### Requirement: Formatting is stable

The `formatting` task of every generated project MUST be idempotent. Running it on any file MUST leave a result
that its code formatter and its docstring formatter both accept unchanged. A fresh project MUST already be in that
state.

#### Scenario: A function whose body is only a docstring

- **WHEN** a module defines a function whose body is only a docstring, followed by two blank lines and a call to it,
  and the `formatting` task runs
- **THEN** the file is unchanged, and running the task again changes nothing

#### Scenario: Fresh project

- **WHEN** a project of any layout is generated and its `formatting` task runs
- **THEN** no file changes
