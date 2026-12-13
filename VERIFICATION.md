# Standalone Lean verification

The proof, dependency lock and audit declarations are identical in the two runs below. Both jobs start from an independent GitHub checkout on Ubuntu with Lean 4.36.0 and use `lake exe cache get` for the locked Mathlib dependencies. No project build cache is restored. Lake builds the 89 modules under `Conjectures/` from source.

## First build and transcript

[Run 49109817105](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/actions/runs/49109817105/job/151066737362) at [c453de0](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/commit/c453de049ac35e1aa08d745cdfb3d53e6e427653), 2026-12-13 UTC.

| Command | Result |
| --- | --- |
| `lake exe cache get` | Exit 0 |
| `lake build` | Exit 0 at 12:42:16 UTC, 18,428 Lake jobs including dependencies |
| `lake env lean Audit.lean` | Exit 0 at 12:42:19 UTC. [Transcript](audit.txt) extracted from the log with runner timestamps and job prefixes removed. |
| Single-line text comparison | Exit 1. Lean printed the final list across three lines, so the literal one-line pattern counted only two matches. |

The first workflow therefore has a failed status. The replacement check extracts each named declaration and compares the complete set of axioms across line breaks. It passed when replayed against the saved transcript.

## Repeat build

[Run 49110988340](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/actions/runs/49110988340) at [8345b8c](https://github.com/OurGoldbachProofs/gaussian-five-prime-squares/commit/8345b8ce6b94b0ce211436d2855f3bb0d9d8b605) passed on 2026-12-13 at 12:52:17 UTC. Lean 4.36.0 (611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9, x86_64-unknown-linux-gnu) compiled all project modules. The Mathlib cache command, lake build, lake env lean Audit.lean and the [multiline check](.github/workflows/lean.yml) all exited 0. The three reports agree with the saved transcript.

## Reproducing the audit

Run the commands in the [README](README.md) from a fresh checkout. Compare the types as well as the axiom lists. The theorem is universally quantified over Gaussian integers. It does not require distinct primes, primarity, an angular condition or a norm cutoff. The proof of necessity uses parity alone. The proof of sufficiency supplies its own analytic inputs.

The Windows build attempt encountered Mathlib file-read errors during concurrent imports and did not complete. The evidence above comes from the independent Linux build.
