# MaestroPesto — Domain knowledge base (database-metier)

Incremental, traceable construction of the domain knowledge base for the
MaestroPesto culinary R&D formulation engine, in accordance with the
"demonstrably exhaustive" doctrine described in
`databases-construction-prompts/00_MASTER_ORCHESTRATION.md`.

## Overview

4 phases executed in the defined chronological order:

| Phase | Folder | Role | Main record counts |
|---|---|---|---|
| 1 | `phase1-referentiel/` | Master ingredient registry | 603 ingredients |
| 2 | `phase2-nutrition/` | Harmonised nutritional database | 751 rows, 64 mappings, 62 ingredients |
| 3 | `phase3-flavour/` | Sensory compatibility | 39 compounds, 4560 pairs, 5 higher-order interactions |
| 4 | `phase4-functional/` | Functional properties & processing | 40 components, 16 rules, 10 experimental cases |

Each phase produces a main deliverable + its audit files (schemas, confidence
methods, coverage, QA). All databases use the canonical identifier
`ingredient_id` produced in Phase 1 (`ingredient_registry_v1.csv` is frozen).

## Regeneration

Each phase is reproducible. Run in order:

```bash
python3 database-metier/phase1-referentiel/scripts/build_ingredient_registry.py
python3 database-metier/phase2-nutrition/scripts/build_nutrition_database.py
python3 database-metier/phase3-flavour/scripts/build_flavor_database.py
python3 database-metier/phase4-functional/scripts/build_functional_database.py
```

The scripts write to their respective phase directories.

## Global policy

- No commercial brands, SKUs, or finished products (handled in Phase 1).
- No invented data: a missing value = empty field.
- Licences validated before ingestion (see Phase 1 `DATA_SOURCE_REGISTER.csv`).
- Provenance at the level of each value (`source_id`, `source_food_id`).
- Separate `evidence_type` for measurement / analytical / literature / expert rule / calculation / prediction.
- Reproducible, documented `confidence ∈ [0, 1]`.
- Formalised confidence methods for each phase.
- Cross-validation QA at every phase.

## Common conventions

- **Encoding**: UTF-8 (no BOM).
- **CSV separator**: comma.
- **Multivalued fields**: pipe `|`.
- **Identifier**: `ING-<DOMAIN>-<FAM>-<NNNNNN>` (Phase 1).
- **Nutrition record**: `NUTR-NNNNNNN` (Phase 2).
- **Aroma compound**: name in UPPERCASE (Phase 3).
- **Rule**: `RULE-<FAM>-<NNN>` (Phase 4).
- **Process op**: `PROC-<NAME>` (Phase 4).

## Known limitations

- Nutritional coverage of 10% of ingredients: **documented incremental strategy**.
  The goal is to cover priority ingredients in depth first.
- Aroma coverage: 30 main ingredients (~5%) with rich profiles;
  the engine can extrapolate by compound/descriptor for the other ingredients.
- Phase 4: expert + physicochemical rules; ML and sensory calibration
  deferred.
- Databases independent of each other: the unification layer
  (final recommendation engine) will be developed later.

## Main sources

- FoodOn, LanguaL, FoodEx2 (ontologies)
- ANSES-CIQUAL (French nutrition data)
- USDA FoodData Central (US nutrition data)
- FlavorDB2, PubChem, ChEBI (aromas / chemistry)
- Food science literature: Damodaran, BeMiller, Phillips, McClements,
  O'Brien, Belitz, Lund, Srivastava/John.

See `phase1-referentiel/DATA_SOURCE_REGISTER.csv` for licence details.
