# Confidence scoring method — Phase 2

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## Composite formula

```
confidence = w1*source_quality
           + w2*data_nature
           + w3*method_clarity
           + w4*sample_size_factor
           + w5*recency
           + w6*mapping_quality
```

where:

| Component | Scale | Description | Weight |
|---|---|---|---|
| source_quality | 0.5–1.0 | CIQUAL/USDA analytical = 1.0; INFOODS directory = 0.7; other = 0.6 | 0.30 |
| data_nature | 0.5–1.0 | `measured` = 1.0 ; `analytical_database` = 0.95 ; `calculated` = 0.7 ; `model_predicted` = 0.5 | 0.20 |
| method_clarity | 0.6–1.0 | Documented analytical method = 1.0; undocumented = 0.6 | 0.15 |
| sample_size_factor | 0.6–1.0 | n≥10 = 1.0 ; 3≤n<10 = 0.8 ; n<3 or not documented = 0.6 | 0.10 |
| recency | 0.5–1.0 | <5 years = 1.0 ; 5-10 years = 0.85 ; 10-20 years = 0.7 ; >20 years = 0.5 | 0.10 |
| mapping_quality | 0.4–1.0 | direct match (species+state+form) = 1.0; semantic but with conflicts = 0.6 | 0.15 |

All weights are normalised so the sum of weights = 1.0 and the final score ∈ [0, 1].

## Usage convention

- ≥ 0.90 : robust primary data; suitable for high-confidence use.
- 0.75–0.89 : reliable but imperfect; normal use.
- 0.50–0.74 : reasonable estimate or extrapolation; label as an estimate.
- 0.25–0.49 : weak information; provide substantial context.
- < 0.25 : do not use for strong recommendations.

## Special cases

- **Components reconstructed (by difference)** : e.g. `total carbohydrates = 100 - water - protein - fat - ash - alcohol`. Confidence is reduced via `data_nature = calculated`.
- **Components missing from the source** : qualifier = `NOT_REPORTED`, empty normalized_value.
- **Trace components** : qualifier = `TRACE`, normalized_value = 0, confidence ≥ 0.5.
