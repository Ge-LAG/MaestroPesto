# Coverage report — Phase 1

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## 1. Totals
- Total rows : **603**
- Ingredients with at least one external match : **583** (96.7%)
- Without an external match : **20** (3.3%)
- Domains covered : **10** (ingredient_id prefixes)

## 2. Distribution by `category_level_1`
- plant (`végétal`): 242
- animal: 103
- technical ingredient (`ingrédient technique`): 100
- beverage (`boisson`): 73
- condiment: 39
- preparation (`préparation`): 16
- culinary by-product (`sous-produit culinaire`): 9
- fungi: 7
- algae (`algue`): 7
- ferment: 7

## 3. Distribution by `category_level_2` (top 25)
- vegetable (`légume`): 45
- fruit: 40
- dairy product (`produit laitier`): 38
- fermented sauce (`sauce fermentée`): 27
- legume (`légumineuse`): 26
- derived product (`produit dérivé`): 26
- by-product (`sous-produit`): 23
- dried fruit (`fruit sec`): 22
- spice (`épice`): 21
- fat (`matière grasse`): 18
- hydrocolloid (`hydrocolloïde`): 18
- spirit/liqueur (`spiritueux/liqueur`): 18
- aromatic herb (`herbe aromatique`): 16
- meat (`viande`): 16
- sugar (`sucre`): 16
- soft drink/cocktail ingredient (`soft/ingrédient cocktail`): 16
- paste/sauce (`pâte/sauce`): 16
- fish (`poisson`): 15
- coffee/tea/infusion (`café/thé/infusion`): 14
- wine/cider (`vin/cidre`): 13
- aromatic seed (`graine aromatique`): 12
- sauce: 12
- cereal (`céréale`): 10
- offal (`abats`): 9
- broth/stock (`bouillon/fond`): 9

## 4. Distribution by `category_level_3` (top 30)
- fermented sauce (`sauce fermentée`): 27
- seed (`graine`): 25
- spirit (`spiritueux`): 18
- fresh leaf (`feuille fraîche`): 16
- cut of meat (`pièce de viande`): 16
- sweetener (`sucrant`): 16
- leafy vegetable (`légume-feuille`): 15
- ground spice (`épice moulue`): 15
- vegetable oil (`huile végétale`): 15
- whole fish (`poisson entier`): 14
- dried seed (`graine sèche`): 13
- cooked seed (`graine cuite`): 13
- flour (`farine`): 13
- flakes (`flocons`): 13
- hot beverage (`boisson chaude`): 13
- tropical fruit (`fruit tropical`): 12
- sauce: 12
- tree nut (`fruit à coque`): 11
- roasted tree nut (`fruit à coque torréfié`): 11
- milk (`lait`): 11
- wine (`vin`): 11
- berry (`baie`): 10
- bulb vegetable (`légume-bulbe`): 10
- various offal (`abats divers`): 9
- broth (`bouillon`): 9
- juice (`jus`): 8
- citrus fruit (`agrume`): 8
- mollusc (`mollusque`): 8
- cream (`crème`): 8
- beer (`bière`): 8

## 5. Distribution by `processing_state`
- fresh: 180
- fermented: 77
- dried: 74
- processed: 64
- distilled: 27
- cooked: 23
- mixed: 16
- extracted: 15
- pasteurized: 14
- boiled: 13
- milled: 13
- rolled: 13
- roasted: 12
- pressed: 9
- ground: 9
- liquid: 8
- crystallized: 5
- brewed: 5
- concentrated: 4
- bottled: 4
- powder: 3
- emulsified: 3
- churned: 2
- separated: 2
- rendered: 2
- sieved: 1
- smoked: 1
- raw: 1
- UHT: 1
- clarified: 1
- instant: 1

## 6. Distribution by source
- MAESTRO_INTERNAL: 603
- FOODON: 583
- CIQUAL: 217
- USDAFDC: 144
- FOODEX2: 9
- LANGUAL: 1

## 7. Distribution by domain (identifier prefix)
- ANIMAL: 34
- BEV: 73
- COND: 39
- DAIRY: 38
- FERMENT: 21
- FUNGUS: 7
- MARINE: 35
- MIX: 16
- PLANT: 204
- TECH: 136

## 8. Known coverage gaps
- Ripened cheeses: the main families are covered, but not all PDOs (AOP);
  this is intentional, as they are brand references (see excluded_items).
- Traditional Asian drinks (boba/tapioca, fermented soy milk): poorly covered; may be added in v1.1.
- Edible insects: out of scope (strict EU regulations).
- Fine-grained botanical varieties (e.g. 100 apple cultivars): intentionally not split; the engine handles them as variations of a single generic identity.
- Meat by-products (gelatin, lard): present; some rare offal is missing.

## 9. Licence policy compliance
- Sources NOT approved for ingestion : ['EUROFIR', 'FOODB']
- All other sources (CIQUAL, USDA FoodData Central, FoodOn, FAO/INFOODS, PubChem, ChEBI, LanguaL, FoodEx2) are under compatible licences (CC/Licence Ouverte / public domain) — see DATA_SOURCE_REGISTER.csv.