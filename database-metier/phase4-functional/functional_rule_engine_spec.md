# Rule engine specification — Phase 4

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## Overview

The rule engine applies the `interaction_rules.csv` dataset to a given formulation
(composition + process sequence) to predict functional behaviour.

## Input

```json
{
  "ingredients": [
    {"ingredient_id": "...", "quantity_g": 100, "state": "..."}
  ],
  "process_sequence": [
    {"op_id": "...", "T_C": ..., "duration_min": ..., ...}
  ],
  "target_properties": [
    "viscosity", "gel_firmness", "stability", "color", "aroma"
  ]
}
```

## Algorithm (concept)

1. Resolve the functional components present from `functional_ingredients.csv` × `functional_components.csv`.
2. For each rule applicable to the set of components :
   - Check `ingredient_constraints`, `composition_constraints` (calculated from the masses).
   - Check `process_constraints` (T, duration, order).
   - Check `ph_min/max`, `aw_min/max`, `shear_constraints`.
   - If all conditions match, apply `predicted_effect` with `effect_magnitude`.
3. Accumulate the effects while handling conflicts (e.g. 2 contradictory rules).
4. Calculate the aggregate confidence score :
   - rule confidence * component mapping confidence * process mapping confidence.
5. Identify `OUT_OF_DOMAIN` situations and significantly decrease the score.

## Output (concept)

```json
{
  "predictions": [
    {"property": "gel_firmness", "value": 1.2, "unit": "N", "confidence": 0.85, "rule_id": "..."}
  ],
  "risks": [
    {"type": "syneresis", "severity": "medium", "rule_id": "..."}
  ],
  "mechanisms": [
    {"ingredient_ids": [...], "mechanism": "...", "explanation": "..."}
  ],
  "suggested_adjustments": [
    {"action": "increase sugar", "expected_effect": "...", "rule_id": "..."}
  ],
  "confidence": 0.85,
  "out_of_domain": [],
  "evidence_refs": [...]
}
```

## Versioning

- `score_method_version` in `interaction_rules.csv` allows rules with different versions to coexist.
- The engine MUST always specify the version used in its output.

## Acknowledged limitations (v1)

- No ML: purely expert + documented physicochemical rules.
- No CFD simulation: kinetics are captured by semi-empirical models.
- No food safety recommendation: a dedicated layer is planned.
