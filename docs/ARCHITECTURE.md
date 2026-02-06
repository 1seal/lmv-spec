# LMV Architecture

status: draft v0.2  
purpose: how verification protocols interact as a system

---

## Overview

Last-Mile Verification sits between provenance verification and artifact signing.
It answers a question the existing trust stack does not: does the payload match intent?

```
┌──────────────────────────────────────────────────────────┐
│  Trust Stack                                             │
│                                                          │
│  Layer 5: Policy         (OPA, Cedar, Rego)              │
│  Layer 4: Semantics  ←── LMV (this spec)                 │
│  Layer 3: Provenance     (SLSA, in-toto, GUAC)           │
│  Layer 2: Integrity      (checksums, Merkle trees, Rekor) │
│  Layer 1: Identity       (Sigstore, Fulcio, OIDC)        │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

LMV operates at Layer 4. Layers 1–3 answer who signed, where it came from, and were bytes tampered. Layer 4 answers does this artifact match what was intended. Layer 5 answers is this allowed by policy.

LMV does not replace any layer. It fills the gap between provenance (Layer 3) and policy (Layer 5) where payload substitution attacks succeed despite valid signatures, clean provenance, and intact bytes.

---

## Verification flow

```
  artifact
    │
    ▼
┌────────────────┐     ┌────────────────┐
│ Invariant      │────▶│ Verdict        │
│ Check          │     │ (pass/block/   │
│                │     │  warn)         │
└────────────────┘     └───────┬────────┘
    │                          │
    │ (check fails/times out)  │
    ▼                          │
┌────────────────┐             │
│ Degraded Mode  │             │
│ Policy         │             │
└────────────────┘             │
                               ├──── pass ──▶ sign & proceed
                               │
                               ├──── warn ──▶ log + proceed
                               │                   │
                               │                   ▼
                               │             ┌──────────────┐
                               │             │ Near-Miss     │
                               │             │ Cache         │
                               │             └──────────────┘
                               │
                               └──── block ──▶ blocked
                                                   │
                                                   ▼
                                             ┌──────────────┐
                                             │ Appeal &      │
                                             │ Resolution    │
                                             └──────┬───────┘
                                                    │
                                              (if incident)
                                                    │
                                                    ▼
                                             ┌──────────────┐
                                             │ Active        │
                                             │ Resolution    │
                                             └──────────────┘
