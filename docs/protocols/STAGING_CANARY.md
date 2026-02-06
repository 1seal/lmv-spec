# Staging Canary Protocol

status: draft v0.2  
layer: adaptive  
answers: how do you select the best invariant variant before enforcement?

---

## Problem

The Invariant Lifecycle defines an "experimental" phase: warn-only mode for 7–30 days. This is a single static test. It answers "does this invariant cause obvious problems?" but not "is this the best version of this invariant?"

There is no mechanism to:

- Compare multiple variants of the same invariant on identical traffic.
- Iterate: test → measure → adjust → test again.
- Select the best variant based on actual operational data.

## Mechanism

Staging Canary runs iterative dark zone / light zone cycles on production traffic without affecting enforcement.

### Dark zone (variant generation)

Input: a flagged invariant (from Invariant Evolution) or a new proposal (from Invariant Lifecycle).

Action: generate N variants using parametric perturbation. Each variant differs from the parent by exactly one parameter:

- Match threshold (± configurable delta)
- Scope (one field added or removed)
- Pattern specificity (one level tighter or looser)
- Match logic (e.g., AND→OR for one condition)

All variants are deployed in shadow mode: they evaluate every artifact that passes through the pipeline but produce no enforcement effect. Shadow verdicts are logged separately from enforcement verdicts.

### Light zone (selection)

Input: shadow telemetry from all variants over the dark zone window.

Evaluation: for each variant, compute:

```
cost(variant) = C_fp × fp_rate  +  C_fn × fn_rate
```

Where `fp_rate` and `fn_rate` are measured from shadow verdicts compared against enforcement verdicts and ground truth.

Selection: rank variants by cost. Present top-K to human reviewer.

Output: best variant either enters the next dark zone cycle (further refinement) or is promoted to active enforcement via Invariant Lifecycle.

Apoptosis: variants with `cost > cost(parent)` are dropped after each light zone. They performed worse than the original and are not worth iterating on.

### Cycle structure

```
  ┌─────────────┐        ┌─────────────┐
  │  Dark Zone  │───────▶│  Light Zone  │
  │             │        │             │
  │  generate   │        │  evaluate   │
  │  variants   │        │  on traffic │
  │  shadow     │        │  rank       │
  │  mode       │        │  select     │
  └─────────────┘        └──────┬──────┘
        ▲                       │
        │      top variant      │
        │      not converged    │
        └───────────────────────┘
                                │
                          converged OR
                          max cycles
                                │
                                ▼
                         ┌──────────────┐
                         │ Promote to   │
                         │ Invariant    │
                         │ Lifecycle    │
                         │ (active)     │
                         └──────────────┘
```

Default: 3–5 cycles. Exit criteria:

- Convergence: fitness improvement between cycles < ε (no further improvement possible).
- Max cycles reached: hard cap to prevent indefinite iteration.
- Human override: reviewer decides current best is good enough.

### Shadow mode specification

Shadow mode is the foundation of Staging Canary. Requirements:

1. No enforcement side-effects. Shadow verdicts are never acted on. They do not block, warn, or modify any artifact or pipeline state.
2. Same evaluation path. Shadow evaluation uses identical code path as enforcement. The only difference is that the result is logged, not acted on.
3. Telemetry parity. Shadow verdicts record the same fields as enforcement verdicts (see verdict_event schema in Invariant Evolution).
4. Divergence tracking. Record cases where shadow verdict differs from enforcement verdict. These are the interesting cases.

Shadow telemetry schema:

```yaml
shadow_verdict:
  variant_id: string             # which variant produced this
  parent_invariant_id: string    # which invariant it's derived from
  cycle: integer                 # which dark/light cycle
  zone: dark | light
  verdict: pass | block | warn
  enforcement_verdict: pass | block | warn | none  # what enforcement actually did
  divergent: boolean             # shadow ≠ enforcement
  artifact_id: string
  timestamp: RFC3339
```

### Convergence detection

Between light zone cycles, compute:

```
Δcost = cost(best_variant, cycle_n) - cost(best_variant, cycle_n-1)
```

If `|Δcost| < ε` for two consecutive cycles, the system has converged. Further iteration is unlikely to improve the result.

## Domain defaults

| Domain | variants_per_cycle | max_cycles | dark_zone_days | light_zone_days | ε (convergence) |
|--------|-------------------|------------|---------------|----------------|-----------------|
| container | 5 | 3 | 3 | 7 | 0.05 |
| fintech | 3 | 5 | 2 | 5 | 0.03 |
| firmware | 3 | 3 | 7 | 14 | 0.05 |
| ai_ml | 5 | 3 | 3 | 7 | 0.05 |
| crypto | 3 | 5 | 2 | 5 | 0.03 |
| document | 3 | 2 | 7 | 14 | 0.08 |

Total time for one full staging canary run (container, 3 cycles): approximately 30 days.

## Configuration

```yaml
staging_canary:
  enabled: true
  variants_per_cycle: 5
  max_cycles: 3
  dark_zone_duration: 3d
  light_zone_duration: 7d
  convergence_epsilon: 0.05
  convergence_required_cycles: 2       # consecutive cycles with Δ < ε
  top_k_for_review: 2                  # variants presented to human
  require_human_approval: true         # must human approve promotion?
  shadow_log_retention: 180d
```

## Integration

| Direction | Protocol | Signal |
|-----------|----------|--------|
| Reads | Invariant Evolution | Flagged invariants + generated variants |
| Reads | Error Cost Framework | C_fp, C_fn for cost calculation |
| Reads | Production telemetry | Artifacts flowing through pipeline |
| Writes | Invariant Lifecycle | Promote best variant to experimental → active |
| Writes | Invariant Evolution | Variant performance data (shadow fitness) |
| Triggered by | Active Resolution | Ineffective invariants post-incident |
| Triggered by | Adaptive Review | High-severity event requiring evolution |

## Constraints

- Shadow mode must have zero enforcement side-effects. This is the hardest requirement and must be verified in deployment.
- Variants are evaluated on identical traffic. No A/B split — all variants see all artifacts.
- Human approval required before any variant moves to enforcement (unless `require_human_approval: false`).
- Variant derivation chain is logged: parent → perturbation → variant → performance.
- Apoptosis is automatic: underperforming variants are cleaned up, not accumulated.

## Acceptance criteria

- [ ] Shadow mode produces zero enforcement side-effects (verified by integration test).
- [ ] All variants evaluated on identical artifact stream.
- [ ] Convergence detected within max_cycles for synthetic test invariant.
- [ ] Human reviewer presented with top-K variants and performance comparison.
- [ ] Promoted variant enters Invariant Lifecycle at experimental stage.
- [ ] Dropped variants cleaned from shadow pipeline after each cycle.
- [ ] Full variant lineage (parent → perturbation → result) logged.
