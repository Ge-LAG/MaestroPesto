# Registry schema — Phase 1

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## Canonical identifier

`ingredient_id` = `ING-<DOMAIN>-<FAM>-<NNNNNN>`

- DOMAIN ∈ {PLANT, ANIMAL, MARINE, FUNGUS, DAIRY, TECH, BEV, COND, FERMENT, MIX}
- FAM = ASCII slug (max 12 chars) for the family/ingredient
- NNNNNN = 6-digit counter, never reused

Stability: an identifier is never reissued after retirement. Any change in identity
creates a new row (recorded in `ingredient_merge_log.csv`).

## Separator characters

- CSV separator: comma `,`
- Multivalued field separator: pipe `|`
- Encoding: UTF-8 without BOM
- Newline : LF (`\n`)

## Columns (normalised excerpt)

| column | type | description |
|---|---|---|
| ingredient_id | string | Unique canonical identifier (PK). |
| canonical_name_fr | string | Canonical French name. |
| canonical_name_en | string | Canonical English name. |
| aliases_fr | string\|pipe | French aliases separated by `|`. |
| aliases_en | string\|pipe | English aliases separated by `|`. |
| scientific_name | string | Latin binomial name (empty if not applicable). |
| kingdom_or_origin | string | `Plantae`, `Animalia`, `Fungi`, `Minéral`, `Synthétique`, `(multi)`. |
| category_level_1 | string | Plant / Animal / Beverage / Condiment / Technical ingredient / Ferment / Preparation (French labels: Végétal / Animal / Boisson / Condiment / Ingrédient technique / Ferment / Préparation). |
| category_level_2 | string | Main subcategory. |
| category_level_3 | string | Fine-grained subcategory. |
| source_organism | string | Organism or mixture of organisms (e.g. “Œuf/Huile/Moutarde”, egg/oil/mustard). |
| anatomical_part | string | Anatomical part used. |
| ingredient_class | string | Culinary class. |
| raw_or_intermediate | enum | `raw` \| `intermediate`. |
| processing_state | string | Processing state (fresh, dried, fermented, etc.). |
| physical_form | string | Physical form. |
| fermented | bool | `true`/`false`. |
| dried | bool | `true`/`false`. |
| smoked | bool | `true`/`false`. |
| roasted | bool | `true`/`false`. |
| concentrated | bool | `true`/`false`. |
| alcoholic | bool | `true`/`false`. |
| generic_abv_range | string | ABV range for alcoholic beverages. |
| country_or_region_relevance | string | Relevant origin (generic). |
| foodon_id | string | FoodOn identifier (CC BY 4.0). |
| langual_ids | string | LanguaL identifiers (pipe-separated). |
| foodex2_code | string | FoodEx2 code. |
| ciqual_ids | string | CIQUAL code(s) (pipe-separated). |
| usda_fdc_ids | string | USDA FDC identifier(s). |
| other_external_ids | string | Other identifiers (DBpedia, Wikidata). |
| allergen_tags | string | Allergens (EU 1169/2011). |
| regulatory_notes | string | Regulatory notes. |
| source_refs | string\|pipe | Referenced sources (pipe-separated). |
| confidence | float [0-1] | Internal confidence score. |
| review_status | string | `curated` \| `to_review` \| `rejected`. |
| notes | string | Free-text notes. |

## Quality conventions

- No brands, SKUs, or finished products: see `excluded_items.csv`.
- No invented values: missing values = empty field.
- Every row must have `ingredient_id`, `canonical_name_fr`, and `category_level_1`.

## Automated validation rules (QA)

1. Uniqueness of `ingredient_id` (PK).
2. `canonical_name_fr` non-empty for 100% of rows.
3. `category_level_1` ∈ {végétal, animal, fungi, algue, ingredient technique, boisson, condiment, ferment, préparation}.
4. No commercial brands: simple regex against a list of known suffixes/brands.
5. At least one external reference (FoodOn/LanguaL/CIQUAL/USDA/FoodEx2) for ≥ 70% of rows.
6. UTF-8 compliance, comma separator.
7. No exact duplicate of the tuple `(canonical_name_fr, processing_state, source_organism)`.