```

---

## Two layers

LMV has two layers. The static layer (v0.1) defines how verification behaves. The adaptive layer (v0.2) defines how verification improves.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  STATIC LAYER (v0.1)                                        │
│  How verification behaves                                   │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ Degraded     │  │ Error Cost   │  │ Appeal &          │  │
│  │ Mode         │  │ Framework    │  │ Resolution        │  │
│  │              │  │              │  │                   │  │
│  │ what happens │  │ how to set   │  │ what if block     │  │
│  │ when checks  │  │ thresholds   │  │ was wrong         │  │
│  │ fail         │  │              │  │                   │  │
│  └──────────────┘  └──────────────┘  └───────────────────┘  │
│         ▲                 ▲                    ▲             │
│         │                 │                    │             │
│  ┌──────┴─────────────────┴────────────────────┴──────────┐  │
│  │                Invariant Lifecycle                      │  │
│  │  proposal → experimental → active → deprecated → retired│  │
│  └────────────────────────────────────────────────────────┘  │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ADAPTIVE LAYER (v0.2)                                      │
│  How verification improves                                  │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ Invariant    │  │ Staging      │  │ Near-Miss         │  │
│  │ Evolution    │  │ Canary       │  │ Cache             │  │
│  │              │  │              │  │                   │  │
│  │ fitness from │  │ select best  │  │ threshold adjust  │  │
│  │ verdicts     │  │ variant      │  │ from near-misses  │  │
│  └──────────────┘  └──────────────┘  └───────────────────┘  │
│         ▲                 ▲                    ▲             │
│         │                 │                    │             │
│  ┌──────┴──────────────┐  ┌┴───────────────────┴──────────┐  │
│  │ Active Resolution   │  │ Adaptive Review               │  │
│  │                     │  │                               │  │
│  │ post-incident       │  │ event-driven                  │  │
│  │ learning + restore  │  │ review cadence                │  │
│  └─────────────────────┘  └───────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

The static layer is self-contained. Deployments can use v0.1 protocols alone. The adaptive layer is optional and incremental — each module can be adopted independently.

---

## Information flow

How protocols feed each other:

```
                    ┌──────────────┐
  CVE feeds ───────▶│ Adaptive     │
  Threat intel ────▶│ Review       │◀──── Near-Miss spike
  Incidents ───────▶│              │◀──── FP rate spike
                    └──────┬───────┘
                           │ triggers review of
                           ▼
                    ┌──────────────┐
                    │ Invariant    │ existing invariants
                    │ Lifecycle    │◀──── promotes/deprecates
                    └──────┬───────┘
                           │ flagged invariants
                           ▼
                    ┌──────────────┐      ┌──────────────┐
                    │ Invariant    │─────▶│ Staging      │
                    │ Evolution    │      │ Canary       │
                    │              │◀─────│              │
                    │ fitness calc │ best │ dark/light   │
                    │              │ var  │ zone cycles  │
                    └──────┬───────┘      └──────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
     ┌──────────────┐ ┌──────────┐ ┌──────────────┐
     │ Error Cost   │ │ Degraded │ │ Near-Miss    │
     │ Framework    │ │ Mode     │ │ Cache        │
     │              │ │          │ │              │
     │ C_fp / C_fn  │ │ fail-open│ │ threshold    │
     │ weights      │ │ /closed  │ │ adjustment   │
     └──────────────┘ └──────────┘ └──────────────┘
              ▲                           ▲
              │                           │
     ┌────────┴───────────────────────────┴──┐
     │ Active Resolution                     │
     │                                       │
     │ clearance → restore thresholds        │
     │           → fitness signals           │
     │           → near-miss registration    │
     │           → staging canary entries     │
     └───────────────────────────────────────┘
```

### Protocol interaction table

| Source | Target | Signal | Trigger |
|--------|--------|--------|---------|
| Verdict log | Invariant Evolution | tp/fp/fn counts | Every verdict |
| Invariant Evolution | Staging Canary | Flagged invariant + variants | fitness < threshold |
| Invariant Evolution | Invariant Lifecycle | Promote/deprecate signal | fitness extreme |
| Staging Canary | Invariant Lifecycle | Best variant promotion | Convergence |
| Staging Canary | Invariant Evolution | Variant performance data | Each light zone |
| Near-Miss Cache | Error Cost Framework | Adjusted thresholds | Near-miss event |
| Active Resolution | Invariant Evolution | Fitness boost/penalty | Clearance |
| Active Resolution | Staging Canary | Ineffective invariants | Clearance |
| Active Resolution | Near-Miss Cache | Missed patterns | Clearance |
| Active Resolution | Error Cost Framework | Threshold restore | Clearance |
| Adaptive Review | Invariant Lifecycle | Review trigger | Event |
| Adaptive Review | Staging Canary | Evolution trigger | High-severity event |
| Error Cost Framework | Degraded Mode | C_fp/C_fn → fail-open/closed | Domain config |
| Error Cost Framework | Invariant Evolution | C_fp/C_fn weights | Fitness calc |

---

## Lifecycle of an invariant

Complete path through both layers:

```
  1. PROPOSAL
     │  source: human, incident post-mortem, threat intel
     │  enters: Invariant Lifecycle
     ▼
  2. EXPERIMENTAL (warn-only)
     │  optionally routed through: Staging Canary (dark/light zones)
     │  duration: 7–30 days (domain-dependent)
     │  data collected: shadow verdicts, FP/FN rates
     ▼
  3. ACTIVE (enforcing)
     │  monitored by: Invariant Evolution (fitness tracking)
     │  adjusted by: Near-Miss Cache (threshold tuning)
     │  reviewed by: Adaptive Review (event-triggered or quarterly)
     │
     ├──── fitness HIGH ──▶ tighten scope, increase confidence
     │
     ├──── fitness LOW ──▶ re-enter Staging Canary with variants
     │                          │
     │                          ▼
     │                     (dark/light cycles)
     │                          │
     │                     ◀────┘ best variant returns to ACTIVE
     │
     ├──── stale (no verdicts in window) ──▶ review trigger
     │
     └──── incident ──▶ Active Resolution
                              │
                              ▼
                         post-incident:
                         - effective invariants → fitness boost
                         - ineffective → Staging Canary
                         - missed patterns → Near-Miss Cache
                         - thresholds → restored to baseline
     ▼
  4. DEPRECATED (warn-only sunset, 30 days)
     │  triggered by: fitness collapse, Adaptive Review, manual
     ▼
  5. RETIRED (archived, no enforcement)
