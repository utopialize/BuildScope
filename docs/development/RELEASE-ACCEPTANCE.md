# Release acceptance

Use this checklist for future Community artifacts. A specification or prototype is not a releasable implementation.

| Area | Required evidence | Status |
|---|---|---|
| Product | Supported workflows and limits match implemented behavior | Not tested |
| Analytics | Values traced to source/method/unit/period/coverage; unknown is not zero; repeat collection is idempotent | Not tested |
| Data | Schema migrations, backup/restore and export preserve user data and annotations | Not tested |
| Privacy | Read-only project access; no raw private transcripts, secrets or personal fixture data in UI, logs or package | Not tested |
| Runtime | Offline operation; errors, cancellation, process exit and SQLite ownership verified | Not tested |
| UX | Keyboard, responsive behavior, accessibility and empty/partial/stale/error states checked | Not tested |
| Platforms | Each claimed OS/build has reproducible packaging and installation evidence | Not tested |
| Supply chain | Dependency licenses, package contents, checksums and release provenance reviewed | Not tested |

For each row, record PASS, PARTIAL, FAIL or NOT TESTED with a link or command and a concise limitation. A critical failure in data truth, privacy, data preservation or launch blocks release. Do not fill statuses without running the relevant checks.
