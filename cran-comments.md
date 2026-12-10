## Test environments

* local: R 4.6.1, Ubuntu 24.04 (x86_64-pc-linux-gnu), source tarball,
  `devtools::check(remote = TRUE, manual = TRUE)` against a local CKAN 2.12
* win-builder: R-devel
* GitHub Codespaces: Devcontainer with a disposable CKAN 2.9, 2.10, 2.11,
  or 2.12 instance
* GitHub Actions, ubuntu-latest: R-release against CKAN 2.9, 2.10, 2.11,
  and 2.12; R-devel against CKAN 2.12
* GitHub Actions, windows-latest: R-release, R-devel, and R-oldrel
* GitHub Actions, macOS arm64 (macos-latest): R-release and R-oldrel
* GitHub Actions, macOS x86_64 (macos-15-intel): R-release

## R CMD check results

0 errors | 0 warnings | 1 note

The note is the expected maintainer change (see below). The local check
with `manual = TRUE` built the PDF manual and passed the HTML manual check.
win-builder (R-devel) reported 0 errors and 0 warnings with the same note.

Mocked offline tests run on CRAN without a network connection or a CKAN
instance: 582 expectations run and 81 skip. Tests that need a live CKAN
instance skip when no instance is configured; the GitHub Actions matrix
runs them against CKAN 2.9 to 2.12.

`arrow` is optional and only used for Parquet downloads. It was not
installed for the local check, so R reported it as unavailable; no test,
example, or vignette requires it.

The previous CRAN release was 0.7.0 (2023-03-17). Versions 0.8.0 to 0.9.1
were developed on GitHub without a CRAN submission. This release is
versioned 1.0.0: the API surface is stable and 0.9.1 was never published,
so the version jump is intentional.

Maintainer: 'Florian Mayer <Florian.Wendelin.Mayer@gmail.com>'

New maintainer:
  Florian Mayer <Florian.Wendelin.Mayer@gmail.com>
Old maintainer:
  Francisco Alves <fjunior.alves.oliveira@gmail.com>

## Reverse dependencies

`revdepcheck` compared the CRAN (0.7.0) and development (1.0.0) versions
against the two reverse dependencies. 'opendatatoronto' 0.1.6 passed with
no new problems. 'One4All' 0.5 was not checked: it failed to install in the
checking environment because its dependency 'mongolite' needs the 'mongoc'
system library, which was not available.

Both packages call only stable client functions (`ckanr_setup()`,
`package_show()`, `package_search()`, `package_list_current()`,
`as.ckan_package()`, `resource_show()`, `ckan_fetch()`, `ds_search()`, and
`resource_create()`). Neither uses the DataStore DBI/dbplyr interface or
the error messages changed in this release.

## Method references

There are no published references describing the methods in this package.
The package is an API client that wraps the public CKAN REST API; the
relevant documentation is the CKAN API reference linked from the package
documentation.

--------

`ckanr` covers the CKAN 2.11 and 2.12 APIs and increases test coverage.
Older supported CKAN versions are gated through the configured version
number, so users receive helpful warnings when they call an endpoint that
their CKAN instance does not support.

This release adds a Devcontainer setup with a live CKAN instance for
development and testing. It adds a GitHub Actions matrix on windows-latest,
macOS-latest, and ubuntu-latest. Tests run on ubuntu-latest against CKAN
versions 2.9 to 2.12. The source also supports agentic development through
guardrails, skills, and OpenCode in the devcontainer.

This release transfers the package maintainership.

Thank you for your consideration,
Florian Mayer
