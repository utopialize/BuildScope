# Migration protocol

**Current state:** the Vermillion-GDAT implementation has not been received or audited in this repository. This protocol authorizes no access, transfer or modification of that repository.

## Intake gates

Before copying code, inspect the supplied readiness and audit documents: `CAPITALIZATION-READY.md`, `BUILDSCOPE-MIGRATION-PLAN.md`, `GENERALIZATION-AUDIT.md`, `DATA-VALIDATION.md`, `STARTER-KIT-READINESS.md`, `RUNTIME-DISTRIBUTION-AUDIT.md`, `OPEN-CORE-ARCHITECTURE-AUDIT.md` and `BUILDER-KIT-FEEDBACK.md`.

For each candidate component record: owner/source, purpose, public/private classification, genericity evidence, dependencies and licenses, contract/schema compatibility, tests, known limitations and migration recommendation. Do not infer availability or readiness from a document title.

## Migration order

1. Review repository and Git history, dependency/license inventory, generated files and secret exposure.
2. Compare data contracts and SQLite schema; plan reversible, tested migrations and preserve annotations/history semantics.
3. Generalize project-specific paths, names and assumptions. Keep real user data, raw agent logs, personal configuration and databases out of BuildScope.
4. Bring synthetic fixtures and relevant regression tests with their provenance; validate deduplication, unknown/null states, attribution and failure recovery.
5. Integrate a small vertical slice behind public interfaces, then validate at least two distinct technology profiles.
6. Review UI behavior and visual consistency against existing dashboard specs; document unsupported formats and unverified capabilities.
7. Inspect staged files and commit history for secrets/private material before each commit; record evidence and remaining gaps.

No migration gate passes on documentation alone. Owner approval is required for ambiguous public/private classification or incompatible data loss.
