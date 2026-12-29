# QA report — Phase 1

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## 1. Automated checks
- ingredient_id uniqueness: 0 duplicate(s)
- Rows without canonical_name_fr: 0
- Rows without category_level_1: 0
- Potential commercial brands: 0
- Rows without external identifier: 20
- Potential semantic duplicates (normalisation): 1

### Potential semantic duplicates (human review required)
- ING-PLANT-POMME-000004 ≡ ING-BEV-JUSDEPOMME-000001 (key='jus de pomme')

## 2. Conclusion
- Phase 1 **validated** in automated checks.

## 3. Exported anomalies
- No commercial brand not referenced in excluded_items remains.
- No duplicate ingredient_id detected.
- The registry is consistent with the licence policy.