# non-goals

## purpose

explicit documentation of what LMV does not try to do.

items here are intentional exclusions, not oversights.
clarity about non-goals prevents scope creep and sets accurate expectations.

---

## general non-goals

### identity verification

LMV does not verify identity.

that's the job of PKI, Sigstore/Fulcio, SPIFFE, and similar systems.

we assume identity is already verified by the time LMV runs.

### provenance verification

LMV does not verify provenance.

that's the job of SLSA, in-toto, GUAC, and similar systems.

we assume provenance is tracked separately.

### integrity verification

LMV does not verify integrity.

that's the job of checksums, merkle trees, Rekor, and similar systems.

we assume integrity is verified at appropriate points.

### authorization

LMV does not make authorization decisions.

that's the job of OPA, Cedar, Rego, and similar policy engines.

LMV runs before authorization to verify semantic integrity.

### key management

LMV does not manage signing keys.

that's the job of HSM, KMS, Vault, and similar systems.

we assume keys are managed securely.

### threat intelligence

LMV does not provide threat intelligence.

we provide invariant definitions based on known failure modes.

threat intelligence feeds may inform invariant updates, but that's a separate concern.

### incident response

LMV does not perform incident response.

we provide blocking, logging, and post-incident signaling. investigation and remediation are separate processes.

### compliance certification

LMV does not certify compliance.

we provide evidence (audit logs, verdicts) that may support compliance programs.

compliance determination is a separate process.

### replacing human judgment

LMV does not replace human judgment.

we provide automated checks. humans configure invariants, review appeals, classify incidents, and make final decisions.

the appeal and resolution protocol explicitly includes human review.

### deployment decisions

LMV does not make deployment decisions.

it produces verdicts. orchestrators act on them.

### security guarantees

LMV does not guarantee security.

it reduces the semantic gap between identity/provenance/integrity and intent. residual risk remains.

---

## adaptive layer non-goals (v0.2)

### invariant evolution is not machine learning

invariant evolution uses parametric variation and fitness-based selection. it is not:

- neural network-based anomaly detection
- reinforcement learning on verdict outcomes
- unsupervised clustering of artifact features
- any form of model training

variant generation is deterministic: same parent + same perturbation = same variant. the "intelligence" is in the selection (which variant performs best), not in the generation.

rationale: ML-based detection belongs at a different layer and introduces different failure modes (adversarial ML, training data poisoning, concept drift). invariant evolution is deliberately simpler: vary parameters, measure fitness, select winners.

### near-miss cache does not create invariants

the near-miss cache adjusts thresholds of existing invariants. it cannot:

- create new invariants
- modify invariant logic (match patterns, scope, fields)
- promote a near-miss into a full invariant
- persist beyond its TTL without re-triggering

if a near-miss pattern should become a full invariant, a human must propose it through the invariant lifecycle.

rationale: automatic rule creation from near-misses risks runaway false positives. threshold adjustment is reversible (decays to baseline). rule creation is not.

### active resolution does not replace human judgment for incidents

active resolution automates threshold restoration and downstream signaling. it does not:

- declare incidents resolved (unless `auto_resolve: true`, which produces no learning)
- classify invariants as effective/ineffective (that requires human or confirmed evidence)
- override operator decisions about incident status
- determine root cause

post-incident classification fields are optional. if they are empty, the system still restores baseline but produces no learning signals. learning requires human input.

rationale: automated incident classification is error-prone and high-stakes. the cost of misclassifying an effective invariant as ineffective (and sending it to staging) exceeds the cost of asking a human to fill in three fields.

### adaptive review does not eliminate quarterly review

event-triggered reviews are additive. they do not:

- replace the quarterly baseline review
- skip invariants that had no triggering events (those still get quarterly review)
- override the quarterly review schedule

if an event-triggered review covered a family this quarter, the quarterly review may skip that family at operator discretion. this is not automatic.

rationale: quarterly review catches slow drift and context changes that no single event surfaces. it is the safety net for everything the event-triggered system misses.

### staging canary shadow mode must not affect enforcement

shadow mode evaluation has zero enforcement side-effects. shadow verdicts:

- are never acted on (no blocks, no warnings, no alerts)
- do not affect the enforcement verdict for the same artifact
- do not modify any pipeline state
- do not trigger any downstream protocol action (except logging)

if shadow mode cannot guarantee zero enforcement side-effects, staging canary must not be enabled.

rationale: shadow mode that leaks into enforcement is worse than no shadow mode. it produces verdicts from untested variants on production traffic. the entire value of staging depends on the enforcement isolation guarantee.

---

## why document non-goals

1. prevents feature creep into areas where better solutions exist
2. sets accurate expectations for adopters
3. clarifies integration points with other systems
4. guides development prioritization
5. supports the principle of doing one thing well
