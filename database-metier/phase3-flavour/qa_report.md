# QA report — Phase 3

- dataset_version: 1.0.0
- generated_at: 2026-08-22

## 1. Checks
- Compounds with zero odour threshold : 0
- Compounds with weight < 100 : 6
- Ingredients referenced in the database but missing from the registry : 0
- Self-referential pairs : 0 (excluded by design)
- Pairs with overall > 0.85 : 0

## 2. Conclusion
- Phase 3 delivered with documented methods.
- Initial weights marked as calibratable.
- All ingredients used exist in `ingredient_registry_v1.csv`.