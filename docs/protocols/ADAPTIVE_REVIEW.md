# Adaptive Review Cadence

status: draft v0.2  
layer: adaptive  
answers: when should invariants be reviewed outside the quarterly schedule?

---

## Problem

The Invariant Lifecycle specifies quarterly review of all active invariants. This has two failures:

1. Too slow. A supply chain CVE published on Monday cannot wait until the next quarterly review. By then, the kairos window has closed — the vulnerability has been exploited or patched, and the invariant review is either too late or irrelevant.

2. Too broad. Reviewing all invariants quarterly wastes effort on invariants unaffected by current threats. A firmware invariant doesn't need review because a container CVE was published.

## Mechanism

Adaptive Review adds event-triggered reviews on top of the existing quarterly baseline. Triggered reviews are scoped: only affected invariants are reviewed, and review depth matches signal severity.

### Two modes

| Mode | Trigger | Scope | Cadence |
|------|---------|-------|---------|
| Baseline | Calendar | All active invariants | Quarterly (unchanged from v0.1) |
| Event-triggered | Specific event | Affected invariants only | On-demand, within SLA |

Baseline mode is never replaced. It is the safety net. Event-triggered mode adds responsiveness on top.

### Trigger events

| Trigger | Source | Example |
|---------|--------|---------|
| `incident` | Active Resolution | Post-incident review of involved invariants |
| `cve` | Threat intelligence feed | CVE-2026-XXXX affects container signing |
| `near_miss_spike` | Near-Miss Cache | 12 near-misses in 5 days for same family |
| `fp_spike` | Invariant Evolution | FP rate doubled in 7 days for invariant family |
| `threat_intel` | External advisory | CNCF advisory on new attack vector |
| `manual` | Operator | Human decides review is needed |

### Trigger event schema

```yaml
review_trigger:
  id: string
  timestamp: RFC3339
  trigger_type: incident | cve | near_miss_spike | fp_spike | threat_intel | manual
  trigger_reference: string            # incident_id, CVE-ID, advisory URL, etc.
  domain: string
  affected_families: string[]          # invariant families in scope
  signal_intensity: low | medium | high | critical
  source: string                       # who/what generated the trigger
```

### Signal intensity → review depth

| Intensity | Review depth | SLA | Scope | Example trigger |
|-----------|-------------|-----|-------|----------------|
| `low` | Threshold check | Next quarterly | Queue only | Informational advisory, unrelated CVE |
| `medium` | Full review | 7 days | Affected families | CVE in adjacent scope, FP rate 1.5× |
| `high` | Full review + evolution | 72 hours | Affected families + neighbors | CVE in direct scope, incident resolved |
| `critical` | Immediate + evolution | 24 hours | Affected families + neighbors + domain | Active exploitation, critical incident |

### Review depth levels

Threshold check:
- Verify C_fp / C_fn still appropriate for affected invariants.
- Check Near-Miss Cache for recent adjustments.
- Check fitness scores from Invariant Evolution.
- Duration: hours. Primarily automated with human sign-off.

Full review:
- Everything in threshold check, plus:
- Verify invariant logic against the triggering event. Does the invariant cover this case?
- Check for gaps: is there a scenario the trigger reveals that no invariant covers?
- Check for staleness: has the invariant's context changed?
- Duration: days. Requires human analysis.

Full review + evolution:
- Everything in full review, plus:
- If gaps found: propose new invariant (enters Invariant Lifecycle).
- If invariant underperforming: enter Staging Canary with new variants.
- If thresholds wrong: adjust via Error Cost Framework.
- Duration: days to weeks. Involves Staging Canary cycles.

### Scope determination

"Affected families" is determined by:

1. Direct match. Invariant family tag matches trigger scope.
2. Artifact type overlap. Invariants covering the same artifact type as the trigger.
3. Domain match. All invariants in the same domain (for critical only).

"Neighbors" (for high/critical) adds:

4. Adjacent families. Families sharing ≥ 1 scope tag with affected families.

### Review tracking

```yaml
accelerated_review:
  trigger_id: string                   # links to review_trigger
  started_at: RFC3339
  sla_deadline: RFC3339
  review_depth: threshold_check | full_review | full_review_evolution
  reviewer: string
  invariants_reviewed: string[]
  
  outcome:
    disposition: no_change | threshold_adjusted | invariant_modified | new_invariant_proposed | invariant_deprecated
    changes:                             # list of changes made
      - invariant_id: string
        change_type: string
        before: string
        after: string
    notes: string
  
  completed_at: RFC3339
  met_sla: boolean
```

