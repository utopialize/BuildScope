# Extension architecture proposal

**Status: exploratory; no plugin runtime is approved or implemented.** Start with in-process, first-party adapters behind stable interfaces. Add third-party execution only when there is a concrete use case and a reviewed security model.

## Initial contract surface

An extension proposal should identify a stable ID and version, supported host/API range, capabilities, dependencies, configuration schema, permissions, lifecycle hooks, emitted metric/data schemas, diagnostics, migration needs and tests. Discovery and activation must be explicit; disabling an extension must leave user data readable and exportable.

Separate built-in adapters, community extensions, commercial extensions and third-party extensions in metadata and distribution. The category alone is not a trust signal.

## Data and execution rules

Extensions receive only declared inputs and capabilities. They must not receive unrestricted project roots or database access by default. Collection remains read-only against analyzed projects. Validate and version outputs before storage; include source, method, coverage and errors. Treat source files and logs as untrusted data. Do not load remote code or require network access during normal operation.

A first release should favor a narrow process/API boundary and declarative manifests. Any executable third-party extension needs explicit user consent, least privilege, resource limits, clear provenance and a removal path. Sandboxing feasibility is unresolved; do not claim isolation until demonstrated on supported platforms.

## Deferred decisions

Manifest format, process isolation, permissions enforcement, dependency resolution, signing, marketplace and compatibility policy require a real extension use case and runtime prototype. They are intentionally not specified in detail yet.
