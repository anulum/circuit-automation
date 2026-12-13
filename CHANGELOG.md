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

- The development lock moves virtualenv to 21.14.13, which fixes PYSEC-2026-4402 (GHSA-cx6f-vjhg-g3cc, CVE-2026-115586): its bash activation script could copy an unescaped `--prompt` value into PS1. virtualenv is a transitive development tool only. The dependency receipt records the new wheel, its metadata and the dependency edge that selects it, and every pinned digest follows the changed files. No other package moves.

### Changed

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
