# Schema Definitions

status: draft v0.2  
purpose: formal field definitions for all data structures introduced in v0.2

---

## Conventions

- All timestamps are RFC 3339 (e.g., `2026-02-06T14:30:00Z`).
- All durations use Go/ISO 8601 shorthand (e.g., `7d`, `24h`, `30m`).
- All IDs are opaque strings. Implementations choose their own format.
- Fields marked `required` must be present. Fields marked `optional` may be omitted.
- Schemas are defined in YAML for readability. Implementations may use any serialization format.

---

## verdict_event

Produced by: every invariant evaluation.  
Consumed by: Invariant Evolution (fitness calculation).

```yaml
verdict_event:
  # Required
  id: string                           # unique event ID
  invariant_id: string                 # which invariant produced this verdict
  timestamp: RFC3339                   # when the verdict was produced
  verdict: pass | block | warn         # the verdict
  artifact_id: string                  # what was evaluated
  domain: string                       # container | fintech | firmware | ai_ml | crypto | document
  
  # Required for fitness calculation
  match_confidence: float              # 0.0–1.0, how strongly the invariant matched
  
  # Optional context
  environment: string                  # dev | staging | prod
  pipeline_id: string                  # which pipeline produced this
  invariant_version: string            # version of the invariant at evaluation time
  metadata: map<string, string>        # arbitrary key-value pairs
```

---

## ground_truth

Produced by: human review, automated checks, incident confirmation, timeout.  
Consumed by: Invariant Evolution (fitness calculation).

```yaml
ground_truth:
  # Required
  id: string
  verdict_event_id: string             # links to the verdict this classifies
  timestamp: RFC3339                   # when ground truth was determined
  classification: true_positive | false_positive | true_negative | false_negative
  source: human_review | automated_check | incident_confirmed | timeout_default
  
  # Required for audit
  delay: duration                      # time between verdict and ground truth
  
  # Optional
  evidence: string                     # why this classification was chosen
  confidence: float                    # 0.0–1.0, confidence in the classification
  reviewer: string                     # who/what determined the ground truth
```

---

## near_miss

Produced by: verdict pipeline (warn-only, near-threshold), Staging Canary (shadow matches), Appeal (overrides).  
Consumed by: Near-Miss Cache.

```yaml
near_miss:
  # Required
  id: string
  timestamp: RFC3339
  trigger_type: warn_only | override | shadow_high_match | near_threshold
  source_invariant_id: string          # which invariant (or variant) almost fired
  artifact_id: string                  # what was being evaluated
  domain: string
  
  # Required for threshold adjustment
  match_score: float                   # 0.0–1.0, how close to threshold
  enforcement_threshold: float         # what the threshold was at time of event
  
  # Optional
  environment: string
  evidence: string                     # why this was recorded
  related_family: string[]             # invariant families for scope propagation
```

---

## threshold_adjustment

Produced by: Near-Miss Cache.  
Consumed by: verdict pipeline (threshold lookup).

```yaml
threshold_adjustment:
  # Required
  id: string
  invariant_id: string                 # which invariant's threshold is adjusted
  near_miss_id: string                 # which near-miss triggered this
  created_at: RFC3339
  
  # Adjustment parameters
  base_threshold: float                # original threshold before adjustment
  adjustment_factor: float             # multiplier (< 1.0 = more sensitive)
  adjusted_threshold: float            # computed: base × factor^weight
  half_life: duration                  # exponential decay parameter
  
  # State
  remaining_weight: float              # current weight (decays over time)
  expires_at: RFC3339                  # when remaining_weight < 0.01
  frozen: boolean                      # if true, adjustment logged but not applied
```

---

## incident_context

Produced by: operator declaration or auto-detection.  
Consumed by: Active Resolution.

```yaml
incident_context:
  # Required
  incident_id: string
  opened_at: RFC3339
  status: active | resolving | resolved
  severity: low | medium | high | critical
  domain: string
  
  # Scope
  involved_invariants: string[]        # invariants that fired during incident
  related_artifacts: string[]          # artifacts blocked or flagged
  
  # Threshold overrides during incident
  threshold_overrides:
    - invariant_id: string
      pre_incident_threshold: float
      incident_threshold: float
      override_reason: string
  
  # Timeline
  escalation_log:
    - timestamp: RFC3339
      event: string
      actor: string
  
  # Optional
  declared_by: string
  summary: string
```

---

## resolution_event

Produced by: operator clearance or auto-resolve timeout.  
Consumed by: Active Resolution (triggers downstream signals).

