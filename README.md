# Bottle-to-Shelf: Scope 3 Carbon & Nature Model (70cl single malt whisky)

An Excel model that estimates the value-chain (Scope 3) carbon footprint of one 70cl bottle of single malt whisky, from barley field to a retailer in Paris. It splits the result into FLAG and non-FLAG emissions, places it next to nature indicators, and simulates four reduction levers.

**File:** `Bottle_to_Shelf_Scope3_Nature_Model.xlsx`

## Results (baseline vs 2030 scenario)

| Indicator | Baseline | Scenario 2030 | Change |
|---|---|---|---|
| kgCO2e per bottle | 1.28 | 0.96 | -25% |
| tCO2e per year (1M-bottle brand) | 1,277 | 964 | -314 t |
| FLAG share (barley farming) | 30% | 36% | |
| Crop water footprint, litres per bottle | ~1,210 | ~1,210 | 0% |
| Farmland, m² per bottle | 1.15 | 1.15 | 0% |

The glass bottle is the largest single source (0.50 kgCO2e). Lightweight glass, more cullet and modal shift to rail cut CO2 but leave water and land unchanged. Regenerative barley is the only lever that moves FLAG emissions and soil health together, which is why water needs its own target.

## Boundary and method

- **Functional unit:** one 70cl bottle at 40% ABV, delivered to Paris.
- **Standard:** GHG Protocol Scope 3, categories 3.1 (purchased goods) and 3.4 / 3.9 (transport). FLAG reported separately, as in SBTi FLAG guidance.
- **Included:** barley farming (FLAG), malting, glass bottle, closure / label / carton, road and rail freight.
- **Excluded:** distillery energy (the distiller's own Scope 1 and 2), casks, consumer use, end of life.
- Each line is activity data (Inputs tab) × emission factor (Factors tab). Every result is a formula.

## Levers simulated

1. Lightweight glass bottle: 550 g → 450 g
2. Recycled glass (cullet): 38% → 60%
3. Barley from regenerative farms: 0% → 50% (assumed 20% lower CO2 per kg)
4. Modal shift: 60% of the Scotland–Paris distance by rail

## Tabs

`Read Me` · `Inputs` (blue = input, yellow = lever) · `Factors` (with sources) · `Footprint` · `Nexus` (carbon, water, land, soils, livelihoods, circularity) · `Dashboard`

## Main sources

- James Hutton Institute (2025): Scottish barley ~0.45 kgCO2e/kg grain
- MDPI *Sustainability* 17(11):5077 (2025): malt LCA, barley 84–92% of malt impacts, 120–130 kg barley per 100 kg malt
- FEVE: 100% cullet cuts glass CO2 by ~58%; UK container glass ~0.9 kgCO2e/kg at 38% cullet (FEVE 2016, via CISL)
- UK DEFRA/DESNZ greenhouse gas conversion factors 2024: road freight
- Mekonnen & Hoekstra (2011): crop water footprints
- Crisp Malt: ~410 litres of pure alcohol per tonne of distilling malt
- Benchmark: *Journal of the Institute of Brewing* 131(3) (2025), 2.83 kgCO2e per 70cl single malt, 77% Scope 3

## Limitations

Public average factors, not supplier-specific data. The glass factor is linearised between two published points. Bottle weight, carton/closure footprint and the regenerative saving are assumptions, marked as such in the file. This is a learning and portfolio model, not an audited footprint.

---
Aditya Vinay Surve · ESCP Master in Management · December 2026
