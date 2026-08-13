# Risk City 0.6 — Urban GIS Decision Simulation

Risk City is a browser-only educational serious game for earthquake risk management in a synthetic urban fabric. Open `risk-city/index.html` directly in a modern browser. No backend, Node.js install, API key, build step, or external dependency is required.

## 1. How to run

1. Open `risk-city/index.html` in Chrome, Firefox, Edge, or Safari.
2. Click **START** in the tutorial.
3. Use the map controls to zoom/pan, read the legend, select a district, configure risk, preview decisions, apply actions, and start an earthquake scenario.

## 2. Game mechanics

Prototype 0.6 keeps the 0.5 decision engine and adds a more realistic GIS workflow:

- Select a district on the map.
- Inspect hazard, exposure, vulnerability, capacity, blocks, buildings, facilities, and heritage assets.
- Choose target scope: selected district, top 5 high-risk districts, or all city.
- Preview risk and vulnerability changes before applying an action.
- Apply decisions with limited budget and diminishing returns.
- Undo the latest decision, save/load state, compare strategy snapshots, and run earthquake scenarios.

## 3. Risk model

Model-based district risk uses:

`Risk_i = Hazard_i × Exposure_i × Vulnerability_i × (1 - Capacity_i)`

Raw risk is normalized using the synthetic educational range in `RISK_NORMALIZATION`:

`RiskScore_i = 100 × (Risk_i - RiskMin) / (RiskMax - RiskMin)`

City risk remains exposure-weighted:

`CityRisk = Σ(RiskScore_i × Exposure_i) / Σ(Exposure_i)`

This is a synthetic educational risk score, not a real engineering or earthquake prediction index.

## 4. User-defined risk

The **Initial Risk Configuration** panel supports **User Defined** mode. In this mode, user-entered district risks override model-derived district risk values. The city risk is still calculated with the exposure-weighted formula, so changing D13 or any other district changes the city score according to district exposure.

A city risk slider and numeric input are provided. District-level sliders and numeric inputs are linked so the same value is used by the map, district panel, decision preview, save/load, and earthquake simulation.

## 5. Hybrid risk

Hybrid mode lets the user set weights for hazard, exposure, vulnerability, and capacity. Weights must sum to `1.00`. If the sum is invalid, the UI displays an invalid-weight warning and falls back safely without showing `NaN` values.

## 6. Map layers

Layers are now overlays, not mutually exclusive radio buttons. The base map stays visible while the user toggles:

- Risk
- Hazard
- Exposure
- Buildings
- Roads
- Critical Facilities
- Heritage

Risk, roads, facilities, and heritage can be viewed together.

## 7. Legend

A dynamic map legend explains the active cartography:

- Risk / hazard / exposure color classes
- Building typologies
- Road hierarchy
- Facilities
- Heritage buildings
- District boundaries
- River and parks

The legend updates when layer combinations change.

## 8. Building model

Each district contains synthetic urban blocks and individual building objects with:

- `id`
- `districtId`
- `blockId`
- `x`, `y`, `width`, `height`
- `floors`
- `age`
- `structuralType`
- `vulnerability`
- `heritage`
- `critical`
- `typology`

Typologies include Low-rise, Mid-rise, High-rise, Historic, and Critical. The SVG renderer uses level-of-detail behavior so low zoom shows fewer buildings and high zoom shows more detail.

## 9. Road model

The road network includes primary roads, main roads, secondary roads, local streets, and emergency routes. Roads have vulnerability, importance, blocked probability, and post-earthquake blocked state. Blocked roads become red and receive a map marker after the earthquake simulation.

## 10. Earthquake model

Scenario selection includes:

- Scenario A: M6.5, PGA 0.25g, 12s, damage factor 0.65.
- Scenario B: M7.1, PGA 0.38g, 18s, damage factor 1.00.
- Scenario C: M7.6, PGA 0.51g, 27s, damage factor 1.40.

Population impact, economic loss, heritage loss, hospital impact, building damage, and blocked roads are calculated from hazard, exposure, vulnerability, capacity, and scenario damage factor.

## 11. Scoring

Score combines normalized risk reduction, capacity improvement, heritage protection, economic protection, and social protection:

`Score = 0.40R + 0.20C + 0.15H + 0.15E + 0.10S`

The result also classifies the strategy as Structural Strategist, Resilience Strategist, Heritage Protector, Balanced Planner, or Risky Planner.

## 12. Save/Load

Save/load uses `localStorage`. It stores the full game state, including city seed, generated blocks/buildings, budget, decisions, risk source, user-defined district risks, hybrid weights, scenario, map view, and comparison snapshots.

## 13. Known limitations

- Data are synthetic educational data.
- The map is SVG-based and uses generated rectangular districts rather than imported GeoJSON.
- Building counts are represented through level-of-detail sample buildings rather than one SVG element per real estimated building.
- The model is designed for learning decision trade-offs, not for real-world earthquake prediction or engineering decision-making.
