# Coverage report — Phase 4

- dataset_version: 1.0.0
- generated_at: 2026-08-22

## 1. Volumes
- Functional components : **40**
- Ingredients with documented properties : **18** / 771 (2.3%)
- Unit operations : **38**
- Interaction rules : **16**
- Experimental cases : **10**

## 2. Rules by family
- gelling: 5
- protein: 3
- emulsion: 2
- browning: 2
- starch: 2
- taste: 1
- safety: 1

## 3. Families of phenomena covered
- Gelation (HM/LM pectin, gelatin, agar)
- Emulsions (oil/water, lecithin, egg yolk)
- Foams (proteins)
- Maillard reaction and caramelisation
- Starch gelatinisation and retrogradation
- Protein coagulation (thermal and acid-induced)
- Water activity (safety)
- Salt/umami perception

## 4. Ingredient categories covered
- plant (`végétal`): 3 / 242 (1.2%)
- animal: 6 / 103 (5.8%)
- technical ingredient (`ingrédient technique`): 8 / 100 (8.0%)
- beverage (`boisson`): 1 / 73 (1.4%)
- condiment: 0 / 39 (0.0%)
- preparation (`préparation`): 0 / 16 (0.0%)
- culinary by-product (`sous-produit culinaire`): 0 / 9 (0.0%)
- fungi: 0 / 7 (0.0%)
- algae (`algue`): 0 / 7 (0.0%)
- ferment: 0 / 7 (0.0%)

## 5. Validation cases
- **EXP-MAYO-001** — F-MAYO-001 : Rapeseed oil (`Huile de colza`), Egg yolk (`Jaune d'œuf`), Dijon mustard (`Moutarde de Dijon`), White vinegar (`Vinaigre blanc`), Fine salt (`Sel fin`)
- **EXP-GEL-PEC-001** — F-PEC-001 : White sugar (`Sucre blanc`), HM pectin (`Pectine HM`), Citric acid (`Acide citrique`), Water (`Eau`)
- **EXP-CUSTARD-001** — F-CUSTARD-001 : Whole milk (`Lait entier`), Egg yolk (`Jaune d'œuf`), White sugar (`Sucre blanc`), Common wheat flour (`Farine de blé tendre`), Unsalted butter (`Beurre doux`)
- **EXP-MERINGUE-001** — F-MER-001 : Egg white (`Blanc d'œuf`), White sugar (`Sucre blanc`), Cream of tartar (`Crème de tartre`)
- **EXP-BREAD-001** — F-BREAD-001 : Common wheat flour (`Farine de blé tendre`), Water (`Eau`), Fine salt (`Sel fin`), Dry baker's yeast (`Levure boulangère sèche`)
- **EXP-CARAMEL-001** — F-CARAMEL-001 : White sugar (`Sucre blanc`), Water (`Eau`), Full-fat liquid cream (`Crème liquide entière`), Unsalted butter (`Beurre doux`)
- **EXP-CHOCOLATE-001** — F-CHOC-001 : Dark chocolate (`Chocolat noir 70%`), Full-fat liquid cream (`Crème liquide entière`)
- **EXP-DRESSING-001** — F-DRESS-001 : Olive oil (`Huile d'olive`), Red wine vinegar (`Vinaigre de vin rouge`), Dijon mustard (`Moutarde de Dijon`), Fine salt (`Sel fin`)
- **EXP-SORBET-001** — F-SORB-001 : Water (`Eau`), White sugar (`Sucre blanc`), Lemon juice (`Jus de citron jaune`), Passion fruit (`Fruit de la passion`)
- **EXP-KIMCHI-001** — F-KIMCHI-001 : Chinese cabbage (`Chou chinois`), Fine salt (`Sel fin`), Hot chilli pepper (`Piment fort`), Garlic (`Ail`), Ginger (`Gingembre`)

## 6. Bibliographic sources
- Damodaran (Food Proteins, CRC)
- BeMiller (Carbohydrate Chemistry)
- Phillips (Handbook of Hydrocolloids)
- O'Brien (Fats and Oils)
- McClements (Food Emulsions)
- Belitz (Food Chemistry)
- Lund (Maillard Reaction)
- Srivastava/John (Fermentation)

## 7. Weaknesses
- Reaction kinetics: simplified model (generic Arrhenius constant).
- Mixed ingredients (preparations): limited coverage.
- Sensory parameters (human texture perception): weakly correlated.
- Coupling with the Phase 3 aroma database: structural but not yet bidirectional.

## 8. Doctrine
- A rule applies ONLY within its `applicability_domain`.
- Outside that domain, the engine MUST return `OUT_OF_DOMAIN` and reduce the score.
- No "hidden" values: if the engine extrapolates, this is explicit and flagged.