```

---

## Deployment profiles

Not every deployment needs every protocol. Three recommended profiles:

### Minimal (v0.1 only)

Use when: getting started, low-volume pipelines, evaluation phase.

Protocols: Degraded Mode + Invariant Lifecycle + Error Cost Framework + Appeal.

### Standard (v0.1 + partial v0.2)

Use when: production pipelines with active threat exposure.

Add: Invariant Evolution + Active Resolution + Adaptive Review.

### Full adaptive (all v0.2)

Use when: high-value targets, continuous deployment, dynamic threat landscape.

Add: Staging Canary + Near-Miss Cache.

---

## Boundaries

LMV does not:

- Replace identity verification (Layer 1). Use Sigstore/Fulcio.
- Replace integrity checks (Layer 2). Use checksums/Rekor.
- Replace provenance tracking (Layer 3). Use SLSA/in-toto.
- Replace policy engines (Layer 5). Use OPA/Cedar/Rego.
- Make deployment decisions. It produces verdicts; orchestrators act on them.
- Provide threat intelligence. It consumes external feeds.
- Guarantee security. It reduces the semantic gap; residual risk remains.

LMV does:

- Verify payload semantics against declared invariants.
- Manage invariant lifecycle from proposal to retirement.
- Calibrate thresholds to domain-specific error costs.
- Handle verification failures gracefully.
- Improve from operational experience (v0.2).
- Resolve incidents actively, not just stop them (v0.2).

---

## Protocol index

| # | Protocol | Layer | File | Answers |
|---|----------|-------|------|---------|
| 1 | Degraded Mode | Static | `protocols/DEGRADED_MODE.md` | What happens when verification fails? |
| 2 | Error Cost Framework | Static | `protocols/ERROR_COST_FRAMEWORK.md` | How to set thresholds? |
| 3 | Appeal & Resolution | Static | `protocols/APPEAL_RESOLUTION.md` | What if a block was wrong? |
| 4 | Invariant Lifecycle | Static | `protocols/INVARIANT_LIFECYCLE.md` | How do rules evolve? |
| 5 | Invariant Evolution | Adaptive | `protocols/INVARIANT_EVOLUTION.md` | How do rules improve from use? |
| 6 | Staging Canary | Adaptive | `protocols/STAGING_CANARY.md` | How to select the best rule variant? |
| 7 | Near-Miss Cache | Adaptive | `protocols/NEAR_MISS_CACHE.md` | What about almost-triggers? |
| 8 | Active Resolution | Adaptive | `protocols/ACTIVE_RESOLUTION.md` | What happens after an incident ends? |
| 9 | Adaptive Review | Adaptive | `protocols/ADAPTIVE_REVIEW.md` | When to review rules outside schedule? |

See also:

- `docs/domains/DOMAIN_PARAMETERS.md` — consolidated domain defaults.
- `spec/SCHEMA.md` — formal field definitions.
- `docs/THREAT_MODEL.md` — what we're defending against.
- `docs/NON_GOALS.md` — what LMV explicitly does not do.
