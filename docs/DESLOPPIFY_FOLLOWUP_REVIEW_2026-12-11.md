# Desloppify Follow-up Review — JZH Board

**Date:** 2026-12-11  
**Branch:** `chore/add-desloppify-audit-2026-12-11`  
**Related PR:** #1  
**Scope:** Read-only source verification after the initial mechanical scan

## 1. Confirmed issue: malformed cookie percent-encoding

### Evidence
- `lib/http.js` — `parseCookies(req)` calls `decodeURIComponent(part.slice(i + 1).trim())` without handling malformed percent-encoding.
- `lib/student-session.js` — `requireStudent(req, deps)` calls `parseCookies(req)` before session verification.
- `api/s/[action].js` — the handler catches unexpected exceptions and routes them through `sendError`, which returns HTTP 500 for a generic `URIError`.

A request carrying a malformed cookie value (for example, an invalid percent escape) can therefore produce a server error instead of being treated as an invalid/missing session. This is a robustness and error-classification defect, not evidence of authentication bypass.

### Recommended implementation for Claude
1. Make cookie parsing fail safely per cookie value; malformed values should be ignored or represented as invalid, never allowed to throw out of the parser.
2. Ensure a malformed `jzh_s` cookie results in the normal unauthenticated response (401) for protected student routes.
3. Add unit tests for malformed percent escapes, valid encoded values, empty values, and multiple cookies.
4. Keep cookie names and existing valid session semantics unchanged.
5. Run the full offline unit suite with Supabase environment variables blank.

Do not weaken the session signature, expiry, cookie flags, or existing auth tests.

## 2. Existing CSV protections are already covered

- `lib/csv.js` implements quoting, CRLF rows, UTF-8 BOM, and a leading quote for spreadsheet-formula prefixes.
- `tests/unit/teacher-api.test.js` already verifies BOM, quote escaping, and formula neutralization through the export route.

The Desloppify CSV coverage finding is therefore at least partly a detector false positive. A separate direct unit test for `toCsv` could improve isolation, but is not a blocker and should not duplicate existing assertions without a clear benefit.

## 3. Teacher-auth adapter coverage gap

- `lib/teacher-auth.js` creates a Supabase client internally.
- Current teacher API tests inject a fake `teacherAuth` implementation through the test harness.
- The real adapter's mapping of Supabase responses to the app's token/email contract is not directly tested.

Recommended: introduce a narrow injectable client factory (defaulting to `createClient`) or an equivalent seam, then test successful sign-in, failed sign-in, missing session, token verification, and missing email without network access. Do not introduce live credentials into tests.

## 4. Dependency factory coverage gap

- `lib/deps.js` imports the real Supabase store and teacher-auth adapters.
- Current tests inject `globalThis.__JZH_DEPS__`, bypassing the production dependency-construction branch.

Recommended: test missing required environment variables and the minimum session-secret length. If testing successful construction requires a seam, inject factories rather than connecting to Supabase. Ensure global state and cached dependencies are reset between tests.

## 5. Missing video asset remains an unresolved repository defect

The offline integrity test `tests/unit/assets.test.js` explicitly requires `public/video.mp4` to exist and exceed 1 MB. The current tracked tree lacks that asset while `public/index.html` references it.

Decision:
- Keep the integrity test.
- Do not fabricate a replacement or silently remove the video reference.
- Restore the original approved asset, or obtain explicit approval for a replacement and update the source/test together.

## 6. Cleanup disposition

No source or media file is approved for deletion based on the current scan:
- The 14 orphan candidates include Vercel file-system route entrypoints and imported runtime modules.
- The 12 image candidates were only unmatched by exact filename in a limited set of files; external/manual references were not excluded.
- CSV behavior is already exercised by the teacher API test.
- No production files, database objects, migrations, or deployment settings were changed during this follow-up.

## 7. Priority order

1. **P1:** Fix malformed cookie parsing and add offline regression tests.
2. **P1:** Restore or formally replace the missing approved video asset.
3. **P2:** Add isolated tests for the teacher-auth adapter and dependency factory.
4. **P2:** Re-run unit tests and Desloppify; compare exact issue inventory and objective score.
5. **P3:** Reassess unreferenced images only after confirming external/manual consumption.

**Execution boundary:** This is a review/handoff document. It does not apply the code fixes, delete files, run migrations, access a live Supabase project, or use paid AI services.
