# BuildScope - Agent Instructions

## Project objective

Build a universal, local-first development analytics toolkit.

## Mandatory principles

- Never hardcode project-specific assumptions.
- Keep collectors modular and extensible.
- Never fabricate analytics data.
- Unknown values must not be represented as zero.
- Preserve data provenance and collection coverage.
- Prevent duplicate events, sessions and token usage.
- Never modify analyzed repositories.
- Never expose private agent transcripts or secrets.
- Routine analytics updates must not require AI.
- Do not publish or push without explicit authorization.

## Specifications

Read all documents in builder-kit/specifications/
before implementing new features.

## Architecture

The reference implementation is the single source of truth.

The Starter Kit must be generated from the validated
reference implementation, not maintained as a separate
copy of the application.

## Validation

Test implementations against multiple technology stacks.
Document unsupported formats and unverified capabilities.

Do not claim compatibility without evidence.