```yaml
resolution_event:
  # Required
  incident_id: string
  resolved_at: RFC3339
  clearance_type: confirmed_resolved | manual_declaration | timeout
  declared_by: string
  
  # Post-incident classification (optional but strongly recommended)
  effective_invariants: string[]       # correctly identified the threat
  ineffective_invariants: string[]     # fired but were not relevant
  missed_invariants: string[]          # should have fired but didn't
  missed_patterns: string[]            # patterns observed, no invariant existed
  
  # Downstream actions
  threshold_restore:
    - invariant_id: string
      restore_to: float
  suppression_window: duration
  
  # Optional
  summary: string
  recommendations: string[]
```

---

## review_trigger

Produced by: Active Resolution, Near-Miss Cache (spike), Invariant Evolution (FP spike), external feeds, operator.  
Consumed by: Adaptive Review.

```yaml
review_trigger:
  # Required
  id: string
  timestamp: RFC3339
  trigger_type: incident | cve | near_miss_spike | fp_spike | threat_intel | manual
  trigger_reference: string            # incident_id, CVE-ID, advisory URL, etc.
  domain: string
  signal_intensity: low | medium | high | critical
  
  # Scope
  affected_families: string[]          # invariant families to review
  
  # Optional
  source: string                       # who/what generated the trigger
  notes: string
```

---

## accelerated_review

Produced by: Adaptive Review (tracking a triggered review).  
Consumed by: audit and operational reporting.

```yaml
accelerated_review:
  # Required
  id: string
  trigger_id: string                   # links to review_trigger
  started_at: RFC3339
  sla_deadline: RFC3339
  review_depth: threshold_check | full_review | full_review_evolution
  
  # Scope
  invariants_reviewed: string[]
  reviewer: string
  
  # Outcome (filled on completion)
  outcome:
    disposition: no_change | threshold_adjusted | invariant_modified | new_invariant_proposed | invariant_deprecated
    changes:
      - invariant_id: string
        change_type: string
        before: string
        after: string
    notes: string
  
  completed_at: RFC3339
  met_sla: boolean
```

---

## shadow_verdict

Produced by: Staging Canary (shadow mode evaluation).  
Consumed by: Staging Canary (variant selection).

```yaml
shadow_verdict:
  # Required
  id: string
  variant_id: string                   # which variant produced this
  parent_invariant_id: string          # which invariant it's derived from
  cycle: integer                       # which dark/light cycle (1-indexed)
  zone: dark | light
  timestamp: RFC3339
  artifact_id: string
  
  # Verdicts
  verdict: pass | block | warn         # what the variant decided
  enforcement_verdict: pass | block | warn | none  # what enforcement actually did
  divergent: boolean                   # shadow ≠ enforcement
  
  # Optional
  match_confidence: float
  domain: string
  environment: string
```

---

## invariant_variant

Produced by: Invariant Evolution (variant generation).  
Consumed by: Staging Canary.

```yaml
invariant_variant:
  # Required
  variant_id: string
  parent_invariant_id: string          # which invariant this was derived from
  created_at: RFC3339
  
  # Derivation
  perturbation_type: threshold | scope_add | scope_remove | pattern_generalize | pattern_specialize | logic_change
  perturbation_description: string     # human-readable description of what changed
  perturbation_diff:                   # machine-readable diff
    field: string
    before: string
    after: string
  
  # State
  status: pending | in_staging | promoted | dropped
  staging_cycle: integer               # which cycle it's in (if in staging)
  
  # Performance (filled by Staging Canary)
  shadow_stats:
    tp_count: integer
    fp_count: integer
    fn_count: integer
    tn_count: integer
    cost: float                        # C_fp × fp_rate + C_fn × fn_rate
    fitness: float
```

---

## Validation rules

1. All `id` fields must be unique within their schema type.
2. All references (`verdict_event_id`, `incident_id`, `trigger_id`, etc.) must resolve to an existing record.
3. All `timestamp` fields must be valid RFC 3339.
4. All `float` fields must be in their documented range (e.g., `match_confidence: 0.0–1.0`).
5. All `enum` fields must contain one of the listed values.
6. `ground_truth.delay` must equal `ground_truth.timestamp - verdict_event.timestamp` (computed, not stored).
7. `threshold_adjustment.adjusted_threshold` must equal `base_threshold × adjustment_factor^remaining_weight` (computed, verified).
8. `shadow_verdict.divergent` must equal `verdict ≠ enforcement_verdict` (computed, verified).

---

## Extensibility

All schemas support a `metadata: map<string, string>` field for implementation-specific extensions. Metadata fields are not validated by LMV and are not used by any protocol. They exist for tooling and observability integration.
