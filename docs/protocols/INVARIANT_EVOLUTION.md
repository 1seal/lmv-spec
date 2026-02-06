# Invariant Evolution

status: draft v0.2  
layer: adaptive  
answers: how do invariants improve from operational experience?

---

## Problem

Invariants are written by humans and deployed as-is. They stay unchanged until the next quarterly review. There is no mechanism to learn from operational feedback.

Consequences:

- Invariants that generate false positives stay active until someone notices.
- Invariants that miss real threats stay unchanged until an incident.
- The system cannot distinguish a well-performing invariant from a poorly-performing one.
- Quarterly review reviews all invariants equally regardless of performance.

## Mechanism

Every verdict produces a fitness signal. Fitness accumulates per invariant. Low-fitness invariants are flagged for review or variant generation. High-fitness invariants are promoted.

### Fitness signals

Every time an invariant produces a verdict, the system records:

```yaml
verdict_event:
  invariant_id: string           # which invariant fired
  timestamp: RFC3339
  verdict: pass | block | warn
  artifact_id: string            # what was evaluated
  match_confidence: float        # 0.0–1.0, how strongly the invariant matched
  context:
    domain: string               # container, fintech, firmware, ai_ml, crypto, document
    environment: string          # dev, staging, prod
    pipeline_id: string
```

### Ground truth

Verdicts alone are insufficient. The system needs to know whether the verdict was correct. Ground truth is collected after the fact:

```yaml
ground_truth:
  verdict_event_id: string       # links to verdict
  classification: true_positive | false_positive | true_negative | false_negative
  source: human_review | automated_check | incident_confirmed | timeout_default
  delay: duration                # time between verdict and ground truth
  evidence: string               # why this classification
```

Ground truth sources, in order of reliability:

1. Incident confirmed. An incident proved the block was correct (TP) or the allow was wrong (FN).
2. Human review. An operator classified the verdict after investigation.
3. Automated check. A downstream system confirmed or contradicted the verdict.
4. Timeout default. No evidence of harm after ground_truth_timeout → classified as TN (allow) or FP (block). Configurable per domain.

### Fitness calculation

```
fitness(inv) = (tp × w_tp  −  fp × w_fp  −  fn × w_fn) / total_verdicts
```

Where:

- `w_tp` = reward for correct block (default: 1.0)
- `w_fp` = penalty for wrong block = `C_fp(domain)` from Error Cost Framework
- `w_fn` = penalty for missed threat = `C_fn(domain)` from Error Cost Framework
- `total_verdicts` = tp + fp + fn + tn within `fitness_window`

True negatives (correct allows) are counted in total but not weighted — they are the expected baseline.

### Fitness states

| Condition | State | Action |
|-----------|-------|--------|
| `fitness > promote_threshold` | STRONG | Tighten scope or increase confidence level |
| `fitness ∈ [flag_threshold, promote_threshold]` | STABLE | No change |
| `fitness < flag_threshold` | FLAGGED | Enter Staging Canary for variant generation, or deprecate |
| `total_verdicts < min_verdicts` | INSUFFICIENT | Not enough data; continue collecting |

Thresholds are domain-specific. See domain defaults below.

### Variant generation

When an invariant is flagged, the system generates parametric variants:

- Threshold perturbation. Adjust match confidence threshold ± delta.
- Scope adjustment. Broaden or narrow the fields the invariant checks.
- Pattern generalization. Relax regex or matching rules (one level).
- Pattern specialization. Tighten regex or matching rules (one level).

Variants are not deployed. They enter the Staging Canary protocol for evaluation in shadow mode.

Variant generation is deterministic and auditable. Each variant records its derivation from the parent invariant and the perturbation applied.

## Domain defaults

| Domain | fitness_window | ground_truth_timeout | min_verdicts | flag_threshold | promote_threshold |
|--------|---------------|---------------------|-------------|---------------|-------------------|
| container | 30d | 7d | 50 | 0.3 | 0.8 |
| fintech | 14d | 24h | 100 | 0.4 | 0.85 |
| firmware | 90d | 30d | 20 | 0.3 | 0.8 |
| ai_ml | 30d | 7d | 50 | 0.3 | 0.8 |
| crypto | 14d | 24h | 50 | 0.4 | 0.85 |
| document | 90d | 30d | 30 | 0.2 | 0.75 |

## Configuration

```yaml
invariant_evolution:
  enabled: true
  fitness_window: 30d                  # rolling window for fitness calc
  ground_truth_timeout: 7d             # default to TN/FP after this
  min_verdicts: 50                     # minimum before fitness is valid
  flag_threshold: 0.3                  # below → FLAGGED
  promote_threshold: 0.8               # above → STRONG
  variant_count: 5                     # variants generated when flagged
  recalculation_interval: 24h          # how often fitness is recalculated
  auto_deprecate: false                # if true, FLAGGED → deprecated without human
  log_retention: 365d                  # verdict and ground truth log retention
```

## Integration

| Direction | Protocol | Signal |
|-----------|----------|--------|
| Reads | Error Cost Framework | C_fp, C_fn weights for fitness calculation |
| Reads | Active Resolution | Post-incident ground truth (confirmed TP/FN) |
| Reads | Verdict log | All verdicts for fitness calculation |
| Writes | Staging Canary | Flagged invariants + generated variants |
| Writes | Invariant Lifecycle | Promotion signal (STRONG → tighten) |
| Writes | Invariant Lifecycle | Deprecation signal (FLAGGED + auto_deprecate) |
| Writes | Adaptive Review | FP rate spike detection → review trigger |

## Constraints

- No invariant is auto-modified in enforcement mode. Variants are tested in shadow first.
- No invariant is auto-deprecated unless `auto_deprecate: true` and a human has set that flag.
- All fitness calculations are reproducible from the verdict log.
- Variant generation is deterministic: same parent + same perturbation = same variant.
- Ground truth timeout classification is the lowest-confidence source and is marked as such.

## Acceptance criteria

- [ ] Every verdict logged with all schema fields.
- [ ] Fitness recalculated at `recalculation_interval`.
- [ ] Invariants with `fitness < flag_threshold` enter FLAGGED state.
- [ ] FLAGGED invariants produce variants for Staging Canary.
- [ ] No invariant modified in enforcement without audit trail.
- [ ] Ground truth delay tracked and reported.
- [ ] Fitness history retained for `log_retention` period.
