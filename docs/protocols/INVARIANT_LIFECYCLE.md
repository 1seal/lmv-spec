# invariant lifecycle protocol

## purpose

defines how rules are created, promoted, deprecated, and retired.

static rules become false-positive generators. what was valid yesterday may block legitimate operations tomorrow. invariants need a lifecycle.

## stages

### proposal

new invariant proposed.

triggers:
- failure mode identified
- threat model update
- incident response learning

requirements:
- evidence of failure mode or risk
- proposed rule definition
- expected fp/fn characteristics
- scope (which domains/contexts)

next stage: experimental

### experimental

warn-only mode to gather data.

duration: 7-30 days depending on traffic volume

behavior:
- evaluation runs
- results logged
- no blocking (warn only)

metrics collected:
- false positive rate
- false negative rate (if measurable)
- performance impact
- edge cases discovered

exit criteria:
- fp rate below threshold
- no critical issues discovered
- sufficient sample size

next stage: active (if criteria met) or rejected (if not)

### active

enforcing mode.

duration: until deprecated

behavior:
- evaluation runs
- blocking enabled
- appeals processed per appeal protocol

monitoring:
- ongoing fp tracking
- appeal rate
- override rate
- performance

review cadence: quarterly

triggers for review:
- fp rate exceeds threshold
- high appeal rate
- threat landscape change
- incident post-mortem

next stage: deprecated (if obsolete or problematic)

### deprecated

sunset period.

duration: 30 days

behavior:
- warn-only (no blocking)
- operators notified of pending removal
- migration guidance provided if replacement exists

purpose:
- allow operators to adjust
- catch any dependencies
- gather final feedback

next stage: retired

### retired

removed from enforcement.

behavior:
- no evaluation
- rule definition archived for audit
- historical data preserved

restoration:
- can be re-proposed if threat re-emerges
- follows standard proposal process

## governance

who proposes: research team, operators, incident response

who approves promotion to active: defined per deployment (typically requires quorum for production systems)

who initiates deprecation: research team with operator notification

who can restore: same as proposal

## versioning

rule sets are versioned.

format: semantic versioning

major: breaking changes to rule behavior
minor: new rules added
patch: rule definition fixes

changelog maintained for audit.

## configuration

```yaml
invariant_lifecycle:
  experimental_duration_days: 14
  deprecated_sunset_days: 30
  review_cadence_days: 90
  
  promotion_criteria:
    fp_rate_threshold: 0.01
    min_sample_size: 1000
    
  deprecation_triggers:
    fp_rate_threshold: 0.05
    appeal_rate_threshold: 0.10
```

## adaptive layer hooks (v0.2)

the following hooks are optional. the v0.1 lifecycle works standalone without them.

### experimental → staging canary

invariants entering "experimental" may be routed through the staging canary protocol for iterative variant selection. this replaces the single-pass warn-only period with dark/light zone cycles.

when enabled: proposals enter staging canary dark zone instead of (or in addition to) warn-only experimental.

### active → invariant evolution

invariants in "active" state are monitored by invariant evolution for fitness tracking. low-fitness invariants are flagged for variant generation or deprecation.

when enabled: fitness < flag_threshold triggers review or staging canary entry.

### review triggers → adaptive review

deprecation, promotion, and review transitions may be triggered by adaptive review based on external events (CVEs, incidents, near-miss spikes) in addition to the existing quarterly cadence.

when enabled: event-triggered review can accelerate the quarterly review cycle for affected invariants.

## relationship to other protocols

- appeal and resolution: high appeal rate may trigger invariant review
- error cost framework: informs fp/fn thresholds for promotion criteria
- degraded mode: invariant bugs may cause evaluation failures
- invariant evolution: fitness tracking feeds into promotion/deprecation decisions (v0.2)
- staging canary: iterative variant selection during experimental phase (v0.2)
- adaptive review: event-driven review cadence supplements quarterly review (v0.2)
- active resolution: post-incident learning may trigger invariant review or deprecation (v0.2)
- near-miss cache: threshold adjustments affect active invariant sensitivity (v0.2)
