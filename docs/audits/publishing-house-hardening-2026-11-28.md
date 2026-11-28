# Publishing House hardening, 2026-11-28

Repository `kujolang/presswire`, branch `main`. Baseline `11192c22ddcfbd527dc12f9673e4ba1eacd92278`.
Verified implementation `f2ddecfaf372bc9190795a1d5a69d8a19a9034bd`.

Offline publication and binding of approval evidence to delivery. VersionSeal owns the approval and ReaderSignal consumes the receipt.

## Findings

| ID | Priority | Area | Finding | Action | Status |
|---|---|---|---|---|---|
| PW-01 | P1 | Evidence verification | The exported VersionSeal evidence helper used ordinary equality on a computed authentication tag. | Use the native constant-time verifier after the existing lowercase-hex check. | Fixed |

## Behavior and verification

The helper still rejects malformed approval evidence, wrong keys, and invalid signature encodings. Regression checks add malformed and uppercase signatures to the existing signed fixture. Local publication, CLI authority checks, persisted approvals and receipts, and all supported encodings are unchanged. This helper is independent of the local publication CLI. No timing benchmark was used to infer constant-time behavior.

Baseline and candidate passed `KUJO_BIN=<path> bash scripts/validate.sh`. Baseline ran on released Kujo 1.10.0. Candidate ran on checksum-verified Kujo 1.5.0 and included compatibility, local publication, offline fixtures and 16 competing writers. `git diff --check` passed.

## Scope

The review followed the CLI and library interfaces, input and output limits,
immutable local storage, concurrency and recovery, fixtures, package and CI
configuration, API compatibility, and the factory's offline dependency graph.
The tool invokes no model. The CLI keeps its bounded JSON result and existing
evidence files. No dependency change or live publishing was required. The
Publishing House Factory fixture was run in an isolated checkout against the
current tools. Its installation lock still controls which revisions are
deployed.
