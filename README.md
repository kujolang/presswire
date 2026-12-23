# PressWire

[![Version](https://img.shields.io/badge/version-0.3.0-black)](VERSION)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)
[![CI](https://github.com/kujolang/presswire/actions/workflows/validate.yml/badge.svg)](https://github.com/kujolang/presswire/actions/workflows/validate.yml)

PressWire is a local-first Kujo tool for approval-gated publication effects, receipts, corrections, and idempotent local delivery. It has no required hosted service, database server, model key, or sibling-tool dependency.

## Production capabilities

PressWire provides immutable records, append-only audit events, atomic no-overwrite writes, operation and per-record locks, bounded inputs and paginated queries, structured errors, CMS/Git-static/newsletter conformance fixtures, resumable effect reconciliation, explicit compensation rules, optional signed VersionSeal library verification, and deterministic partial-provider fault injection. Optional external capabilities fail honestly when no adapter is configured. It does not claim hosted identity or distributed multi-host coordination.

See the [production review](docs/PRODUCTION_READINESS_REVIEW.md) and completed [hardening worklist](docs/NEXT_SESSION.md).

## Quick install

Requires Kujo 1.5.0 or newer. CI covers 1.5.0, 1.6.0 and 1.11.0.

```bash
git clone https://github.com/kujolang/presswire.git
cd presswire
export KUJO_BIN=/absolute/path/to/kujo
export PATH="$PWD/bin:$PATH"
presswire --version --json
presswire doctor --json
```

## Quick start

```bash
presswire init --state .presswire --json
presswire preflight --input fixtures/core.json --actor publisher --id publication-example --json
presswire validate --id publication-example --json
presswire export --output presswire-export.json --json
```

Run `presswire --help` for the complete command surface. Common flags include `--state`, `--config`, `--input`, `--actor`, `--timestamp`, `--id`, `--path`, `--type`, `--after`, `--limit`, `--output`, `--force`, `--dry-run`, and `--json`. JSON mode uses the stable `ok/data/error/error_code/tool_version/contract_version` envelope. Exit codes are 0 success, 1 operational failure, and 2 usage error.

State defaults to `.presswire/`. Traversal, managed-state and file-leaf symlinks, secret-shaped fields, malformed JSON, incompatible schemas, duplicate IDs, checksum drift, oversized resources, and unsafe overwrites fail closed. Core behavior is implemented entirely in Kujo; adapters remain optional.

## Project structure

```text
presswire.kujo       canonical entrypoint
src/                  publication runtime and shared Kujo modules
tests/                regression, security, and domain suites
schemas/              public JSON contracts
fixtures/             deterministic offline inputs
scripts/              validation gates
docs/                 contracts, security, review, and future work
bin/presswire        logic-free launcher
```

## Verification

```bash
bash scripts/validate.sh
```

The gate checks the entrypoint, every Kujo suite, JSON artifacts, CLI contracts, 16-process lock contention, foreign-runtime boundaries, and the Git diff. Test state is isolated and removed on exit. Optional benchmarks live in `tests/benchmarks/`.

See [contracts and recovery](docs/contracts.md), [security boundaries](docs/security.md), and the [repository audit](docs/audits/repository-hardening.md).
