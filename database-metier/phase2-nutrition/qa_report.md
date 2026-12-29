# QA report — Phase 2

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## 1. Automated checks
- Nutrition rows: 751
- Ingredient↔source mappings: 64
- Registry ingredients with at least one nutritional data point: 62 (10.3%)
- Duplicates (ingredient_id, state, source, component_id): 0
- Ingredients missing from the registry: 0
- Components outside the dictionary: 0
- Negative values: 0
- Qualifiers outside vocabulary: 0
- Sodium > 200 mg/100g (naturally salty categories) : 6
- Sodium > 200 mg/100g (to be confirmed) : 0
- Cross-source conflicts detected (Δ>20%): 0

## 2. Conclusions
- Phase 2 **validated** in automated checks.
## 3. Anomaly details
- {'anomaly_type': 'high_sodium_known_high', 'record_id': 'NUTR-0000615', 'detail': 'Na > 200 mg/100g : consistent with category (ripened cheese / soy sauce / lard / mustard)'}
- {'anomaly_type': 'high_sodium_known_high', 'record_id': 'NUTR-0000625', 'detail': 'Na > 200 mg/100g : consistent with category (ripened cheese / soy sauce / lard / mustard)'}
- {'anomaly_type': 'high_sodium_known_high', 'record_id': 'NUTR-0000634', 'detail': 'Na > 200 mg/100g : consistent with category (ripened cheese / soy sauce / lard / mustard)'}
- {'anomaly_type': 'high_sodium_known_high', 'record_id': 'NUTR-0000658', 'detail': 'Na > 200 mg/100g : consistent with category (ripened cheese / soy sauce / lard / mustard)'}
- {'anomaly_type': 'high_sodium_known_high', 'record_id': 'NUTR-0000667', 'detail': 'Na > 200 mg/100g : consistent with category (ripened cheese / soy sauce / lard / mustard)'}
- {'anomaly_type': 'high_sodium_known_high', 'record_id': 'NUTR-0000737', 'detail': 'Na > 200 mg/100g : consistent with category (ripened cheese / soy sauce / lard / mustard)'}