# Open source governance

Keep contribution requirements proportionate to the project's early stage.

- Open an issue for significant behavior or contract changes; small fixes can use a focused pull request.
- Pull requests explain user impact, scope, validation performed and documentation changes. Do not claim tests that were not run.
- Read all Builder Kit specifications before implementing a feature that affects analytics or data contracts. Add synthetic fixtures for supported source formats and document unsupported or unverified behavior.
- Preserve privacy, provenance, read-only collection and unknown-versus-zero semantics. Never submit real project databases, raw agent transcripts, secrets or personal paths.
- Review new dependencies and licenses before adoption. Keep generated build artifacts and local analytics data out of source control.
- Report suspected vulnerabilities privately to the repository maintainer; do not include exploit details in public issues. A dedicated security contact is not yet established.
- Maintainers decide merges and releases. No release or publication claim without evidence and explicit maintainer action.
- Community extensions must document capabilities, permissions, supported versions and data handling. They do not inherit trust from being listed or MIT-licensed.
- Commercial code must not be required by Community. Existing MIT rights remain unchanged; contribution ownership and any future commercial licensing policy require an owner decision.

Issue and pull request templates can be added when the first external contribution workflow is established.
