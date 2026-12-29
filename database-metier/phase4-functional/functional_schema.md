# Schema — Phase 4 (functional & processing)

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## Tables

### `functional_components.csv`
Ontology of functional components (proteins, polysaccharides, lipids, small molecules).

### `functional_ingredients.csv`
Intrinsic properties of an ingredient in a given state. Format: an ingredient can have
several rows (one per state).

### `process_operations.csv`
Catalogue of applicable unit operations.

### `interaction_rules.csv`
Physicochemical rules with domain of applicability, operating conditions and outputs.

### `experimental_validation_cases.csv`
Experimental cases used to test and calibrate the rules.

## Conventions

- A rule **always** has an `applicability_domain`. If the system goes outside the domain,
  status is `OUT_OF_DOMAIN` and confidence is greatly reduced.
- The order of incorporation is represented by `order_constraints`.
- Units are explicit (g, mg, %, etc.).
- Missing values remain empty (never '0' for 'unknown').

## QA validations

- At least 1 reference per rule (`source_refs` non-empty).
- `confidence` within [0, 1].
- No hidden extrapolation: field `extrapolation_allowed`.
- Referenced components must exist in `functional_components.csv`.
