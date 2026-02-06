# Last-Mile Verification (LMV) specification

status: draft v0.2 — feedback welcome
scope: semantic verification before artifact signing in supply chain tooling

## what is LMV?

existing trust infrastructure verifies who signed (identity), were bytes tampered (integrity), and where it came from (provenance). none of these verify what the payload actually is.

LMV closes this gap. it checks payload semantics against declared invariants — allowlists, bounds, schemas — before signing occurs. if the payload doesn't match intent, it blocks before a signature ever exists.

```
  Intent → LMV → PASS → Sign & Execute
                   │
                   └─ FAIL → Blocked (with reason code)
```

## architecture

LMV has two layers: a static layer (how verification behaves) and an adaptive layer (how verification improves).

```
  ┌──────────────────────────────────────────────────┐
  │  STATIC LAYER                                    │
  │  Degraded Mode · Error Cost · Appeal · Lifecycle │
  ├──────────────────────────────────────────────────┤
  │  ADAPTIVE LAYER                                  │
  │  Evolution · Staging · Near-Miss · Resolution ·  │
  │  Adaptive Review                                 │
  └──────────────────────────────────────────────────┘
```

the static layer is self-contained. the adaptive layer is optional and incremental.

full architecture: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

## contents

### core

| file | description |
|------|-------------|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | system overview, protocol interactions, deployment profiles |
| [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) | what LMV defends against |
| [`docs/NON_GOALS.md`](docs/NON_GOALS.md) | what LMV explicitly does not do |

### static layer protocols (v0.1)

| file | answers |
|------|---------|
| [`docs/protocols/DEGRADED_MODE.md`](docs/protocols/DEGRADED_MODE.md) | what happens when verification fails? |
| [`docs/protocols/ERROR_COST_FRAMEWORK.md`](docs/protocols/ERROR_COST_FRAMEWORK.md) | how to set thresholds? |
| [`docs/protocols/APPEAL_RESOLUTION.md`](docs/protocols/APPEAL_RESOLUTION.md) | what if a block was wrong? |
| [`docs/protocols/INVARIANT_LIFECYCLE.md`](docs/protocols/INVARIANT_LIFECYCLE.md) | how do rules evolve? |

### adaptive layer protocols (v0.2)

| file | answers |
|------|---------|
| [`docs/protocols/INVARIANT_EVOLUTION.md`](docs/protocols/INVARIANT_EVOLUTION.md) | how do rules improve from use? |
| [`docs/protocols/STAGING_CANARY.md`](docs/protocols/STAGING_CANARY.md) | how to select the best rule variant? |
| [`docs/protocols/NEAR_MISS_CACHE.md`](docs/protocols/NEAR_MISS_CACHE.md) | what about almost-triggers? |
| [`docs/protocols/ACTIVE_RESOLUTION.md`](docs/protocols/ACTIVE_RESOLUTION.md) | what happens after an incident ends? |
| [`docs/protocols/ADAPTIVE_REVIEW.md`](docs/protocols/ADAPTIVE_REVIEW.md) | when to review outside schedule? |

### reference

| file | description |
|------|-------------|
| [`docs/domains/DOMAIN_PARAMETERS.md`](docs/domains/DOMAIN_PARAMETERS.md) | domain-specific defaults for all protocols |
| [`spec/SCHEMA.md`](spec/SCHEMA.md) | formal field definitions and validation |
| [`CHANGELOG.md`](CHANGELOG.md) | version history |
| [`SECURITY.md`](SECURITY.md) | security reporting |

## what's new in v0.2

v0.1 defined how verification behaves: failure modes, thresholds, appeals, rule lifecycle.

v0.2 adds how verification improves: rules get better from operational feedback, near-misses adjust thresholds, incidents trigger active learning, review cadence adapts to threat tempo.

see [`CHANGELOG.md`](CHANGELOG.md) for details.

## getting started

minimal deployment: use the 4 static-layer protocols. they are self-contained.

standard deployment: add invariant evolution + active resolution + adaptive review.

full adaptive: add staging canary + near-miss cache.

see deployment profiles in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## reference overview

[1seal.org/protocols](https://1seal.org/protocols/)

## security

security reporting: see [`SECURITY.md`](SECURITY.md).
