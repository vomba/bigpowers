---
bug_id: BUG-2027-01-01-upstream-compliance-heuristics
status: open
severity: low
scope: compliance self-audit (upstream main)
title: "Five upstream audit heuristics fail on main, pinning compliance at the 94% threshold"
files_changed: ""
approach: "Log only — owner decision 2027-01-01 (fix-or-log 'log' branch); the offending code is upstream's, fixing it here would diverge the fork"
risk_level: low
commit_message: "docs(bugs): log five upstream compliance heuristic failures on main"
---

# BUG-2027-01-01-upstream-compliance-heuristics

## Problem

**Actual:** Preflight on fork main @ c810bee6 (upstream v2.104.2) on 2027-01-01 runs the compliance self-audit at 93 PASS / 5 FAIL = 94% — exactly the 94% threshold, with the gate's own "thin margin" warning. One more heuristic failure flips the gate red. The five failures, with evidence in `specs/verifications/reports/audit-akita-20270101-*.md` and `audit-cleancode-20270101-*.md`:

1. **akita — grep-unique public symbols:** duplicate helper function names across test scripts (`ok`, `bad`, `block`, `build`, `check`, `classify`, `find_judge`, `new_repo`, `omp`, `payload`, `run`, `usage`).
2. **akita — file size < 300 lines:** `hooks/pre-tool-use.sh`, `scripts/test-merge-pr.sh`, `scripts/lib/golden-suite-gates.sh` exceed the cap and are not in `docs/references/file-size-exceptions.md`.
3. **cleancode — N1/N4 intention-revealing names:** the filename `specs/bugs/BUG-2026-12-21-omp-guard-handler-throws.md` (and its `.okf.md` twin) is flagged as ambiguous.
4. **cleancode — G28 encapsulated boolean logic:** complex boolean chains in `scripts/test-land-branch-risk.sh`, `scripts/lib/git-argv.js`, `scripts/check-host-mcp.sh`, `scripts/merge-pr.sh`, `scripts/lib/deploy-gate.js`.
5. **cleancode — G9/F4 dead code:** potentially unused functions in `scripts/lib/install-targets-a.sh` (`uninstall_claude`, `install_cursor`, `uninstall_cursor`).

**Expected:** compliance comfortably above the 94% threshold on a clean main.

**Source:** owner-directed preflight before the e99 Vibe-integration epic, 2027-01-01. Upstream's own scheduled CI ("Test Build Release", run 53125764769) also failed the same day, so upstream main is red on its own gates — these heuristics are not fork-local regressions.

**Security impact:** none direct. The risk is process-level: a thin compliance margin means the next unrelated heuristic failure blocks all forward work (always-green doctrine).

## Acceptance Criteria

- [x] Each of the five failures has reproducible evidence in the saved audit reports
- [x] Owner informed and decision recorded (log, not fix, on this fork)
- [ ] Resume condition: fix upstream (PR to danielvm-git/bigpowers) or add documented exceptions (e.g. file-size-exceptions.md entries, helper-name allowlist) — owner decision

## Fix

None on this fork — logged per the fix-or-log doctrine's "log" branch with owner approval on 2027-01-01. Related, fixed separately on branch `fix-js-yaml-advisory`: the js-yaml GHSA-2xrw-5p2q-h55j production advisory (commit 3d59f185), which was the sixth compliance failure and is environmental to any checkout of the same lockfile.
