# Data enrichment pipeline

`database-metier/` is a frozen source: all enrichment goes through the
generators in `tool/` and ends up in `assets/database-enrichment/`,
which is imported at application startup (the import is skipped if the files
have not changed). Each value produced cites its source; the application's
"Sources des données" (Data sources) page lists the sources and licences.

## Regenerate

```bash
bash tool/fetch_open_sources.sh                 # open datasets → tool/.cache/
dart run tool/generate_ciqual_enrichment.dart    # Ciqual 2025 (ciqual/ directory)
dart run tool/generate_usda_enrichment.dart      # USDA FDC + calculated composition
dart run tool/generate_allergen_enrichment.dart  # allergens (EU Annex II)
dart run tool/generate_corpus_pairings.dart      # Escoffier 1907 pairings
dart run tool/generate_metier_enrichment.dart    # pH, portions, retention factors, profiles, pairings
```

Order matters: the domain-specific generator reads the outputs from the previous generators.

## Curated data (`tool/data/`)

| File | Role |
|---|---|
| `ciqual_aliases.csv` | explicit Ciqual matches (`equivalent`, `proxy`, `none` to prevent an incorrect name match) |
| `usda_aliases.csv` | ingredients missing from Ciqual → USDA FoodData Central food |
| `composition_formulas.csv` | base preparations (roux, mirepoix…) and pure substances, calculated |
| `usda_portions_map.csv` | USDA portion selected per ingredient (density, item, clove, sprig…) |
| `fda_ph_2007.csv`, `fda_ph_map.csv` | FDA pH list and manual matching |
| `rf6_map.csv` | pair (group, cooking method) → USDA retention categories |
| `corpus_lexicon.csv`, `corpus_pairings.csv` | 1907 English lexicon and observed pairings |
| `allergen_rules.csv`, `allergen_overrides.csv` | allergen rules and corrections |
| `culinary_units.csv`, `physchem_rules.csv`, `flavor_profiles.csv`, `process_factors.csv`, `culinary_pairings.csv` | internal rules and curation (estimates are identified as such in the application) |
