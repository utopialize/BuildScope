# Product vision

**BuildScope — Understand how you build.**

BuildScope is intended to help individuals and small development teams understand how their projects change over time: what was produced, which sources support the measurements, and where the evidence is incomplete. Game development is an early specialization, not a product boundary.

## Users and jobs

- Independent developers and engineers: review project activity, files and history from local sources.
- Developers using AI agents: inspect sessions and usage where supported logs provide reliable evidence.
- Game developers, technical artists and small studios: combine engineering history with available engine, asset and quality data.
- Teams: a possible later audience; collaboration is outside the initial product scope.

Users need a durable local history, a way to check how a number was derived, and clear handling of unavailable or partial data. BuildScope must not infer productivity or human effort from activity proxies.

## Product principles

- Local-first and privacy by design; Community requires no account or cloud service.
- Normal operation and analytics refresh do not require AI or network access.
- Project, language, engine and agent independence; adapters declare their actual coverage.
- Durable history, stable identity, provenance, deduplication and correction paths.
- Unknown is distinct from zero. Estimates and reconstructions are labeled.
- Read analyzed projects without modifying them.
- Use modular, replaceable components and transparent methods.
- Keep Community useful, reliable and visually complete; do not impose artificial data caps.

## Product direction

Near term: receive and generalize the reference implementation, preserve its tests and validate multiple technology profiles. Next: establish a dependable local workflow and desktop distribution. Later: consider specialized analytics, extensions and collaborative capabilities only after user evidence and architecture validation.

BuildScope is not initially a hosted analytics service, a project tracker, an AI agent, a productivity score, or a guarantee that every listed metric can be collected. The Builder Kit remains independently usable and is the specification source for metric definitions and data semantics.
