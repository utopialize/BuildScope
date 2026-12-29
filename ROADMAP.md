# BuildScope — Roadmap

This roadmap describes proposed sequence, not implementation status. The Builder Kit catalog is not a claim that a capability exists.

## S00.2 — Product foundation and repository boundaries

Document the product direction, Community guarantees, public/private boundary, migration gates and release evidence. Commercial details remain private and unapproved.

## S01 — Capitalization and migration

After Vermillion-GDAT provides its readiness and audit evidence: review licenses, genericity, contracts, schemas, tests and privacy; integrate a small validated slice without real user data; preserve regression coverage.

## S02 — Multi-profile validation

Validate supported formats and attribution against multiple distinct technology profiles. Publish coverage and unsupported capabilities from evidence.

## S03 — Runtime and desktop decision

Evaluate the actual migrated engine, CLI reuse, desktop shell, IPC/process lifecycle, storage ownership, offline behavior and platform packaging. A prototype informs the decision but does not establish support.

## S04 — Community onboarding and distribution

Build an installable workflow only after runtime and data migration are proven. Document installation, upgrades, backup, restore and removal.

## S05 — Community release and Builder Kit refinement

Release only after the [acceptance gates](docs/development/RELEASE-ACCEPTANCE.md) pass. Update Builder Kit from implementation evidence while keeping it generic.

## Later, owner-approved work

Specialized extensions, commercial editions, public website and collaboration follow user validation and separate decisions. Pricing, licensing and release dates are not set.

## Dependencies

S01 gates S02 and the runtime decision. S02 and S03 gate dependable packaging in S04. S04 plus release evidence gate S05. Commercial or collaborative work is not a prerequisite for Community.
