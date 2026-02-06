# Domain Parameters

status: draft v0.2  
purpose: single reference for domain-specific defaults across all protocols

---

## Domains

LMV defines six artifact domains. Each domain has different threat profiles, error costs, and operational tempos.

| Domain | ID | Typical artifacts | Threat profile |
|--------|----|-------------------|---------------|
| Container | `container` | OCI images, Helm charts, SBOM | Fast-moving, high-volume, CI/CD integrated |
| Financial Technology | `fintech` | Transaction schemas, API specs, compliance docs | High-value, regulated, low tolerance for FP/FN |
| Firmware | `firmware` | Binary images, update packages, boot configs | Slow-moving, high-impact, hard to patch |
| AI/ML | `ai_ml` | Model weights, training configs, data manifests | Emerging, fast-evolving, novel attack surface |
| Cryptographic | `crypto` | Key material, certificates, algorithm configs | High-value, low-volume, catastrophic if wrong |
| Document | `document` | Legal, regulatory, configuration files | Slow-moving, high-trust, human-reviewed |

---

## Error Cost Framework defaults

| Domain | C_fp | C_fn | Default mode | Rationale |
|--------|------|------|-------------|-----------|
| container | 1.0 | 3.0 | fail-closed | FN more costly: compromised image in prod |
| fintech | 2.0 | 5.0 | fail-closed | Both costly; FN catastrophic (financial loss) |
| firmware | 0.5 | 10.0 | fail-closed | FP cheap (delay); FN catastrophic (bricked devices) |
| ai_ml | 1.0 | 3.0 | fail-closed | Emerging domain; conservative default |
| crypto | 1.0 | 20.0 | fail-closed | FN catastrophic (key compromise) |
| document | 2.0 | 1.0 | fail-open | FP costly (blocks legitimate work); FN low-impact |

---

## Invariant Lifecycle defaults

| Domain | Experimental duration | Quarterly offset | Deprecation sunset |
|--------|----------------------|-----------------|-------------------|
| container | 14d | Q+15 days | 30d |
| fintech | 7d | Q+5 days | 30d |
| firmware | 30d | Q+15 days | 60d |
| ai_ml | 14d | Q+15 days | 30d |
| crypto | 7d | Q+5 days | 30d |
| document | 30d | Q+30 days | 60d |

---

## Invariant Evolution defaults

| Domain | fitness_window | ground_truth_timeout | min_verdicts | flag_threshold | promote_threshold |
|--------|---------------|---------------------|-------------|---------------|-------------------|
| container | 30d | 7d | 50 | 0.3 | 0.8 |
| fintech | 14d | 24h | 100 | 0.4 | 0.85 |
| firmware | 90d | 30d | 20 | 0.3 | 0.8 |
| ai_ml | 30d | 7d | 50 | 0.3 | 0.8 |
| crypto | 14d | 24h | 50 | 0.4 | 0.85 |
| document | 90d | 30d | 30 | 0.2 | 0.75 |

---

## Staging Canary defaults

| Domain | variants_per_cycle | max_cycles | dark_zone_days | light_zone_days | ε (convergence) | Total time (typical) |
|--------|-------------------|------------|---------------|----------------|-----------------|---------------------|
| container | 5 | 3 | 3 | 7 | 0.05 | ~30d |
| fintech | 3 | 5 | 2 | 5 | 0.03 | ~35d |
| firmware | 3 | 3 | 7 | 14 | 0.05 | ~63d |
| ai_ml | 5 | 3 | 3 | 7 | 0.05 | ~30d |
| crypto | 3 | 5 | 2 | 5 | 0.03 | ~35d |
| document | 3 | 2 | 7 | 14 | 0.08 | ~42d |

---

## Near-Miss Cache defaults

| Domain | default_factor | half_life | ttl | min_threshold_ratio | shadow_threshold |
|--------|---------------|-----------|-----|--------------------|-----------------| 
| container | 0.85 | 60d | 180d | 0.50 | 0.85 |
| fintech | 0.80 | 30d | 90d | 0.60 | 0.80 |
| firmware | 0.85 | 90d | 365d | 0.50 | 0.85 |
| ai_ml | 0.85 | 60d | 180d | 0.50 | 0.85 |
| crypto | 0.80 | 30d | 90d | 0.60 | 0.80 |
| document | 0.90 | 90d | 365d | 0.40 | 0.90 |

---

## Active Resolution defaults

| Domain | max_resolution_time | suppression_window | auto_resolve | fitness_boost | fitness_penalty |
|--------|--------------------|--------------------|-------------|--------------|----------------|
| container | 7d | 24h | yes | +0.1 | -0.15 |
| fintech | 3d | 4h | no | +0.15 | -0.2 |
| firmware | 30d | 72h | yes | +0.1 | -0.1 |
| ai_ml | 7d | 24h | yes | +0.1 | -0.15 |
| crypto | 3d | 4h | no | +0.15 | -0.2 |
| document | 14d | 48h | yes | +0.05 | -0.1 |

---

## Adaptive Review defaults

| Domain | quarterly_offset | near_miss_spike_n | near_miss_spike_window | fp_spike_ratio | min_sla |
|--------|-----------------|-------------------|----------------------|----------------|---------|
| container | Q+15 days | 10 | 7d | 2.0× | 24h |
| fintech | Q+5 days | 5 | 3d | 1.5× | 4h |
| firmware | Q+15 days | 5 | 30d | 2.0× | 72h |
| ai_ml | Q+15 days | 10 | 7d | 2.0× | 24h |
| crypto | Q+5 days | 5 | 3d | 1.5× | 4h |
| document | Q+30 days | 10 | 30d | 3.0× | 72h |

---

## Domain tempo profiles

Summary view: how fast each domain operates.

| Domain | Threat tempo | Deployment tempo | Review tempo | Tolerance for delay |
|--------|-------------|-----------------|-------------|-------------------|
| container | Hours–days | Minutes–hours | Days–weeks | Low |
| fintech | Hours–days | Hours–days | Hours–days | Very low |
| firmware | Weeks–months | Weeks–months | Weeks–months | High |
| ai_ml | Days–weeks | Hours–days | Days–weeks | Medium |
| crypto | Days–weeks | Days–weeks | Hours–days | Very low |
| document | Months | Weeks–months | Months | High |

---

## Adding a new domain

To add a domain:

1. Define the domain in this file with all parameter tables.
2. Specify C_fp / C_fn in Error Cost Framework.
3. Set defaults for all 5 adaptive protocols.
4. Document the rationale for parameter choices.
5. Run acceptance criteria for each protocol with the new domain defaults.

New domains are added via pull request and require review. Default parameters should be conservative (high C_fn, low thresholds) until operational data is available.
