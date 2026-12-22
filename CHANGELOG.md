<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-AUTOMATION — repository foundation
-->

# Changelog

## [Unreleased]

Repository foundation and validation tooling are being prepared. There is no released package, equipment controller, robotics runner, surface-clamp daemon, qualified record schema, connected workcell or hosted service.

### Security

- The CodeQL analysis uses the command-line tool 2.27.7 instead of 2.27.2, which fixes GHSA-xxjw-29hm-5vc9. The workflow passes no credential to the tool. It downloads the Python bundle, 111 MB instead of 693 MB.
- The development lock moves virtualenv to 21.14.13, which fixes PYSEC-2026-4402 (GHSA-cx6f-vjhg-g3cc, CVE-2026-115586): its bash activation script could copy an unescaped `--prompt` value into PS1. virtualenv is a transitive development tool only. The dependency receipt records the new wheel, its metadata and the dependency edge that selects it, and every pinned digest follows the changed files. No other package moves.

### Added

- Every workflow job starts with Harden-Runner 2.24.1, which records the job's outbound connections.
- Pull requests get a dependency review that fails at an advisory of any severity.
- Semgrep 1.190.0 holds the Python code to local rules (`make semgrep`).
- A weekly workflow checks the external links of the documentation with lychee 0.24.2 (`make link-check`).
- A commit hook inspects shell scripts with ShellCheck.
- The dependency audits also run osv-scanner 2.8.1 on the locks, against the OSV database.
- The commit hooks check the house style of the prose with Vale 3.32.0: British forms, and no praise in place of a measured fact.
- The commit hooks check British spelling (typos), Markdown (rumdl), YAML (yamllint), the layout of TOML files (taplo) and the form of the commit subject (conventional-pre-commit). The present texts follow these checks.

### Changed

