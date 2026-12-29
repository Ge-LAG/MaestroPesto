# Confidence method — Phase 4

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## Composite formula (per rule)

```
rule_confidence = w1*evidence_quality
                + w2*literature_replication
                + w3*domain_coverage
                + w4*mechanism_clarity
```

where:

| Component | Range | Description | Weight |
|---|---|---|---|
| evidence_quality | 0.5-1.0 | `expert_rule_with_literature` = 1.0 ; `measured` = 0.95 ; `calculated` = 0.7 ; `model_predicted` = 0.5 | 0.40 |
| literature_replication | 0.6-1.0 | Number of studies confirming the rule | 0.25 |
| domain_coverage | 0.4-1.0 | % of the parameter range explored | 0.20 |
| mechanism_clarity | 0.6-1.0 | Documented physical/chemical mechanism | 0.15 |

## Convention

- ≥ 0.85 : solid rule, strong recommendation.
- 0.70–0.84 : reliable.
- 0.50–0.69 : to be confirmed.
- 0.25–0.49 : use with caution.
- < 0.25 : do not use.

## Propagation to predictions

```
prediction_confidence = mean(rule_confidence for matching_rules)
                     * mapping_confidence_ingredient
                     * mapping_confidence_process
```

If a rule is `OUT_OF_DOMAIN`, its `rule_confidence` is forced to 0.10 (and flagged).
