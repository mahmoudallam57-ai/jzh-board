# JZH Board — Desloppify Initial Mechanical Audit

**Date:** 2026-12-11  
**Branch:** `chore/add-desloppify-audit-2026-12-11`  
**Scope:** Read-only scan of the JZH Board repository  
**Tool:** Desloppify 1.0, Python 3.11, CI profile  
**Successful run:** https://github.com/mahmoudallam57-ai/jzh-board/actions/runs/48733716731

## 1. Execution evidence

- Desloppify and its `[full]` dependencies installed successfully in the ephemeral GitHub Actions runner.
- The CI-profile scan completed successfully on the latest workflow revision.
- The workflow exports JSON status, detector-specific issue reports, and the Markdown plan as a GitHub Actions artifact.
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

The scanner's 25 mechanical findings break down as:
- 14 orphaned-file candidates.
- 5 test-coverage candidates.
- 3 structural candidates.
- 3 empty-catch AST findings (the initial summary reports these; the current supported detector-specific exports do not expose a standalone `empty_catch` query).

The tool reports a clean security detector result for the 14-file security scan scope. This is not a security certification or a replacement for the earlier code-level security review.

## 3. Critical interpretation: do not delete the reported orphan files

The scanner marks these as zero-importer candidates:

- `lib/store-supabase.js`
- `api/t/[action].js`
- `lib/merge.js`
- `api/s/[action].js`
- `lib/http.js`
- `lib/student-session.js`
- `lib/session.js`
- `lib/deps.js`
- `lib/pin.js`
- `lib/teacher-auth.js`
- `lib/normalize.js`
- `lib/throttle.js`
- `lib/merge-progress.js`
- `lib/csv.js`

**Static false positives verified against the repository:**
- `api/s/[action].js` and `api/t/[action].js` are Vercel file-system API entry points, not ordinary imported modules.
- The student route imports `lib/deps.js`, `lib/http.js`, `lib/normalize.js`, `lib/pin.js`, `lib/session.js`, `lib/throttle.js`, and `lib/student-session.js`.
- The teacher route imports `lib/deps.js`, `lib/http.js`, `lib/normalize.js`, `lib/pin.js`, `lib/throttle.js`, and `lib/csv.js`.
- `lib/deps.js` imports `lib/store-supabase.js` and `lib/teacher-auth.js`.
- `lib/student-session.js` imports `lib/http.js` and `lib/session.js`.
- `lib/pin.js` imports `lib/normalize.js`.
- `lib/store-supabase.js` imports `lib/merge-progress.js`, which imports `lib/merge.js`.
- `tests/unit/store-supabase.test.js` directly imports `lib/store-supabase.js`.

The orphan detector does not appear to account correctly for the Vercel entry-point model and some test/import edges. Its 14 results are **not a valid deletion candidate list**. Do not delete any of these files based on this scan.

The `reference/v27.html` file is intentionally preserved as a reference artifact and has an integrity test. Public images are runtime assets, not dead files merely because import analysis cannot see them.

## 4. Test-coverage candidates

The tool reports five candidates:
- `lib/student-session.js`
- `lib/deps.js`
- `lib/teacher-auth.js`
- `lib/http.js`
- `lib/csv.js`

Interpretation:
- `student-session.js` and `http.js` are exercised through the student API integration tests, but the detector may not follow framework-discovered route entrypoints.
- `deps.js` is used by both API routes; tests inject `globalThis.__JZH_DEPS__`, so the real production dependency-construction branch is not directly covered.
- `teacher-auth.js` is wired by `deps.js`, but teacher route tests inject a fake auth provider. Add direct isolated tests for the real adapter without network access.
- `csv.js` is used by the teacher export endpoint; add focused CSV escaping/formula-injection tests or verify the existing route export assertions cover it adequately.

Recommended test additions: direct unit tests for dependency construction, HTTP edge cases, teacher-auth adapter behavior, and CSV escaping; preserve API integration coverage. All tests must remain offline with injected stores/auth and no production secrets.

The scan's summary mentions 118 production files while its plan header reports 26 files / 2,852 LOC. This discrepancy should be investigated before using coverage ratios as a gate.

## 5. Structural and empty-catch findings

The structural export identifies:
- `lib/store-supabase.js` — 323 LOC; complexity score 644; longest function 288 LOC; cyclomatic complexity 25.
- `tests/unit/store.contract.js` — 297 LOC; complexity score 633; longest function 291 LOC.
- `tests/helpers/store-memory.js` — 172 LOC; complexity score 292; longest function 166 LOC; cyclomatic complexity 32.

