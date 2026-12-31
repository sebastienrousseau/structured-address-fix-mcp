# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.8] - 2026-12-06

### Added

- A manual page, `structured-address-fix-mcp(1)`. `make man` builds it from the argument
  parser with `argparse-manpage`; what the parser cannot say (exit status,
  examples, where to report a bug) stands in `man/structured-address-fix-mcp.include`.
  `make install-man` and `make uninstall-man` take `PREFIX` and `DESTDIR`.
  A test compares the page with `--help` both ways, and CI fails when the
  page is missing or `man` warns about it. The wheel does not carry the
  page: poetry-core cannot put files under `share/man`.

### Security

- `docutils` 0.23.2 in the build tools, with a floor of 0.23.1: older
  releases have two advisories. `ruff` 0.17.8 and `mypy` 2.5.0.

### Changed

- The shared suite conformance file is split by theme into
  `tests/test_suite_conformance.py` (versioning, the coverage gate, the
  Python floor) and `tests/test_suite_conformance_tooling.py` (shipped
  files, toolchain, CI), each within the 500-line file ceiling and each
  with its own canonical stamp. Every assertion is unchanged;
  `_dev_spec` is split into helpers to bring it under the complexity
  ceilings, and a new check fails if either file goes missing.
- The copy also catches up with the canonical one: the release-workflow
  check accepts a published GitHub release as well as a tag push.
- `tests/test_suite_conformance.py` and
  `tests/test_suite_conformance_tooling.py` take the current canonical
  copies from code-portfolio-compliance (`suite_conformance/`, rolled
  out with `tools/suite_rollout.py`): their docstrings and the
  self-check's failure message now say where to change them. No
  assertion changes.

## [0.0.7] - 2026-12-05

### Security

- The release tooling (`requirements/build.txt`) floors `filelock >= 4.2.1`
  (GHSA-9vhv-jxww-xfm5, GHSA-567q-5qvw-pf92, GHSA-v4x8-3wr5-3wq8; it pinned
  4.0.10) and `certifi >= 2026.10.19` (PYSEC-2026-4320; it pinned
  2026.7.22), and keeps `virtualenv >= 21.14.13` (GHSA-cx6f-vjhg-g3cc).
  filelock 4.2.1 needs Python 3.11 and only 3.12 jobs install the tree, so
  it is compiled for 3.12, universally: that restores the pins (cachecontrol
  among them) a non-universal Dependabot recompile dropped, without which
  `pip install --require-hashes -r requirements/build.txt` failed.
- The release SBOM job points `cyclonedx-py environment` and `pip-licenses`
  at the Poetry venv (`poetry env info --executable`). Run through `poetry
  run`, they described their own interpreter, so the SBOM listed the SBOM
  tooling instead of the runtime set.
- `mcp >= 1.30.0, != 2.0.*, != 2.1.*` (GHSA-84m7-p3x7-pcfv), so neither
  affected range can resolve. Also `opentelemetry-api >= 1.45.1`
  (GHSA-xcq7-p3pf-p88h) and `certifi >= 2026.10.19` (PYSEC-2026-4320); black
  moves to 26.10.1 (CVE-2026-114134).
- The MCP Inspector conformance job pins
  `@modelcontextprotocol/inspector@2.10.1`, so a new npm publish cannot
  change what CI runs.

### Changed

- Dependency updates: certifi 2026.11.20, opentelemetry-api 1.45.3,
  pytest-asyncio 1.5.0, ruff 0.17.6, dulwich 1.2.22, filelock 4.3.2,
  poetry 2.5.2, cyclonedx-bom 9.0.2; the container image moves to
  `python:3.15-slim`; GitHub Actions updates for CodeQL, Scorecard,
  cosign-installer and sbom-action.
- Every action in CI is pinned by commit SHA and every `pip install` is
  hash-pinned (or `--no-deps` for the package itself), clearing the
  Scorecard Pinned-Dependencies alerts.
- `glama.json` carries a descriptive title, and the README's Glama badge
  uses the MCP server standard's HTML form.
- Version moves to `0.0.7` in lockstep with `structured-address-fix`
  0.0.7, in `pyproject.toml`, `__version__`, `server.json`, `glama.json`,
  `CITATION.cff` (which had stayed at 0.0.5) and the README.
- `poetry.lock` and the hash-pinned test and lint trees lock
  `structured-address-fix` 0.0.6, the newest core on PyPI, in place of
  0.0.4.

## [0.0.6] - 2026-10-04

### Documentation

- Standardized documentation formatting and license references.
- Synchronized release version metadata across packaging descriptors.

## [0.0.5] - 2026-10-03

### Added

- Framework adapters in `structured_address_fix_mcp.adapters` (`as_langchain_tools`,
  `as_crewai_tools`, `as_llamaindex_tools`) exposing all registered server
  tools to agent frameworks lazily without heavy mandatory runtime dependencies.
- Added `AGENTS.md` defining repository invariants and verification gates.
- Normalized dual licensing to full Apache 2.0 text and added `LICENSES/` tree.
- `--transport streamable-http` and `--transport sse`, with `--host` and
  `--port`. Streamable HTTP serves both current protocol revisions
  (2026-07-28 stateless with `server/discover`, and 2025-11-25 with the
  `initialize` handshake) on one endpoint and streams responses as
  server-sent events; `sse` serves the older HTTP+SSE transport. stdio
  stays the default and is unchanged. `--version` prints the version.
  ADR 0001 records the decision.

### Fixed

- The Glama and MCP-registry manifests (`glama.json`, `server.json`) named a
  release several versions old, so the directory listings advertised a stale
  install; both are stamped to the shipped version and a CI job now fails
  when they, the package version and the changelog disagree.
