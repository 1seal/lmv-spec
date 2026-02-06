# Active Resolution Protocol

status: draft v0.2  
layer: adaptive  
answers: what happens after an incident is resolved?

---

## Problem

The Appeal & Resolution protocol handles contested blocks: a human requests review, a human reviews, a human decides. This is correct for individual disputed verdicts.

But after an incident — a confirmed attack or a sustained response involving multiple invariants — nothing happens. The system has no concept of "this is over." Consequences:

- Thresholds elevated during the incident stay elevated. No signal to return to baseline.
- Alert fatigue accumulates. Related invariants keep firing on residual indicators.
- No post-incident learning. Which invariants were effective? Which missed? Which were irrelevant?
- Incidents become chronic. Without active resolution, elevated state persists indefinitely — the operational equivalent of chronic inflammation.

## Mechanism

Active Resolution adds an explicit clearance event that triggers threshold restoration, post-incident learning, and downstream protocol signals.

### Incident context

During an incident, the system groups related activity:

```yaml
incident_context:
  incident_id: string
  opened_at: RFC3339
  status: active | resolving | resolved
  severity: low | medium | high | critical
  domain: string
  involved_invariants: string[]          # invariants that fired during incident
  threshold_overrides:                   # elevated thresholds during incident
    - invariant_id: string
      pre_incident_threshold: float
      incident_threshold: float
      override_reason: string
  related_artifacts: string[]            # artifacts blocked/flagged
  escalation_log: string[]               # timeline of escalation events
```

Incident context is created when:

- An operator declares an incident.
- Automated detection: N blocks from related invariants within time window (configurable).
- Severity upgrade: a single block escalated to incident by operator.

### Mode switching

During incident (conservative mode):

- Thresholds shifted toward lower false-negative rate (per Error Cost Framework incident profile).
- Logging level increased for involved invariant families.
- Near-Miss Cache adjustments for related families accelerated (shorter half-life during incident).
- Related verdicts grouped into incident context.

After resolution (baseline mode):

- Thresholds restored to pre-incident values (not to incident-elevated values).
- Logging returns to normal level.
- Near-Miss Cache returns to standard half-life.
- Incident context archived.

### Clearance event

```yaml
resolution_event:
  incident_id: string
  resolved_at: RFC3339
  clearance_type: confirmed_resolved | manual_declaration | timeout
  declared_by: string                    # who or what declared resolution
  summary: string                        # human-readable incident summary
  
  # Post-incident classification
  effective_invariants: string[]         # correctly identified the threat
  ineffective_invariants: string[]       # fired but were not relevant
  missed_invariants: string[]            # should have fired but didn't
  missed_patterns: string[]              # patterns observed but no invariant existed
  
  # Downstream signals
  threshold_restore:                     # restore to pre-incident values
    - invariant_id: string
      restore_to: float
  suppression_window: duration           # suppress related alerts for this period
  
  # Disposition
  recommendations: string[]             # human notes for future
```

### Resolution actions

When a clearance event is declared, the following actions execute in order:

| Step | Action | Target protocol |
|------|--------|----------------|
| 1 | Restore thresholds to pre-incident baseline | Error Cost Framework |
| 2 | Close incident context, archive with summary | Local |
| 3 | Suppress related alerts for `suppression_window` | Verdict pipeline |
| 4 | Boost fitness for effective invariants | Invariant Evolution |
| 5 | Penalize fitness for ineffective invariants | Invariant Evolution |
| 6 | Send missed invariants to Staging Canary | Staging Canary |
| 7 | Register missed patterns as near-misses | Near-Miss Cache |
| 8 | Trigger accelerated review for involved families | Adaptive Review |

Steps 1–3 are automatic. Steps 4–8 require the post-incident classification fields in the resolution event. If those fields are empty, steps 4–8 are skipped (the system still restores baseline).

### Chronicity detection

If an incident stays open beyond `max_resolution_time`:

