# Risk City 0.5 — Decision Simulation Game

Risk City is a browser-only educational serious game for learning earthquake risk management decisions. Open `risk-city/index.html` directly in a modern browser. There is no backend, Node.js requirement, API key, build step, or external dependency.

## How to run

1. Open `risk-city/index.html` in Chrome, Firefox, Edge, or Safari.
2. Click **START** in the 4-step tutorial.
3. Select a district, choose a target, preview an action, apply or cancel, and then run an earthquake scenario.

## Prototype 0.5 features

- District-specific decisions: actions can target the selected district, all city, or the top 5 highest-risk districts.
- Action preview: before spending money, the game shows cost, target, before/after district risk, before/after city risk, vulnerability changes, and expected benefit.
- Diminishing returns: repeated use of the same action on the same target has reduced effect.
- Decision log and undo: every applied decision is recorded and the latest decision can be undone with budget and indicators restored.
- Weighted city risk: city risk is exposure-weighted, so high-exposure districts influence city risk more than low-exposure districts.
- Real GIS layers: risk, hazard, exposure, buildings, road network, critical facilities, and heritage layers render different map information.
- Road system: main roads, secondary roads, and emergency routes have vulnerability, importance, and blocked probability.
- Critical facilities: hospital, fire station, emergency center, school, and police station include capacity, vulnerability, and importance.
- Earthquake scenario selection: M6.5, M7.1, and M7.6 scenarios use different PGA, duration, and damage factor values.
- Mission challenges: five challenge templates cover risk reduction, heritage protection, hospital continuity, economic loss, and balanced planning.
- Save/load: game state is stored in `localStorage` and can be restored without any backend.
- Compare strategies: save two strategy snapshots to compare risk, budget, decisions, and strategy type.
- Scientific transparency panel: the **MODEL** button displays formulas and the synthetic-data warning.

## Risk model

District risk is calculated from:

`Risk_i = Hazard_i × Exposure_i × Vulnerability_i × (1 - Capacity_i)`

Raw risk is normalized with a transparent educational normalization:

`RiskScore_i = 100 × (Risk_i - RiskMin) / (RiskMax - RiskMin)`

The current prototype uses `RiskMin = 0` and `RiskMax = 0.34`, declared in `RISK_NORMALIZATION` in `app.js`. This removes the older hard-coded `/0.42` scaling.

City risk is not a simple average. It is exposure-weighted:

`CityRisk = Σ(RiskScore_i × Exposure_i) / Σ(Exposure_i)`

## Vulnerability model

Overall vulnerability is:

`V = 0.40 Physical + 0.20 Economic + 0.15 Social + 0.15 Historical-Cultural + 0.10 Organizational`

Submodels:

- Physical = building, access, infrastructure, environment.
- Economic = economic assets, business, income.
- Social = population, elderly, preparedness, dependency.
- Historical-cultural = heritage, historic buildings, cultural value.
- Organizational = emergency management, response, communication.

All weights are editable at the top of `app.js`.

## Exposure model

Exposure is built from real district fields in the synthetic dataset:

- `population`
- `buildingCount`
- `buildingValue`
- `economicExposure`
- `criticalFacilities`
- `heritageAssets`

The current exposure formula combines normalized population, buildings, economic exposure, and critical facilities.

## Capacity model

Capacity combines:

- emergency capacity
- infrastructure capacity
- social capacity
- communication capacity
- institutional capacity

All values are clamped to `0 ≤ value ≤ 1` after actions.

## Actions

Actions have different selected/top-5/all-city costs and different effects:

- Building Retrofit: lowers building vulnerability.
- Emergency Road Improvement: lowers access/infrastructure vulnerability, raises infrastructure capacity, and lowers road blocked probability.
- Critical Facility Protection: lowers critical/facility vulnerability and raises emergency capacity.
- Heritage Protection: lowers heritage and historic-building vulnerability.
- Community Preparedness: lowers social vulnerability and raises social capacity.
- Emergency Communication: raises communication capacity and lowers organizational vulnerability.

## Scoring

Score is normalized from five components:

`Score = 0.40 RiskReduction + 0.20 CapacityImprovement + 0.15 HeritageProtection + 0.15 EconomicProtection + 0.10 SocialProtection`

The result also classifies the strategy as Structural Strategist, Resilience Strategist, Heritage Protector, Balanced Planner, or Risky Planner.

## Disclaimer

Educational simulation based on a synthetic urban dataset. Not intended for real-world earthquake prediction or engineering decision-making.