- Normalized Glama license metadata to dual license `Apache-2.0 OR MIT`.

## [0.0.4] - 2026-08-29

Documents four tools that were registered and missing from the README,
and adds the benchmark and drift check this repository lacked.

### Fixed

- `normalize_country_code`, `split_street_and_building`,
  `validate_postal_policy` and `parse_address_libpostal` were all
  registered MCP tools and appeared nowhere in the README. They are now
  listed.
- The README said **9 tools**. The server registers **13**.

### Added

- `tests/test_readme_documents_every_tool.py`, which fails when a
  registered tool is missing from the README, when a documented tool no
  longer exists, or when the stated count disagrees with reality. All
  three conditions were live when it was written.
- `benches/bench_tool_dispatch.py` measures what an agent waits for. The
  thirteen tools fall into two groups about two orders of magnitude
  apart: lookups and string helpers an agent can call in a loop, and the
  classify → assess → remediate pipeline, which is priced for screening
  first and fixing second.
- The benchmark reports **which parser backend** `parse_address_libpostal`
  actually used. Without the optional `postal` extra a deterministic
  fallback runs instead of libpostal, and a single number with no label
  would invite quoting a figure for code that never executed.
- `scripts/check_suite_consistency.py` and a scheduled `Suite
  Consistency` workflow comparing this tree, and `structured-address-fix`,
  against PyPI.

### Changed

- Version moved to `0.0.4` in step with `structured-address-fix`.

## [0.0.3] - 2026-08-28

`get_cutover_date` reported a date Swift had withdrawn.

### Fixed

- The tool whose one job is to report the binding structured-address date
  returned `{"date": "2026-11-14", "scheme": "SWIFT CBPR+ UG2026"}`
  unconditionally, as did the `saf://cutover-date` resource. Swift accepted a
  community request on 27 August 2026 and deferred every payments change in
  Standards Release 2026. An agent asking the binding date was handed a
  withdrawn one, with Swift named as the authority.
- `date` is `null` now. The withdrawn date is still returned as
  `announced_date`, labelled, alongside `status`, `deferred_on`,
  `replacement_timing` and the Swift announcement as `source`.
  `requirement_stands` is true: the rule was agreed in 2023 and stands.
- `applies_to` records that the deferral is Swift's and covers CBPR+.
  Domestic market infrastructures set their own timing.

### Changed

- The `saf://cutover-date` resource test asserts against the tool rather than
  a second copy of its payload, so the two cannot drift.
- `structured-address-fix` floor raised to `>=0.0.3`, which introduced the
  constants this server imports. The hash-pinned CI locks pinned `0.0.1` and
  are regenerated.

## [0.0.2] - 2026-07-17

### Fixed

- Release-workflow fixes shipped: the SBOM job no longer breaks on a stale
  dev path dependency, and `server.json` fits the MCP registry description
  limit. The core is installed hash-pinned from PyPI.

## [0.0.1] - 2026-07-17

Initial release: the Model Context Protocol (MCP) server for
[`structured-address-fix`](https://github.com/sebastienrousseau/structured-address-fix),
exposing ISO 20022 postal-address assessment and remediation as agent
tools ahead of the 14 November 2026 cliff, when fully unstructured
addresses are rejected across CBPR+, HVPS+, T2, CHAPS, and Fedwire.

### Added

- **9 MCP tools over stdio**, each a thin, typed wrapper over the shared
  `structured_address_fix.services` facade (identical behaviour to the
  CLI and any other consumer of the core):
  - `list_policies` — list every available address policy (rulebook)
    with its tier.
  - `classify_address` — classify a postal address as structured,
    hybrid, or unstructured.
  - `assess_address` — score a single address against a policy and
    return its findings.
  - `assess_message` — assess every addressed party in a pacs.008 /
    pain.001 message.
  - `remediate_address` — propose the compliant form of an address,
    with explained before/after and confidence-scored patch operations.
  - `remediate_message` — assess and remediate every addressed party in
    a message, optionally applying the operations and returning the
    patched XML.
  - `preview_patch` — return the patch operations remediation would
    apply (a dry run).
  - `explain_finding` — explain what a finding code means and how to
    resolve it.
  - `get_cutover_date` — return the binding November 2026
    structured-address cutover date and the scheme that sets it.
- **`structured-address-fix-mcp` console entry point** launching the
  FastMCP server over stdio (`--version` supported).
- **Error convention**: tools catch the documented domain, validation,
  and value errors and return an `{"error": ...}` payload rather than
  raising into the MCP client transport.
- **Read-only tool annotations**: every tool is marked
  `readOnlyHint` / non-destructive / idempotent / closed-world, since
  each computes purely over its arguments and bundled data.
- **Supply chain**: 100% line + branch coverage gate, ruff + black +
  mypy `--strict` + bandit + interrogate in CI across Python 3.12/3.13;
  OpenSSF Scorecard; SLSA Build L3 provenance + PEP 740 sigstore
  attestations on release; CycloneDX 1.6 + SPDX 2.3 + pip-licenses
  SBOMs on every GitHub release; NIST SP 800-218 SSDF practice mapping
  in `SECURITY.md`; MCP registry + Glama directory manifests.

[0.0.8]: https://github.com/sebastienrousseau/structured-address-fix-mcp/releases/tag/v0.0.8
[0.0.7]: https://github.com/sebastienrousseau/structured-address-fix-mcp/releases/tag/v0.0.7
[0.0.6]: https://github.com/sebastienrousseau/structured-address-fix-mcp/releases/tag/v0.0.6
[0.0.5]: https://github.com/sebastienrousseau/structured-address-fix-mcp/releases/tag/v0.0.5
[0.0.1]: https://github.com/sebastienrousseau/structured-address-fix-mcp/releases/tag/v0.0.2