```
condition: now - incident.opened_at > max_resolution_time(domain)
```

Actions:

1. Flag incident as potentially chronic.
2. Generate chronicity report: involved invariants, current thresholds, elapsed time, resolution blockers.
3. Escalate to operator (notification, not auto-resolve).
4. Increase logging for incident scope.
5. If `now - opened_at > 2 × max_resolution_time`: escalate to next-level operator.

Chronicity is a signal, not an action. The system does not auto-resolve incidents.

### Auto-resolve

Some domains allow automatic resolution on timeout:

```yaml
auto_resolve:
  enabled: false                       # domain-specific override
  timeout: max_resolution_time
  clearance_type: timeout
  classification: empty                # no post-incident learning
```

Auto-resolve restores thresholds (steps 1–3) but produces no learning signals (steps 4–8). It is a safety valve, not a feature.

## Domain defaults

| Domain | max_resolution_time | suppression_window | auto_resolve | fitness_boost | fitness_penalty |
|--------|--------------------|--------------------|-------------|--------------|----------------|
| container | 7d | 24h | yes | +0.1 | -0.15 |
| fintech | 3d | 4h | no | +0.15 | -0.2 |
| firmware | 30d | 72h | yes | +0.1 | -0.1 |
| ai_ml | 7d | 24h | yes | +0.1 | -0.15 |
| crypto | 3d | 4h | no | +0.15 | -0.2 |
| document | 14d | 48h | yes | +0.05 | -0.1 |

## Configuration

```yaml
active_resolution:
  enabled: true
  max_resolution_time: 7d
  suppression_window: 24h
  auto_resolve:
    enabled: false
    timeout: 7d
  chronicity_escalation_levels: 2       # number of escalation tiers
  fitness_boost: 0.1                    # added to effective invariants
  fitness_penalty: -0.15                # applied to ineffective invariants
  auto_incident_detection:
    enabled: true
    block_count_threshold: 3            # related blocks within window → incident
    block_count_window: 1h
  incident_log_retention: 730d          # 2 years
```

## Integration

| Direction | Protocol | Signal |
|-----------|----------|--------|
| Reads | Incident context | Which invariants involved, thresholds changed |
| Reads | Error Cost Framework | Pre-incident threshold values for restore |
| Writes | Error Cost Framework | Threshold restore signals |
| Writes | Invariant Evolution | Fitness boost (effective) / penalty (ineffective) |
| Writes | Staging Canary | Ineffective invariants for variant generation |
| Writes | Near-Miss Cache | Missed patterns → near-miss registration |
| Writes | Adaptive Review | Post-incident review trigger |
| Writes | Appeal & Resolution | Incident disposition (for appeal context) |

## Constraints

- Clearance requires human declaration unless `auto_resolve.enabled: true`.
- Threshold restore is to pre-incident baseline, not to zero or to any intermediate value.
- Suppression window applies to alerts only, not to enforcement. Invariants still evaluate during suppression — they just don't generate notifications.
- Post-incident classification is optional but strongly recommended. Without it, the system restores baseline but learns nothing.
- Auto-resolve produces no learning signals. If the goal is to learn from incidents, someone must classify the invariants.

## Acceptance criteria

- [ ] Resolution event triggers threshold restore within one evaluation cycle.
- [ ] Pre-incident thresholds match restored thresholds (verified by diff).
- [ ] Chronicity detection fires at `max_resolution_time`.
- [ ] Second-level escalation fires at `2 × max_resolution_time`.
- [ ] Effective invariants receive fitness boost (verified in Evolution log).
- [ ] Ineffective invariants receive fitness penalty.
- [ ] Missed patterns appear in Near-Miss Cache.
- [ ] Suppression window suppresses notifications but not enforcement.
- [ ] Auto-resolve (when enabled) restores thresholds but produces no classification signals.
- [ ] Full incident lifecycle logged: open → (escalate) → resolve → archive.
