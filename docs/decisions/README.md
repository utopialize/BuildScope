# Architecture decision register

Statuses: Accepted, Proposed, Requires owner approval, Deferred, Blocked, Rejected, Superseded. Recommendations are not owner decisions.

| ID | Decision | Status | Recommendation / next evidence |
|---|---|---|---|
| ADR-001 | Keep the common analytics foundation and public contracts in BuildScope Community | Proposed | Protects independent Community operation; confirm after migration and boundary audit. |
| ADR-002 | Do not create a production dependency on Premium yet | Proposed | Wait for migrated implementation and stable public interfaces. |
| ADR-003 | Keep Builder Kit generic and independently usable | Proposed | Preserve current metric catalog; review after implementation feedback. |
| ADR-004 | Defer desktop framework and transport choice | Deferred | Compare against the actual migrated engine with a synthetic runtime prototype. |
| ADR-005 | Start with first-party adapter interfaces; defer third-party executable plugins | Proposed | Revisit with a concrete extension use case and demonstrated security boundary. |
| ADR-006 | Treat product editions and extension bundles as unvalidated hypotheses | Requires owner approval | Decide only after user evidence and commercial review in the private repository. |
| ADR-007 | Preserve MIT licensing for already published material | Accepted | No retroactive rights change is proposed. |

Detailed commercial decisions belong in the private repository. This register does not authorize implementation, licensing changes or publication.
