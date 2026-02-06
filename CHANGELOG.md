# changelog

all notable changes to the LMV specification.

format based on [Keep a Changelog](https://keepachangelog.com/).
this project uses [Semantic Versioning](https://semver.org/).

## [0.2.0-draft] — 2026-02-06

### added

- architecture overview (`docs/ARCHITECTURE.md`): system diagram, protocol interaction map, information flow between all 9 protocols.
- adaptive layer — 5 new protocols:
  - `INVARIANT_EVOLUTION.md`: fitness tracking and improvement from operational feedback.
  - `STAGING_CANARY.md`: iterative variant selection via shadow mode (dark/light zone cycles).
  - `NEAR_MISS_CACHE.md`: threshold adjustment from near-miss events with exponential decay.
  - `ACTIVE_RESOLUTION.md`: post-incident mode switching, learning triggers, chronicity detection.
  - `ADAPTIVE_REVIEW.md`: event-driven review cadence replacing quarterly-only.
- domain parameters (`docs/domains/DOMAIN_PARAMETERS.md`): consolidated defaults for all domains.
- schema definitions (`spec/SCHEMA.md`): formal field definitions for verdict log, near-miss events, resolution events, review triggers.
- this `CHANGELOG.md`.

### changed

- `README.md`: updated to v0.2, added architecture diagram, expanded TOC.
- `docs/NON_GOALS.md`: added non-goals for 5 new modules.
- `docs/protocols/INVARIANT_LIFECYCLE.md`: added optional hooks for evolution, staging canary, and adaptive review.

### unchanged

- `docs/protocols/DEGRADED_MODE.md` (cross-references added only).
- `docs/protocols/APPEAL_RESOLUTION.md` (cross-references added only).
- `docs/protocols/ERROR_COST_FRAMEWORK.md` (cross-references added only).
- `docs/THREAT_MODEL.md`.
- `SECURITY.md`.

## [0.1.0] — 2026-01-15

### added

- initial specification: 4 operational safety protocols.
- degraded mode policy.
- appeal and resolution.
- invariant lifecycle.
- error cost framework.
- threat model and non-goals.
