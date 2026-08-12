# Risk City — Can You Reduce This City's Earthquake Risk?

Risk City is a browser-only educational serious game about urban earthquake risk reduction. Open `index.html` directly in a modern browser; no backend, Node.js, API key, or build step is required.

## How to run

1. Open `risk-city/index.html` in Chrome, Firefox, Edge, or Safari.
2. Click **START** in the tutorial.
3. Select districts on the GIS-like map, switch layers, buy mitigation actions, then click **START EARTHQUAKE**.

## Functional prototype features

- 25 synthetic districts arranged as an urban GIS map with polygons, roads, river, park, buildings, critical facilities, and heritage icons.
- District click selection with risk, hazard, exposure, vulnerability dimensions, capacity, demographics, and a radar chart.
- Layer controls for risk, hazard, exposure, buildings, roads, critical facilities, and heritage.
- Budget trade-off system with six real mitigation actions totaling more than the available budget.
- Live risk recalculation after every action.
- Challenge mode: reduce city risk below 50 with only $60M.
- Random scenario seed and three earthquake scenarios with different magnitude, PGA, duration, and damage multipliers.
- Earthquake animation, impact calculation, score, educational strategy analysis, and reset/replay.

## Risk model

The model follows the conceptual educational structure:

`Risk = Hazard × Exposure × Vulnerability × (1 - Capacity)`

All district indicators are normalized between 0 and 1 before the city score is displayed on a 0–100 scale. Vulnerability is decomposed into physical, economic, social, historical-cultural, and organizational dimensions. The weights are declared at the top of `app.js` so future versions can replace them with AHP, Delphi, PCA, Random Forest outputs, or thesis-specific weights.

## Future development

The current dataset is synthetic and stored as JavaScript objects. Future versions can replace the generated districts with GeoJSON, Shapefile-derived polygons, real population/building inventories, PGA fields, lifeline data, and urban heritage indicators for Shahr-e Rey or other cities.

## Disclaimer

Educational simulation based on a synthetic urban dataset. Not intended for real-world earthquake prediction or engineering decision-making.
