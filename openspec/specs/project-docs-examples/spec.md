# project-docs-examples Specification

## Purpose

Turn the example scripts of a generated project into documentation pages that show each example's code and what it
produces, so the examples are documented, executed and checked on every docs build.

## Requirements

### Requirement: Every example script becomes a page

Each Python script under the generated project's `docs/examples` directory MUST be rendered as one documentation
page. The page title and introduction MUST come from the script's docstring. Each `# %%` cell MUST become its comment
text as prose, followed by its code as a code block. Scripts MUST stay valid Python that the project's own checks
lint.

#### Scenario: A script with cells

- **WHEN** `docs/examples/basic_usage.py` has a docstring whose first line is `Basic usage`, then two `# %%` cells
  each with a comment line and code
- **THEN** the built docs contain a page titled `Basic usage` whose body shows the docstring introduction, then the
  comment text and code of each cell in order

#### Scenario: Underlined heading in a docstring

- **WHEN** the docstring's first line is underlined with `=` characters, as gallery scripts write it
- **THEN** that line becomes the page's top-level heading

### Requirement: Example pages show what each cell produces

The docs build MUST run each page's cells in order, in one shared namespace per page. Below each cell, the page MUST
show the cell's printed output, then the rich HTML of its last expression's value when the value has one or its
text form otherwise, then any figures the cell left open as inline images. The build MUST NOT require a plotting
library when no example uses one.

#### Scenario: Printed output and a value

- **WHEN** a cell prints `hello` and ends with the expression `1 + 1`
- **THEN** the page shows `hello` and then `2` below that cell's code

#### Scenario: A DataFrame value

- **WHEN** a cell's last expression is a pandas DataFrame
- **THEN** the page shows the DataFrame as an HTML table

#### Scenario: State shared across cells

- **WHEN** one cell assigns `x = 3` and a later cell on the same page ends with `x`
- **THEN** the later cell shows `3`

#### Scenario: No plotting library installed

- **WHEN** the docs build runs in an environment without matplotlib and no example imports it
- **THEN** the build succeeds and the pages show printed output and values

### Requirement: A broken example fails the strict build

An exception raised by any example cell MUST make `properdocs build --strict` fail, and the reported error MUST name
the failing page.

#### Scenario: An example raises

- **WHEN** a cell of an example raises `ZeroDivisionError` and the docs are built with `--strict`
- **THEN** the build exits non-zero and its output names the example's page and the error

### Requirement: The examples section has an index and navigation

The docs MUST have an Examples section whose index page shows the heading and text of `docs/examples/README.md` and
links to every example page by its title. Each subdirectory of `docs/examples` that has its own `README.md` MUST be
a subsection, headed by that README, listing the examples it contains. The site navigation MUST list every
example page under Examples.

#### Scenario: Flat examples

- **WHEN** `docs/examples` holds `README.md` and two scripts
- **THEN** the Examples index shows the README's heading and text and links to both pages, and the navigation lists
  both under Examples

#### Scenario: A subsection

- **WHEN** `docs/examples/plotting` holds a `README.md` headed `Plotting` and one script
- **THEN** the Examples index has a `Plotting` subsection that links to that script's page, and the navigation lists
  the page under `Plotting`

### Requirement: Generated projects ship a working example

Every generated project MUST include at least one example script that imports the project's package and shows a
value, so its docs build runs the examples pipeline from the first commit. The docs build MUST NOT depend on a
package that fails to import on any Python version the layout supports.

#### Scenario: Fresh project docs

- **WHEN** a project of any layout, git provider and package manager is generated and its docs are built with
  `--strict` on the newest Python every layout supports, currently 3.14
- **THEN** the build succeeds and the Examples section contains the shipped example page with its output
