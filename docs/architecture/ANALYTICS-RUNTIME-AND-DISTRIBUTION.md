# Analytics runtime and distribution

**Status: options under evaluation.** The Builder Kit's Python/SQLite/local web direction is a starting point, not a final BuildScope desktop decision.

## Candidate shape

Keep the analytical engine and CLI independently runnable. The desktop shell should own lifecycle and user-facing settings; the engine owns collection, normalization and storage; adapters own source-specific reads; the UI consumes versioned structured results. SQLite should have a clearly designated writer/lock owner. User data and configuration live outside analyzed repositories and application install paths.

Normal collection should be offline, local and AI-free. Do not require a permanent Python HTTP server. Prefer a supervised child process with structured JSON/JSONL IPC for a first desktop feasibility test; local HTTP is an alternative only with loopback binding and explicit request protections. Static exports remain a useful fallback. Do not commit to a transport before testing the migrated engine.

## Desktop options

| Option | Current assessment | Open question |
|---|---|---|
| Tauri 2 + local frontend + bundled engine | Candidate for a smaller native shell; engine packaging and process lifecycle need proof | Can the actual engine be bundled and managed consistently on target OSes? |
| Electron + local frontend + bundled engine | Familiar web stack and mature packaging; likely larger runtime | Does its development and distribution cost buy needed capability? |
| Local web app/server | Reuses web UI and CLI pieces; process and browser lifecycle are visible to users | Can it meet desktop installation and no-permanent-server goals? |
| Static dashboard | Simple offline viewing and low runtime complexity | Insufficient for collection and interactive project management by itself |

No option is selected. Evaluate the migrated engine, startup, memory, install size, process cancellation, errors, SQLite locking, offline behavior and platform packaging before deciding. The user should not need to install Python, Node or Rust manually in a final desktop distribution.

## Distribution sequence

Keep CLI and engine reusable first. Validate one end-to-end local workflow and multiple project profiles. Then prototype the desktop process boundary with synthetic data. Add per-platform packaging only after the actual runtime is known. Docker is deferred. Do not claim platform support without completed evidence.

Storage locations, backup, restore, upgrades and rollback must preserve user data. Logs must avoid secrets, private prompts and unnecessary personal paths. Extension execution is covered separately in [the extension proposal](PLUGIN-ARCHITECTURE.md).