### SLA enforcement

- SLA is measured from trigger timestamp to review completion.
- If SLA is breached: escalate to next-level operator.
- SLA breach does not auto-change anything — it is a notification.
- SLA metrics are tracked for operational reporting.

### Interaction with quarterly baseline

Quarterly review still runs on schedule. If an event-triggered review already covered an invariant family within the current quarter, the quarterly review may skip that family (operator discretion, not automatic).

Quarterly review remains the safety net. It catches:

- Invariants that had no events (and therefore no triggered reviews).
- Slow drift that no single event surfaced.
- Domain-wide context changes (regulatory, ecosystem, architectural).

## Domain defaults

| Domain | quarterly_offset | near_miss_spike_n | near_miss_spike_window | fp_spike_ratio | min_sla |
|--------|-----------------|-------------------|----------------------|----------------|---------|
| container | Q+15 days | 10 | 7d | 2.0× | 24h |
| fintech | Q+5 days | 5 | 3d | 1.5× | 4h |
| firmware | Q+15 days | 5 | 30d | 2.0× | 72h |
| ai_ml | Q+15 days | 10 | 7d | 2.0× | 24h |
| crypto | Q+5 days | 5 | 3d | 1.5× | 4h |
| document | Q+30 days | 10 | 30d | 3.0× | 72h |

`quarterly_offset`: days after quarter start when baseline review runs.  
`near_miss_spike_n`: count of near-misses within window to trigger spike.  
`fp_spike_ratio`: FP rate multiplier over 30-day rolling average to trigger spike.  
`min_sla`: minimum SLA for critical events in this domain.

## Configuration

```yaml
adaptive_review:
  enabled: true
  quarterly_offset_days: 15
  
  spike_detection:
    near_miss:
      count: 10
      window: 7d
    fp_rate:
      ratio: 2.0
      baseline_window: 30d
  
  sla:
    low: null                          # queued for quarterly
    medium: 7d
    high: 72h
    critical: 24h
  
  escalation_on_sla_breach: true
  skip_quarterly_if_recent_review: true # operator discretion
  review_log_retention: 730d
  
  threat_feeds:                        # configurable threat intelligence sources
    - name: nvd
      type: cve
      url: "https://nvd.nist.gov/feeds"
      poll_interval: 1h
    - name: github_advisory
      type: cve
      url: "https://github.com/advisories"
      poll_interval: 1h
    - name: osv
      type: cve
      url: "https://osv.dev"
      poll_interval: 1h
```

## Integration

| Direction | Protocol | Signal |
|-----------|----------|--------|
| Reads | Active Resolution | Incident resolved → post-incident review trigger |
| Reads | Near-Miss Cache | Spike detection → review trigger |
| Reads | Invariant Evolution | FP rate spike → review trigger |
| Reads | External feeds | CVEs, advisories → review trigger |
| Writes | Staging Canary | Full review + evolution → enter staging |
| Writes | Invariant Lifecycle | Review outcome → modify, deprecate, or propose |
| Writes | Error Cost Framework | Threshold adjustments from review |

## Constraints

- Quarterly baseline is never removed. Event-triggered mode is additive.
- Review scope is limited to affected invariants. Triggered reviews do not review the entire invariant set.
- SLA breach is a notification, not an action. The system does not auto-change invariants because a review was late.
- Threat feed integration is optional. The system works without external feeds — other trigger types still function.
- Review depth matches signal intensity. A low-severity trigger does not get a full review + evolution.

## Acceptance criteria

- [ ] Event trigger generates review within SLA for each severity level.
- [ ] Review scope limited to affected families (verified by audit: non-affected invariants not touched).
- [ ] Review depth matches signal intensity (threshold_check for low, full for medium, full+evolution for high/critical).
- [ ] Quarterly baseline runs on schedule regardless of triggered reviews.
- [ ] SLA breach generates escalation notification.
- [ ] All triggered reviews logged with trigger, scope, outcome, and SLA compliance.
- [ ] Spike detection fires at configured thresholds (near-miss count, FP ratio).
- [ ] Threat feed integration works with at least one feed (or gracefully degrades without feeds).
