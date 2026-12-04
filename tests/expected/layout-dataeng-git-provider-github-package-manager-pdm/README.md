[black badge]: <https://img.shields.io/badge/%20style-black-000000.svg>
[black]: <https://github.com/psf/black>
[pydocstringformatter badge]: <https://img.shields.io/badge/%20formatter-pydocstringformatter-fedcba.svg>
[pydocstringformatter]: <https://github.com/DanielNoord/pydocstringformatter>
[ruff badge]: <https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/charliermarsh/ruff/main/assets/badge/v1.json>
[ruff]: <https://github.com/charliermarsh/ruff>
[mypy badge]: <http://www.mypy-lang.org/static/mypy_badge.svg>
[mypy]: <http://mypy-lang.org>
[properdocs badge]: <https://img.shields.io/badge/docs-properdocs-blue.svg?style=flat>
[properdocs]: <https://properdocs.org>
[pip-audit badge]: <https://img.shields.io/badge/security-pip--audit-green>
[pip-audit]: <https://github.com/pypa/pip-audit>
[bandit badge]: <https://img.shields.io/badge/security-bandit-yellow>
[bandit]: <https://github.com/PyCQA/bandit>
[pytest badge]: <https://img.shields.io/badge/tests-pytest-blue>
[pytest]: <https://github.com/pytest-dev/pytest>
[coverage badge]: <https://img.shields.io/badge/coverage-pytest--cov-blue>
[coverage]: <https://github.com/nedbat/coveragepy>
[interrogate badge]: <https://img.shields.io/badge/docstring-interrogate-blue>
[interrogate]: <https://github.com/econchick/interrogate>
[pre-commit badge]: <https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit>
[pre-commit]: <https://github.com/pre-commit/pre-commit>
[nox badge]: <https://img.shields.io/badge/%F0%9F%A6%8A-Nox-D85E00.svg>
[nox]: <https://github.com/wntrblm/nox>
[pythonversion badge]: <https://img.shields.io/pypi/pyversions/test-repo.svg>
[discussions]: <https://github.com/gdouzas/test-repo/discussions>
[discussions badge]: <https://img.shields.io/github/discussions/gdouzas/test-repo>
[ci]: <https://github.com/gdouzas/test-repo/actions?query=workflow>
[ci badge]: <https://github.com/gdouzas/test-repo/actions/workflows/ci.yml/badge.svg?branch=main>
[doc]: <https://github.com/gdouzas/test-repo/actions?query=workflow>
[doc badge]: <https://github.com/gdouzas/test-repo/actions/workflows/doc.yml/badge.svg?branch=main>

# test-repo

[![ci][ci badge]][ci] [![doc][doc badge]][doc]

| Category          | Tools    |
| ------------------| -------- |
| **Development**   | [![black][black badge]][black] [![ruff][ruff badge]][ruff] [![mypy][mypy badge]][mypy] [![pydocstringformatter][pydocstringformatter badge]][pydocstringformatter] |
| **Testing**       | [![pytest][pytest badge]][pytest] [![coverage][coverage badge]][coverage] [![interrogate][interrogate badge]][interrogate] |
| **Security**      | [![pip-audit][pip-audit badge]][pip-audit] [![bandit][bandit badge]][bandit] |
| **Automation**    | [![nox][nox badge]][nox] [![pre-commit][pre-commit badge]][pre-commit] |
| **Package**       |  ![pythonversion][pythonversion badge] |
| **Documentation** | [![properdocs][properdocs badge]][properdocs]|
| **Communication** | [![discussions][discussions badge]][discussions] |

## Introduction

A test project.

## Installation

Development installation requires to clone the repository and then use [PDM](https://github.com/pdm-project/pdm) to install the
project as well as the main and development dependencies. PDM installs through
[uv](https://github.com/astral-sh/uv), so both must be installed:

```bash
git clone https://github.com/gdouzas/test-repo.git
cd test_repo
pdm install
```

## Usage

Run the pipeline. It executes locally against the catalog in `conf/base/catalog.yml`, which
starts in memory so nothing has to be provisioned first:

```bash
python -c "from kedro.io import DataCatalog; from kedro.runner import SequentialRunner; from test_repo.pipeline import create_pipeline; SequentialRunner().run(create_pipeline(), DataCatalog())"
```

Anything placed in `data/` stays out of version control. Kedro telemetry is declined in
`.telemetry`; change it there if you want to send usage data.

## Spec-driven development

The project's engineering constitution lives in `openspec/constitution.md` and binds all work. The
project uses [OpenSpec](https://github.com/Fission-AI/OpenSpec) for spec-driven development: run
`openspec init` once to add the workflow, and `openspec/config.yaml` already names the constitution
as binding.
