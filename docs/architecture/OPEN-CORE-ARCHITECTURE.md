# Open core architecture

**Status: proposed.** This document records a boundary for future work; it does not relicense existing material or establish a commercial license.

## Repository responsibilities

| Public BuildScope (MIT) | Private BuildScope-Premium (proposed) |
|---|---|
| Builder Kit, public contracts, common analytics engine and storage | Commercial strategy and private product specifications |
| Standard collectors, community adapters, CLI and Community UI | Potential commercial modules and specialized adapters |
| Synthetic tests/fixtures, public docs and Community distribution | Potential packaging and licensing work, subject to owner decisions |

Community must run independently. Premium may consume released Community interfaces; Community must never depend on Premium. No production cross-repository dependency should be added until the migrated implementation and public contracts are reviewed.

## Boundary rules

Keep metric semantics, schemas, provenance, privacy, data integrity, migration mechanisms, diagnostics, export and correction in the public common foundation. Commercial value may come from separately distributed specialized modules, advanced workflows, integrations, support or reporting, if those boundaries prove maintainable. Do not remove Builder Kit metrics or retroactively narrow MIT rights to manufacture a paid boundary.

The Builder Kit is generic and remains usable without BuildScope. Public contracts should be versioned and documented; implementation internals are not automatically extension APIs.

## Consumption and compatibility

Prefer a versioned package or SDK generated from public contracts once a stable implementation exists. Until then, use reviewed source snapshots for experiments only; avoid submodules, copied core code and implicit path dependencies. Premium declares the Community contract range it supports. A Community breaking change requires an explicit Premium compatibility review, but cannot be blocked by private code.

## Risks and controls

- Drift or duplicated core: publish one implementation and test extensions against its released contract.
- Accidental disclosure: inspect staged paths and commit contents; keep commercial strategy outside this repository.
- Dependency/license conflict: inventory transitive licenses before packaging.
- Community erosion: preserve the shared reliability guarantees and review feature boundaries with evidence.

See the [extension proposal](PLUGIN-ARCHITECTURE.md) for the trust boundary. Commercial segmentation and pricing remain unapproved and belong in the private repository.
