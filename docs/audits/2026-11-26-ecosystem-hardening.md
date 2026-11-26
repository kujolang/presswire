# PressWire hardening, November 26, 2026

Public main started at 2f8bd7054a62101ff3e97f3e1a0a61a77d35fe22. Implementation verification ended at 578dfa873bb530551f073d9217386b95d651c681. PressWire records approval-gated local publication, preserves append-only audit evidence, and supports export and reconciliation. Kujo provides bounded filesystem and streaming operations.

The baseline passed the complete validation gate with released Kujo 1.0.1 and 1.4.0, including 16 competing processes. Review covered entry points, approvals, destination safety, persistence and recovery, query order and bounds, adapter helpers, signed evidence, exports, package installation, and release checks. The supported runtime for current source is Kujo 1.5.0.

| Priority | Area | Finding and evidence | Resolution |
| --- | --- | --- | --- |
| P1 | Authority boundary | An explicit output path could overlap immutable records, history, locks or metadata. | Reserve managed state and its canonical aliases for PressWire. Check destinations for regular-file semantics and use confined writes or verified snapshots. |
| P1 | Installed entry point | Module resolution could select caller-controlled source before installed modules. | Isolate the launcher module root and clear ambient module and argument overrides. The installed tool still reads the caller's working directory for local data. |
| P1 | Artifact delivery | The native buffered read and write ceiling was 8 MiB, while PressWire accepted 64 MiB. | Stream a bounded, checked snapshot before delivery. Preserve no-overwrite behavior and same-volume or cross-volume force replacement. The full 64 MiB fixture verified delivered bytes. |
| P2 | Persistence and recovery | Initialization could overwrite metadata concurrently. Known record locks could delay failure until after publication, and cleanup could obscure committed state. | Create metadata first-writer-only, detect known conflicts before publish, and preserve delivery receipts and commit status across persistence or cleanup errors. |
| P2 | Query limits | Queries allocated and sorted all record names and encoded JSON to measure its byte length. | Walk bounded native directory pages ordered by bare IDs and count UTF-8 bytes directly. Reject oversized serialized file exports with a structured result. |
| P2 | Reconciliation | An unrelated provider state could be adopted or enable retry based only on phase. | Require matching effect, adapter and idempotency identifiers for those decisions. Phase-only evidence reports inspection, and conflicting identifiers return an error. |
| P3 | Supported runtimes | CI compiled a historical source pin without covering the new native filesystem minimum. | Verify the complete gate on checksum-verified official Kujo 1.5.0 and 1.6.0. |

## Compatibility and measurements

Existing record and envelope versions, default IDs, output path approval binding, legacy VersionSeal approvals, bare-ID cursors and offline behavior remain in force. The public version tag remains immutable. Current source raises its minimum runtime for confined file operations and complete 64 MiB publication. Reconciliation callers must supply identities for confirmation or retry. Operator-selected ancestors and local approval provenance remain part of the trust boundary.

With released Kujo 1.5.0 on Intel macOS, five alternating runs of five 4 MiB forced replacements had median times of 1,077 to 1,117 ms and median peak invocation RSS of 39.6 to 29.0 MB. Output bytes matched, with SHA-256 3cab7815c40973b8fb036c7a2a69b3649882622a4a0a2f1a980efa4ef8545577. The independently measured 100-record export took 361 to 410 ms with median peak RSS of 18.6 to 19.1 MB. Its SHA-256 was 9a9f0f4942a64c48d02baf6ef1b16ce0218b477f9b1c71797c32b31a199f5c36 in both revisions. The 100,000-entry scan ceiling and 1,000-name retention bound cover directory sizes outside the small benchmark. Build size and model token usage were outside these workloads.

## Verification

- The native validation gate checks CLI, approval compatibility, records, storage, audit, offline providers, and 16 concurrent writers. The complete gates passed on released 1.5.0 and 1.6.0 and development 1.10.0.
- Scratch-only release tests verified the 64 MiB limit across APFS and an isolated HFS+ RAM volume, including replacement of a prior fixture and preservation of output after a one-byte oversized rejection. The artifact SHA-256 is c406f33f7672a3ad6bf7882ed4a614fb7e7e433d1ef835e2b89827820feaa50d.
- The persistence fixture denies record-directory writes after a successful synthetic local delivery and verifies the delivered SHA and recovery receipt. The managed-path fixtures cover canonical aliases and standalone backups.
- Run the complete gate with bash scripts/validate.sh and set KUJO_BIN to the selected executable. The trust and recovery expectations are described in [contracts](../contracts.md).
