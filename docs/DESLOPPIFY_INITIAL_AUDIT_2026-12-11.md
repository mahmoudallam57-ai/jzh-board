# JZH Board — Desloppify Initial Mechanical Audit

**Date:** 2026-12-11  
**Branch:** `chore/add-desloppify-audit-2026-12-11`  
**Scope:** Read-only scan of the JZH Board repository  
**Tool:** Desloppify 1.0, Python 3.11, CI profile  
**Run:** https://github.com/mahmoudallam57-ai/jzh-board/actions/runs/48728026725

## 1. Execution evidence

- Desloppify and its declared `[full]` dependencies installed successfully in the ephemeral GitHub Actions runner.
- The CI-profile scan completed successfully.
- JSON status and plan artifacts were uploaded.
- No source files were modified by the scanner; no autofix command was run.
- No LLM review, paid AI API, Supabase access, database migration, or production operation was invoked.
- GitHub Actions runner is temporary; this does not install Desloppify on the owner's Windows device.

## 2. First-scan results

| Measure | Result |
|---|---:|
| Overall / strict score | 19.7 / 100 |
| Objective score | 78.7 / 100 |
| Verified strict score | 78.7 / 100 |
| Mechanical findings | 25 |
| Open findings | 25 |
| Resolved / auto-resolved | 0 |
| Security dimension | 100% |
| File health | 95% |
| Code quality | 53.3% |
| Test health | 74.3% |

The low overall/strict score is not a clean quality verdict: the first CI scan leaves 20 subjective dimensions unassessed, which the tool currently scores as zero. No subjective LLM review was run, consistent with the free/local-only policy. Use the objective score and individual verified findings for this first pass, not the headline strict score.

Mechanical finding breakdown from the scanner:
- 14 orphaned/coupling findings.
- 5 test-coverage findings.
- 3 empty-catch findings.
- 3 structural findings.

The tool reports a clean security detector result for the 14 files it scanned. This is a scoped static scan, not a security certification or a replacement for the earlier security review.

## 3. Critical interpretation: do not delete the reported orphan files

The scan marks these as zero-importer candidates:

- `api/s/[action].js`
- `api/t/[action].js`
- `lib/csv.js`
- `lib/deps.js`
- `lib/http.js`
- `lib/merge-progress.js`
- `lib/merge.js`
- `lib/normalize.js`
- `lib/pin.js`
- `lib/session.js`
- `lib/store-supabase.js`
- `lib/student-session.js`
- `lib/teacher-auth.js`
- `lib/throttle.js`

This list is not a deletion list. The project uses Vercel file-based serverless API entry points: `api/s/[action].js` and `api/t/[action].js` are framework-discovered endpoints and should not be expected to have ordinary source importers. They in turn import shared modules such as `lib/deps.js`, `lib/http.js`, `lib/normalize.js`, `lib/pin.js`, `lib/session.js`, `lib/student-session.js`, `lib/teacher-auth.js`, and `lib/throttle.js`. `lib/deps.js` imports `lib/store-supabase.js` and `lib/teacher-auth.js`. The scan's zero-importer label therefore has known false positives caused by framework entry points / dependency graph discovery. Confirm every candidate against framework routing and runtime references before considering removal.

The `reference/v27.html` file is also intentionally preserved as a reference artifact and has an integrity test. Public images are runtime assets, not dead files merely because JavaScript import analysis cannot see them.

## 4. Test-coverage candidates

The plan flags:
- `lib/csv.js`
- `lib/deps.js`
- `lib/http.js`
- `lib/student-session.js`
- `lib/teacher-auth.js`

Treat these as missing or unrecognized direct module tests, not proof the modules are unused. Add targeted unit tests using injected dependencies and request/response harnesses; do not connect to a live Supabase project for tests.

Existing tests already exercise some shared primitives and API flows, but coverage needs module-by-module verification. The scan's summary mentions 118 production files while its plan header reports 26 files / 2,852 LOC; this discrepancy should be investigated before using coverage ratios as a gate.

## 5. Other findings requiring manual inspection

- Three empty `catch` blocks: inspect each context; empty catches can intentionally suppress optional browser capabilities, but may also hide errors. Replace only with deliberate handling/logging or a documented intentional suppression.
- Three structural issues: inspect their exact detector payload and source locations before changing architecture.
- ESLint detector coverage was reduced: CI log reports ESLint tooling unavailable (`tool_failed_no_output`). The repository `package.json` currently declares only `@supabase/supabase-js` as a dependency and has a Node test script; it does not declare ESLint. Do not infer lint cleanliness from this run. Either configure a free reproducible lint tool deliberately or disable the ESLint detector with a documented reason; do not silently ignore the warning.

## 6. Prioritized remediation plan

1. **P1 — Repair scan fidelity:** understand the orphan false positives for Vercel API entrypoints and their dependency graph; verify the 118-vs-26 file count discrepancy; fix or explicitly document missing ESLint coverage.
2. **P1 — Add focused tests:** `lib/http.js`, `lib/deps.js`, `lib/student-session.js`, `lib/teacher-auth.js`, and `lib/csv.js`. Keep all tests offline with injected stores/auth and no production secrets.
3. **P2 — Inspect empty catches:** identify the three exact locations from detector output and make each intentional or observable.
4. **P2 — Inspect structural findings:** obtain exact source locations and verify the proposed refactor improves clarity without changing API behavior.
5. **P3 — Re-run scan and compare:** compare objective score and issue inventory after each reviewed change.

## 7. Cleanup decision

**No file is approved for deletion by this scan.** The 14 orphan candidates include known framework entrypoints and imported runtime dependencies. Deletion requires a separate evidence-based review of static imports, framework routing, dynamic references, runtime assets, deployment configuration, tests, and external consumers.

No code cleanup, source rewrite, migration, or merge is included in this audit. This document records findings and safe next steps only.
