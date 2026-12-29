---
name: fresh-eyes-loop
description: >-
  Run a fast, local-first iterative fresh-eyes review, fix, and E2E verification loop
  until zero P0 and P1 findings remain. Activate whenever the user asks for a
  "fresh eyes review loop", "review, fix, repeat", "iterate until 0 P0/P1", or
  multi-round hardening before merging or deploying.
---

# Fast Local-First Fresh-Eyes Review Loop

Optimize wall-clock convergence (~5 min/round instead of ~45 min/round) without
sacrificing final rigor by separating **fast local convergence rounds** from the
**single final full-surface & live-staging gate**.

## Core Guardrails

1. **Iterate locally on ONE branch until converged.**
   - Do **not** open a PR, wait for remote CI, merge, or trigger remote staging deploys
     on intermediate rounds (`Rounds 1..N-1`).
   - Record each round as a clean local commit on a single topic branch (or isolated
     worktree when another session owns the main working tree).
   - Push **one** PR → run full CI → merge → deploy → live E2E **only once**, after the
     local loop hits `0 P0 / 0 P1`.

2. **Strict P0/P1-only discipline during convergence.**
   - Fix **only P0 and P1** findings (plus failing E2E/regression tests) inside the loop.
   - Log P2/P3 observations in a deferred list; never bundle P2/P3 refactors into a P0/P1
     fix round (large diffs create new regressions and prolong the loop).

3. **Diff-scoped re-reviews on intermediate rounds; full-surface audit at entry and exit.**
   - **Round 1 (Baseline):** Run clean-context multi-angle reviewers (Security, Correctness,
     Performance, Architecture/Ops) across the full target surface + full local E2E.
   - **Intermediate Rounds (`2..N-1`):** Scope fresh reviewers strictly to the latest
     round's `git diff`, touched call graphs, and invariants (~2–3 min instead of ~15 min).
   - **Final Gate Round (once diff-scoped hits `0 P0 / 0 P1`):** Run one clean-context
     full-surface multi-angle audit across the accumulated branch diff + full E2E to prove
     global `0 P0 / 0 P1` before pushing.

4. **Fast local verification during rounds; heavy gates once before push.**
   - **Keep build caches warm:** Never wipe incremental build caches (`go clean -cache`,
     Vite/Nuxt `.output`, Cargo `target/`, etc.) between rounds; prune only when cache size
     or host free disk crosses a safety floor (e.g., `< 45 GiB` free on hosts running
     Docker CI runners).
   - **Targeted tests first:** Run race/unit/integration tests only on modified packages
     during intermediate rounds (`~10–30s`). Run cross-package coverage gates (e.g.,
     `-coverpkg=./...`), linters, vulnerability scans, and static builds **once** right
     before pushing the converged PR.
   - **Local parallel E2E:** Start the locally built backend and reuse any existing
     frontend build whenever frontend files did not change; run Playwright in parallel
     (`--workers=4`) against localhost (`~20–30s`). Reserve remote staging E2E for the
     final post-deploy verification gate.

5. **Balanced parallel fix workers.**
   - Partition fixes into evenly sized, strictly file-disjoint workers (never assign one
     mega-worker 5× the work of siblings).
   - Require every worker to run its own package tests + lint + coverage check before
     reporting done so coverage/lint dips are caught in parallel rather than serially.

## Loop Procedure

1. **Setup:** Create one topic branch (or isolated worktree). Confirm local services
   (DB, Redis/Valkey, local build) are healthy.
2. **Round 1:** Run full multi-angle fresh-eyes review + local parallel E2E. Triage
   findings into `P0/P1` (fix now) vs. `P2/P3` (defer).
3. **Fix Round `k` (while `P0 + P1 > 0`):**
   - Dispatch balanced, file-disjoint fix workers for **P0/P1 only** with regression tests.
   - Run targeted tests on modified packages + local parallel E2E (reusing frontend build
     if unchanged).
   - Commit locally as `fix: round k P0/P1 findings`.
   - Run **diff-scoped** fresh-eyes re-review on round `k`'s diff and touched invariants.
4. **Final Convergence Gate (when diff-scoped review reports `0 P0 / 0 P1`):**
   - Run one clean-context **full-surface** multi-angle review + full local verification
     suite (linters, security/vuln scanners, full test suite, coverage gate, release build).
   - If any P0/P1 surfaces, return to Step 3.
5. **Single Delivery & Live Verification:**
   - Push the single converged branch, open one PR, verify CI green, merge to staging (per
     repo delivery contract), wait for terminal deploy, and run the final live-staging E2E
     suite once.
   - Report the round-by-round convergence summary and the deferred P2/P3 list.