The strongest refactoring candidate is the large `mergeStudents` method in `lib/store-supabase.js`, but this is also the previously identified non-atomic multi-step operation. Do not refactor it in a way that preserves a false sense of atomicity; any future atomicity improvement needs a separate database/RPC design review and must not run migrations without approval. Test helper/contract complexity can be addressed by extracting reusable test setup/assertions while preserving behavior.

The initial scan reported three empty-catch AST smells. A preliminary source inspection found deliberate best-effort catches in the single-file browser application and test cleanup helpers. The exact three scanner records were not exposed by the current CI query interface, so do not rewrite catch blocks speculatively. A targeted follow-up must identify exact locations and decide whether each failure should be surfaced, logged, or intentionally ignored.

## 6. Tooling coverage warning

The scan log reports reduced ESLint coverage: ESLint tooling was unavailable (`tool_failed_no_output`). The repository's `package.json` declares only `@supabase/supabase-js` as a dependency and has a Node test script; it does not declare ESLint. Therefore, this run does not establish lint cleanliness. Decide separately whether to add a free reproducible lint configuration or document the detector as unavailable.

## 7. Prioritized remediation plan

1. **P1 — Improve scan fidelity:** document Vercel file-based entrypoints and dynamic imports; investigate the 118-vs-26 file-count discrepancy; address missing ESLint coverage.
2. **P1 — Add focused tests:** direct coverage for the real dependency factory, teacher-auth adapter, HTTP edge cases, and CSV output. Preserve existing API integration tests.
3. **P2 — Inspect empty catches:** obtain exact scanner evidence before modifying any catch behavior.
4. **P2 — Review structural complexity:** split test helpers where useful; separately design a safe atomic merge operation before touching database behavior.
5. **P3 — Re-run scan and compare:** compare objective score and exact issue inventory after reviewed changes.


## 9. Additional public-image reference sweep

A separate exact-filename sweep compared the 45 files under `public/img/` with:
- the complete current `public/index.html` (including its embedded CSS/JavaScript);
- `reference/v27.html`;
- `docs/RUNBOOK.md`.

33 image filenames were found in the current page. The following 12 were not found by exact filename in those checked repository documents:

- `anatomy.jpg`
- `coast-aerial.jpg`
- `details.jpg`
- `door.jpg`
- `houses.jpg`
- `palm.jpg`
- `past-present.jpg`
- `patterns.jpg`
- `senses.jpg`
- `tower-draw.jpg`
- `vent-star.jpg`
- `village-sunset.jpg`

These are **unreferenced-asset candidates, not confirmed dead files**. This check does not establish whether external links, content-management processes, manual URLs, future learning content, or deployment conventions rely on them. Keep them in place until a maintainer confirms they are not externally consumed and approves removal. Do not delete or rename these assets as part of this audit.


## 11. Offline unit-test CI result — pre-existing missing media asset

A read-only/offline unit-test job was added to the same draft PR with both Supabase environment variables explicitly blank, so the live Supabase contract tests are skipped and CI cannot use production credentials.

The test run executed 91 tests:
- 78 passed.
- 12 skipped (including the Supabase live contract suite).
- 1 failed.

The sole failure is an existing asset-integrity assertion in `tests/unit/assets.test.js`:

- The HTML page references `video.mp4` at `public/index.html` in its video element.
- The test expects `public/video.mp4` to exist and exceed 1 MB.
- The repository's current tracked file tree does not contain `public/video.mp4`.
- A repository code search also did not find a tracked copy.

This is a verified missing runtime asset, not a dead-file cleanup candidate. The page's video player will not be able to load the intended local file from the current repository tree. Do not weaken or delete the integrity test to make CI green. Do not substitute an unrelated/generated video. Restore the original approved video asset (or explicitly approve a new source/URL and corresponding code/test change) before considering this issue resolved.

**CI status:** the Desloppify scan job succeeds; the new offline unit-test job correctly exposes this pre-existing missing asset and currently fails. No database connection was made, and no source/media file was changed.

## 12. Cleanup decision

**No file is approved for deletion by this scan.** All 14 orphan candidates have known runtime/import references or are framework entry points. The correct cleanup work here is test strengthening, improving scan fidelity, and carefully reviewed refactoring—not file deletion.

No code cleanup, source rewrite, migration, or merge is included in this audit. This document records findings and safe next steps only.
