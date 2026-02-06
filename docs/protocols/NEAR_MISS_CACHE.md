# Near-Miss Heuristic Cache

status: draft v0.2  
layer: adaptive  
answers: what happens between "no rule" and "full invariant"?

---

## Problem

Invariants are binary: they exist or they don't. An invariant either fires or it doesn't. There is no intermediate state.

This means:

- A warn-only trigger that didn't result in a block teaches nothing to the enforcement path.
- An operator override (block overridden with evidence) is forgotten immediately.
- A shadow match at 90% confidence — just below threshold — vanishes without trace.
- Related invariants learn nothing from a neighbor's near-miss.

The system has no concept of "heightened awareness." It cannot say "something almost matched here — be more attentive for a while."

## Mechanism

Near-miss events temporarily adjust thresholds of related invariants. Adjustments decay exponentially back to baseline. No new invariants are created. No invariant logic is modified.

### What qualifies as a near-miss

| Trigger type | Definition | Example |
|-------------|-----------|---------|
| `warn_only` | Invariant in warn mode matched | Experimental invariant flagged artifact but didn't block |
| `override` | Block overridden by operator with evidence | Operator unblocked artifact, providing justification |
| `shadow_high_match` | Shadow variant matched above shadow threshold | Staging Canary variant scored 0.87 against 0.85 threshold |
| `near_threshold` | Enforcement invariant matched within margin of threshold | Invariant threshold 0.80, match score 0.75 |

### Near-miss event

```yaml
near_miss:
  id: string                       # unique event ID
  timestamp: RFC3339
  trigger_type: warn_only | override | shadow_high_match | near_threshold
  source_invariant_id: string      # which invariant (or variant) almost fired
  artifact_id: string              # what was being evaluated
  match_score: float               # how close to threshold (0.0–1.0)
  enforcement_threshold: float     # what the threshold was at time of near-miss
  domain: string
  environment: string
  evidence: string                 # why this was recorded (operator note, shadow log, etc.)
```

### Threshold adjustment

When a near-miss is registered:

1. Identify the invariant family: the source invariant plus all invariants sharing the same scope tag or covering overlapping artifact types.
2. Apply an adjustment factor to related invariants' thresholds. Factor < 1.0 means lower threshold (more sensitive).
3. Adjustment decays exponentially toward baseline with configurable half-life.
4. Multiple near-misses stack multiplicatively up to a ceiling.

```
adjusted_threshold(t) = base_threshold × adjustment_factor^(remaining_weight(t))

remaining_weight(t) = initial_weight × 0.5^((t - t_event) / half_life)
```

When `remaining_weight < 0.01`, the adjustment is removed entirely.

### Stacking

Multiple near-misses for the same invariant family compound:

```
combined_factor = max(product(all_active_factors), min_threshold_ratio)
```

The `min_threshold_ratio` is a floor. No amount of near-misses can push the threshold below this ratio of the base threshold. This prevents over-sensitization.

### Scope of effect

Adjustments apply to:

- The source invariant itself.
- Invariants in the same family (sharing a family tag or scope overlap).
- Invariants covering the same artifact type within the same domain.

Adjustments do not apply to:

- Unrelated invariants in other domains.
- Invariants with no scope overlap.
- Invariants explicitly frozen by operator.

### Decay and cleanup

- Adjustments decay continuously (exponential, evaluated at each verdict).
- When remaining_weight < 0.01, the adjustment is removed from the cache.
- Near-miss events themselves are retained for `ttl` duration (for audit), even after the adjustment has decayed.
- Operators can manually clear adjustments for specific invariants.

## Domain defaults

| Domain | default_factor | half_life | ttl | min_threshold_ratio | shadow_threshold |
|--------|---------------|-----------|-----|--------------------|-----------------| 
| container | 0.85 | 60d | 180d | 0.50 | 0.85 |
| fintech | 0.80 | 30d | 90d | 0.60 | 0.80 |
| firmware | 0.85 | 90d | 365d | 0.50 | 0.85 |
| ai_ml | 0.85 | 60d | 180d | 0.50 | 0.85 |
| crypto | 0.80 | 30d | 90d | 0.60 | 0.80 |
| document | 0.90 | 90d | 365d | 0.40 | 0.90 |

## Configuration

```yaml
near_miss_cache:
  enabled: true
  default_factor: 0.85                 # threshold multiplier on near-miss
  half_life: 60d                       # exponential decay half-life
  ttl: 180d                            # how long near-miss events are retained
  min_threshold_ratio: 0.50            # floor: threshold cannot go below 50% of base
  shadow_match_threshold: 0.85         # shadow score above this → near-miss
  near_threshold_margin: 0.05          # enforcement score within margin → near-miss
  max_active_adjustments: 10           # max stacked adjustments per invariant
  cleanup_interval: 1h                 # how often decayed adjustments are removed
```

## Integration

| Direction | Protocol | Signal |
|-----------|----------|--------|
| Reads | Verdict log | warn-only matches, near-threshold matches |
| Reads | Staging Canary | Shadow matches above shadow_match_threshold |
| Reads | Appeal & Resolution | Overrides with evidence |
| Reads | Active Resolution | Post-incident missed patterns → near-miss registration |
| Writes | Error Cost Framework | Currently adjusted thresholds (for reporting) |
| Writes | Adaptive Review | Near-miss spike detection → review trigger |

### Near-miss spike detection

If the number of near-misses for a single invariant family exceeds a configurable count within a configurable window, a spike is detected and forwarded to Adaptive Review as a review trigger.

```yaml
spike_detection:
  window: 7d
  threshold: 10                        # near-misses in window → spike
```

## Constraints

- Does not create invariants. That is the Invariant Lifecycle's job.
- Does not modify invariant logic. That is Invariant Evolution's job.
- Only adjusts thresholds of existing, active invariants.
- All adjustments logged and auditable. Every threshold change records: near-miss event ID, original threshold, adjusted threshold, decay parameters.
- Operator freeze. Any invariant can be frozen: near-miss adjustments are recorded but not applied.
- Reversible. Clearing the cache restores all thresholds to baseline immediately.

## Acceptance criteria

- [ ] Near-miss events captured from all four trigger types.
- [ ] Threshold adjustments visible in audit log with full provenance.
- [ ] Decay verified: threshold returns to within 1% of baseline after 7 × half_life.
- [ ] Floor enforced: threshold never drops below `base × min_threshold_ratio`.
- [ ] Stacking caps at `max_active_adjustments`.
- [ ] Spike detection fires at configured threshold.
- [ ] Operator freeze prevents adjustment application (but still logs).
- [ ] Cache clear restores all thresholds to baseline.
- [ ] No new invariants created by this module (verified by audit).
