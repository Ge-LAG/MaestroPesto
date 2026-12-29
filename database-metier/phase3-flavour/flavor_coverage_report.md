# Coverage report — Phase 3

- dataset_version: 1.0.0
- schema_version: 1.0.0
- generated_at: 2026-08-22

## 1. Volumes
- Aroma compounds : **39**
- Ingredients with compound profiles : **30**
- Pairs analysed : **4560**
- Higher-order interactions documented : **5**
- Rows in flavor_compatibility.csv : **4593**

## 2. Coverage by descriptor (top 20)
- sweet: 29
- fruity: 27
- umami: 20
- sour: 18
- bitter: 13
- fatty: 13
- green: 12
- pungent: 12
- fermented: 10
- dairy: 10
- caramel: 9
- herbal: 9
- spicy: 8
- salty: 8
- roasted: 8
- alcoholic: 8
- woody: 7
- citrus: 6
- tropical: 6
- sulfurous: 6

## 3. Coverage by source (compounds)
- FLAVORDB2: 39
- PUBCHEM: 39
- CHEBI: 39

## 4. Approved sources
- FLAVORDB2 : CC BY-NC-SA 4.0 — non-commercial use.
- PubChem : public domain.
- ChEBI : CC BY 4.0.
- CULINARY_LIT : general culinary corpus (public).

## 5. Ingredients without an aroma profile
- Raw apricot (`Abricot crue`)
- Absinthe
- Ascorbic acid (`Acide ascorbique`)
- Citric acid (`Acide citrique`)
- Tartaric acid (`Acide tartrique`)
- Agar-agar
- Raw lingonberry (`Airelle crue`)
- Sodium alginate (`Alginate de sodium`)
- Raw almond (`Amande crue`)
- Roasted almond (`Amande torréfiée`)
- Amaranth grain (`Amarante grain`)
- Corn starch (modified) (`Amidon de maïs (modifié)`)
- Native corn starch (`Amidon de maïs natif`)
- Potato starch (`Amidon de pomme de terre`)
- Modified starch E1422 (`Amidon modifié E1422`)
- Anise (`Anis vert`)
- Star anise (`Anis étoilé`)
- Raw peanut (`Arachide crue`)
- Roasted peanut (`Arachide torréfiée`)
- Armagnac
- Natural vanilla flavouring (`Arôme naturel de vanille`)
- Eggplant (`Aubergine`)
- Oat grain (`Avoine grain`)
- Buttermilk (`Babeurre`)
- Sea bass (`Bar`)
- Raw bergamot (`Bergamote cru`)
- Chard (`Bette`)
- Beetroot (`Betterave`)
- Almond butter (`Beurre de amande`)
- Peanut butter (`Beurre de arachide`)
- Cashew butter (`Beurre de cajou`)
- Hazelnut butter (`Beurre de noisette`)
- Macadamia nut butter (`Beurre de noix de macadamia`)
- Brazil nut butter (`Beurre de noix du brésil`)
- Pistachio butter (`Beurre de pistache`)
- Baking soda (`Bicarbonate de soude`)
- Amber beer (`Bière ambrée`)
- Wheat beer (`Bière de blé`)
- Pilsner (`Bière pils`)
- Non-alcoholic beer (`Bière sans alcool`)
- (513 in total — incremental extension)

## 6. Coverage doctrine
- Not all combinations of 3-5 ingredients are stored:
  the engine calculates them on demand from the ingredients, compounds and descriptors.
- Documented pairings (`PAIRWISE_GOLD`, `HIGHER_ORDER`) are used for calibration and testing.
- No prediction is presented as a measurement.