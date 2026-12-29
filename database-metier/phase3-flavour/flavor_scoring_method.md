# Scoring method — Phase 3 (sensory compatibility)

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## Overview

The sensory compatibility score for an ingredient combination
`C = {i1, i2, ..., in}` is a weighted combination of five dimensions:

```
score(C) =
  + w1 * pair_quality          # mean quality of pairs
  + w2 * sensory_balance        # taste balance
  + w3 * aromatic_bridge        # aroma family coverage
  + w4 * empirical_support      # empirical evidence (recipes, tradition)
  + w5 * contextual_fit         # consistency with culinary context
  - w6 * dominance              # penalty if one ingredient overwhelms the others
  - w7 * masking                # penalty for masking
  - w8 * uncertainty            # global uncertainty penalty
```

Initial weights (v1) :

| weight | value | rationale |
|---|---|---|
| w1 | 0.25 | pairs remain the foundation |
| w2 | 0.15 | balance is important to avoid monotony |
| w3 | 0.10 | aromatic bridge: enables handling 3-5 ingredients |
| w4 | 0.20 | empirical pairing: strong indication |
| w5 | 0.10 | context (sweet vs savoury vs cocktail) |
| w6 | 0.08 | dominance |
| w7 | 0.07 | masking |
| w8 | 0.05 | uncertainty |

Final score ∈ [0, 1]. Convention:
- ≥ 0.85 : excellent pairing, recommended
- 0.70–0.84 : good pairing
- 0.55–0.69 : average pairing
- 0.40–0.54 : questionable pairing
- < 0.40 : avoid

## Components

### pair_quality(C)

Mean pairwise scores across the pairs in C, weighted by the mapping score
(mapping_confidence) and Jaccard distance over aroma compounds.

### sensory_balance(C)

Coverage of 5 target sensory dimensions: sweet / sour / salty / bitter /
umami. Penalty if a single dimension exceeds 90% of the mean intensity or
if one dimension is entirely missing.

### aromatic_bridge(C)

Presence of one or more "aromatic bridges": ingredients that share
descriptors with at least 2 other members of C, promoting harmony.
Calculation: for each descriptor d, count how many ingredients in C exhibit
it strongly (≥ 0.7). Score = (number of descriptors shared by
≥ 2 ingredients) / (total number of distinct descriptors in C).

### empirical_support(C)

Presence of the combination in `pairwise_flavor_evidence.csv` or
`higher_order_flavor_evidence.csv` (exact or partial match). Score = max(observed_support).

### contextual_fit(C)

Consistency with the stated culinary context (`savory`, `sweet`, `beverage`,
`cocktail`, `bakery`, `sauce`, `fermented`, etc.). Heuristic for v1:
if all ingredients are typical of the context → 1.0; if 1 ingredient
is out of context → 0.6; if several → additional penalty.

### dominance_risk(C)

If a single ingredient exceeds 90% of the overall aroma profile (sum of
descriptors), apply a penalty proportional to its score and frequency.

### masking_risk(C)

If two ingredients share a dominant descriptor with very similar intensities
(risk of redundancy) OR one contains a compound that masks the aromas of
the other (e.g. capsaicin > 50 mg/100g in a delicate combination),
apply a penalty.

### uncertainty(C)

`1 - mean(mapping_confidence)`. The more uncertain the mapping, the greater the
penalty.

## Non-arbitrary weighting

The initial weights were chosen as a reasonable compromise, **but they
are marked as calibratable**. Future calibration will use:

- sensory panels (mean scores on a 9-point scale)
- aggregated user preferences
- reference culinary benchmarks
- ablation studies

## Versions

| version | date | changes |
|---|---|---|
| 1.0.0 | 2026-08-22 | Initial weights, calculation without ML. |

## Weighting and usage

The weights are NOT scientific: they are transparent heuristics.
Every recommendation from the engine must include:
- the confidence level
- empirical evidence (recipes, studies)
- a warning that the score is indicative, not a universal truth
