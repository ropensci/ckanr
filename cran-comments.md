## Test environments

* local: R 4.6.1, Ubuntu 24.04 (x86_64-pc-linux-gnu)
* GitHub Codespaces uses the Devcontainer setup. It provides a disposable CKAN 2.9, 2.10, 2.11, or 2.12 instance.
* GitHub Actions runs tests against CKAN 2.9, 2.10, 2.11, and 2.12 on ubuntu-latest (24.04)
* GitHub Actions runs tests without a live CKAN on windows-latest and macOS-latest

## R CMD check results

0 errors | 0 warnings | 0 notes

`R CMD check --as-cran` was run on the built source tarball.
Mocked offline tests run on CRAN without a network connection or a CKAN
instance: 582 test expectations run and 81 skip. Tests that need a live
CKAN instance skip when no instance is configured; the GitHub Actions
matrix runs them against CKAN 2.9 to 2.12.
The suggested package `arrow` was not installed for the local check, so R
reported it as unavailable; no example, test, or vignette requires it.

The previous CRAN release was 0.7.0 (2023-03-17). Versions 0.8.0 to 0.9.0
were developed on GitHub without a CRAN submission, so the version jump in
this release is intentional.

Maintainer: 'Florian Mayer <Florian.Wendelin.Mayer@gmail.com>'

New maintainer:
  Florian Mayer <Florian.Wendelin.Mayer@gmail.com>
Old maintainer:
  Francisco Alves <fjunior.alves.oliveira@gmail.com>


## Reverse dependencies

We checked 1 reverse dependency, comparing R CMD check results across CRAN and dev versions of this package.

 * We saw 0 new problems
  * We failed to check 0 packages

## Method references

There are no published references describing the methods in this package.
The package is an API client that wraps the public CKAN REST API; the
relevant documentation is the CKAN API reference linked from the package
documentation.

--------

`ckanr` now covers the complete CKAN 2.11 and 2.12 APIs and improves test coverage to above 99%.
Older supported CKAN versions are gated through the configured version number, so that users receive helpful warnings if they attempt to use a
not yet or no longer supported API endpoint of their respective CKAN instance.

To support development and provide a solid test target, this release adds a Devcontainer setup with a live CKAN instance to develop and test against.
It adds a GitHub Actions matrix on windows-latest, macos-latest, and ubuntu-latest. Tests run on ubuntu-latest against CKAN versions 2.9-2.12.
The source of `ckanr` now also supports agentic development through guardrails, skills, and support for Opencode in the devcontainer.

This release transfers the package maintainership.

Thank you for your consideration,
Florian Mayer