- The README, PRACTICES.md and COMPLIANCE.md state that the author reviews every change; they no longer promise an independent reader.
- The development interpreter moves from CPython 3.13.16 to 3.13.18, and the supported range starts there. The interpreter that the tests must see refused moves from 3.12.14 to 3.12.16.
- The Scorecard analysis uses the action's image 2.6.0 instead of 2.5.0, with Scorecard 5.7.0.
- The archive metadata titles the record "SC NEUROMORPHIC COMPUTING SYSTEMS Circuit Automation", so it names the group the repository belongs to; only the title changes.
- The open Dependabot updates are adopted: the development lock moves coverage to 7.17.3, markdown to 3.11.3, ruff to 0.17.6, uv to 0.13.10 and zizmor to 1.32.0; the rejection lock moves coverage to 7.17.3; the workflows pin astral-sh/setup-uv at v10.4.0 and github/codeql-action at v4.39.5; CI installs uv 0.13.10, the locked version. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- The open Dependabot updates are adopted: the development lock moves coverage to 7.17.5, markdown to 3.11.4 and zizmor to 1.33.1; the rejection lock moves coverage to 7.17.5. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- The open Dependabot updates are adopted: the development lock moves coverage to 7.18.0 and filelock to 4.3.0; the rejection lock moves coverage to 7.18.0. The move to filelock 4.3.0 fixes the open security advisories Dependabot reports for it (three medium and three low). The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- The README shows the repository's header image, one badge block (CI, GitHub Sponsors, Buy Me a Coffee, the licence, REUSE, OpenSSF Best Practices), the group map linking `docs/ecosystem.md`, the page the group shares, a Standards section, and the PROTOSCIENCE, ANULUM and Fortis Studio logos at fixed heights; the brand marks are kept in `docs/assets/brand/`. `COMPLIANCE.md` and `PRACTICES.md` state, from measured facts, the standards and practices the repository implements and those planned.
- The brand marks and logos are the shared brand kit's files: their metadata is the house set (title, author, description, copyright, comment) with no tool name, and every repository of every group carries the same bytes. The decoded images are unchanged. The ANULUM logo, the Fortis Studio logo and the ANULUM company logo are owner-supplied marks like the others: `REUSE.toml` places them under `LicenseRef-Owner-Supplied-Emblem` instead of the repository licence, and that licence text names them. Every pinned size and digest follows.
- The source release v0.1.0 is archived on Zenodo. The README shows its DOI (10.5281/zenodo.24983057, all versions), `CITATION.cff` carries the version, the release date and both DOIs, and `COMPLIANCE.md` marks Semantic Versioning as implemented. The documentation policy accepts this one DOI and still refuses every other.
- The open Dependabot updates are adopted: the development lock moves mypy to 2.4.1, pre-commit to 4.7.0 and reuse to 6.3.0 and adds ast-serialize 0.13.1; the workflows pin astral-sh/setup-uv at v10.4.2. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- `codemeta.json` describes the repository in the CodeMeta vocabulary: name, version, DOI, licence, author, repository and keywords, read from `CITATION.cff`, `.zenodo.json` and `repository-domain.json`. A test fails when the files disagree, and the repository policy requires the file and its licence sidecar.
- The documentation workflow publishes the validated documentation on GitHub Pages. Its validation job keeps read-only permissions and uploads the site it built; a new `pages` job, run only for a push to `main`, deploys that site with the pinned `actions/deploy-pages` and is the only job that holds `pages: write` and `id-token: write`. The workflow policy admits exactly that job and that upload, and refuses any other permission, environment, trigger, runner, action pin or input; `workflow-provenance.json` records both actions.
- The open Dependabot updates are adopted: the development lock moves cyclonedx-bom to 9.0.2, mkdocs-material to 9.8.2, packaging to 26.4, types-jsonschema to 4.26.0.20261006 and uv to 0.13.13; the workflows pin github/codeql-action at v4.39.6; CI installs uv 0.13.13, the locked version. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- The dependency chain is up to date: the development lock moves babel to 2.19.0, backrefs to 8.3.3, cachecontrol to 0.15.0, certifi to 2026.11.20, chardet to 7.7.0, charset-normalizer to 3.5.3, click to 8.5.1, cyclonedx-python-lib to 11.14.0, distlib to 0.4.5, filelock to 4.7.0, griffelib to 2.5.0, idna to 3.22, iniconfig to 2.3.1, jsonpointer to 3.12, librt to 0.17.0, lxml to 6.2.1, markdown-it-py to 4.4.0, markupsafe to 3.0.4, mkdocs-autorefs to 1.4.5, mkdocs-material to 9.8.3, mkdocstrings to 1.0.8, mkdocstrings-python to 2.0.12, msgpack to 1.2.4, mypy to 2.5.0, mypy-extensions to 1.2.0, nodeenv to 1.12.0, pip to 26.3.1, platformdirs to 4.16.0, pluggy to 1.7.0, py-serializable to 2.2.0, pygments to 2.21.1, pymdown-extensions to 14.0.1, pyparsing to 3.3.4, pytest to 9.2.0, pytest-xdist to 3.9.0, python-dateutil to 4.0.0, python-discovery to 1.9.15, pyyaml to 6.0.5, rpds-py to 2026.9.1, ruff to 0.17.8, stevedore to 5.10.0, tomli to 2.5.0, tomlkit to 0.15.3, types-jsonschema to 4.26.0.20261220, types-markdown to 3.11.4.20261217, types-pyyaml to 6.0.12.20261220, tzdata to 2026.6, urllib3 to 2.8.1, uv to 0.14.0, virtualenv to 21.19.0 and watchdog to 7.1.1 and adds conventional-pre-commit 4.5.0, rumdl 0.4.3, taplo 0.9.3, typos 1.53.0 and yamllint 1.38.0; the workflows pin actions/upload-pages-artifact at v5.0.1 and github/codeql-action at v4.39.7; CI installs uv 0.14.0, the locked version. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.
- The dependency chain is up to date: the development lock adds shellcheck-py 0.12.0.1. The dependency and workflow receipts record what moved, and every pinned digest follows the changed files.

<!-- releases -->
