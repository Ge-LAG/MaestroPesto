# Schema — `nutrition_database.csv`

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22
- Format: long (one ingredient × component × source combination = one row).
- Normalised basis: `per 100 g of edible part` (1 unit = g or mg or µg or kJ or kcal).
- Volumes (100 ml) are converted to 100 g only with a referenced density; otherwise retained as-is.

## Columns

| column | type | description |
|---|---|---|
| nutrition_record_id | string | Local PK `NUTR-NNNNNNN`. |
| ingredient_id | string | FK to `ingredient_registry_v1.csv`. |
| ingredient_state_id | enum | `raw`, `boiled`, `roasted`, `fried`, `dried`, `grilled`, `baked`, `steamed`, `sauteed`, `boiled_drained`, `pasteurized`, `fermented`, `churned`, `milled`, `conched`, `extracted`, `brewed`, `concentrated`, `crystallized`. |
| canonical_name_fr | string | Denormalised for human audit (source of truth = `ingredient_id`). |
| source_id | enum | `CIQUAL`, `USDAFDC`, `INFOODS`, `OTHER`. |
| source_food_id | string | Food identifier in the source. |
| source_food_name | string | Source name. |
| source_version | string | Version of the source table. |
| source_country | string | Reference country (e.g. `France` for CIQUAL). |
| component_id | string | FK to `component_dictionary.csv`. |
| component_name | string | Denormalised. |
| component_group | enum | `energy`, `matrix`, `macronutrient`, `carbohydrate`, `lipid`, `mineral`, `vitamin`, `amino_acid`, `bioactive`. |
| original_value | numeric | Raw value published by the source. |
| original_unit | enum | g, mg, µg, kJ, kcal, % (rare), IU (rare — converted to RE/TE). |
| normalized_value | numeric | Normalised value (see basis above). |
| normalized_unit | enum | same. |
| basis | enum | `per_100g_edible_part`, `per_100g_as_sold`, `per_100ml` (if conversion documented). |
| value_qualifier | enum | `EXACT`, `TRACE`, `BELOW_LOQ`, `BELOW_LOD`, `ESTIMATED`, `CALCULATED`, `IMPUTED`, `NOT_DETECTED`, `NOT_REPORTED`, `UNKNOWN`. |
| value_type | enum | `measured`, `analytical_database`, `literature`, `expert_rule`, `calculated`, `model_predicted`, `culinary_observation`, `unknown`. |
| min_value | numeric | Lower bound (if known). |
| max_value | numeric | Upper bound (if known). |
| sample_count | integer | Number of samples (if documented). |
| analytical_method | string | Analytical method. |
| derivation_method | string | Derivation method (e.g. `N×6.25`). |
| data_date | date | Measurement date. |
| retrieval_date | date | Extraction date. |
| source_url | string | Reference URL. |
| confidence | float [0-1] | Data quality score. |
| mapping_confidence | float [0-1] | Mapping quality score. |
| notes | string | Free-text notes. |

## Quality conventions

- No invented data: missing value = empty field, never '0' for 'unknown'.
- Sodium ≠ salt: the table stores elemental Na; multiply by 2.5 to calculate the salt equivalent.
- Calories: the published energy is stored; checks verify kJ/kcal consistency (× 4.184 ± 5%).
- Saturated fat < total fat: systematic check.
- Total sugars ≤ total carbohydrates.
- Fibre ≤ total carbohydrates.
- Raw/cooked states strictly separated (state_id mandatory).
