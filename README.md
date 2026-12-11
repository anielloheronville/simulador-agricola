# simulador-agricola: Planting-Window Simulator

**English** | [Português](README.pt-BR.md)

A Monte Carlo simulator that estimates yield, gross margin and probability of loss for each candidate sowing date of soybean or corn near Lucas do Rio Verde, Mato Grosso, Brazil.

> **Status:** 2025 prototype; the ideas here continue in a newer, private planting-decision system.

## Overview

The tool answers one planning question: **which sowing date gives the best margin for the risk taken?** For every sowing date in a user-defined window, it generates hundreds of synthetic weather seasons and runs a daily crop water balance for each one. Water stress during the reproductive stages becomes yield loss, and the app summarizes the resulting distributions of yield and gross margin.

Built with Dash in August 2025. The user interface is in Portuguese.

## Key features

- **Planting-window scan.** Sowing dates are spaced 7–30 days apart across a date range (default: Oct 1, 2025 to Jan 15, 2026, every 15 days).
- **Monte Carlo per date.** Each date gets 10–1,000 simulated seasons (default 200).
- **Crop and economic inputs.** Choose soybean or corn and set the cycle length (90–180 days), base temperature, GDD thresholds, the yield response factor Ky, potential yield (sc/ha), cost (R$/ha) and price (R$/sc).
- **Executive summary.** Shows the best sowing date (highest mean margin) with its mean margin, mean yield and probability of loss.
- **Charts.** Yield and margin distributions (box plots), mean GDD vs. stress days, stress days by growth stage, and mean margin vs. probability of loss.
- **Sensitivity analysis.** Varies price, cost or potential yield from −50% to +50% in 5% steps on the last run, then plots mean margin and probability of loss.
- **Theme switcher.** Five Bootswatch themes.
- **LLM helper (not yet in the UI).** `gemini_integration.py` has functions for an executive report and Q&A over the results with Google Gemini. No page calls them yet.

## Tech stack

Python · Dash (multipage) · Dash Bootstrap Components · Plotly · pandas · NumPy · python-dotenv · google-generativeai (optional) · gunicorn

## Project structure

```
simulador-agricola/
├── app.py                       # Dash app: sidebar, theme switcher, shared stores
├── simulation_engine.py         # weather generator, FAO-56 ETo, water balance, Monte Carlo loop
├── gemini_integration.py        # optional Gemini helpers (not yet used by any page)
├── pages/
│   ├── home.py                  # main dashboard: inputs, yield/margin math, KPIs, charts
│   └── sensitivity_analysis.py  # price / cost / potential-yield sensitivity
└── requirements.txt
```

## Getting started

Requires Python 3. The committed bytecode was produced with Python 3.13.

```bash
git clone https://github.com/anielloheronville/simulador-agricola.git
cd simulador-agricola
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

`requirements.txt` lists `ddash`, a typo for `dash`. A different, unrelated package called `ddash` exists on PyPI, so change that line to `dash` before you install:

```bash
pip install -r requirements.txt
python app.py                    # http://127.0.0.1:8050
```

To run with a production-style server: `gunicorn app:server`.

**Optional configuration:** `GOOGLE_API_KEY` (from the environment or a `.env` file). Only `gemini_integration.py` uses it.

## Methodology

For each sowing date and each simulation:

1. **Weather generation** (`gerar_dados_climaticos_monte_carlo`). Daily weather is drawn from monthly parameters hard-coded for Lucas do Rio Verde. A code comment says they came from an INMET hourly dataset (`Dados_Climaticos_Preenchidos.csv`), which is not in this repo.
   - Rain occurrence is a Bernoulli draw with the month's wet-day probability, and rain amounts follow a gamma distribution.
   - Tmin, Tmax, solar radiation and relative humidity are normal draws. On rainy days their means shift to cooler, darker and more humid values.
   - Wind speed is drawn independently of rain.
2. **Reference evapotranspiration.** FAO-56 Penman-Monteith at latitude −13.05° and altitude 380 m.
3. **Phenology.** Daily GDD = max(0, Tmean − Tbase). Accumulated GDD sets the stage: vegetative, then flowering, then grain fill.
4. **Soil water balance.** A single bucket holds 150 mm at field capacity and 50 mm at the wilting point, and starts full. ETc = Kc × ETo, with Kc = 0.5 in the vegetative stage and 1.15 during flowering and grain fill. A day counts as water-stressed when less than 40% of the available water remains (storage < 90 mm). Stressed days accumulate GDD at half rate.
5. **Yield and margin** (`pages/home.py`):
   - yield = Yp × (1 − min(Ky × reproductive stress days ÷ cycle length, 1))
   - margin = yield × price − cost

   The cycle has a fixed length in days. GDD only sets the stage boundaries.
6. **Summary per sowing date.** Mean margin, mean yield, probability of loss (the share of simulations with margin < 0) and mean stress days.

The sensitivity page recalculates yield and margin from the stored stress results. It does not rerun the weather simulation.

| Default parameter | Soybean | Corn |
|---|---|---|
| Potential yield Yp (sc/ha) | 85 | 120 |
| Production cost (R$/ha) | 4,500 | 3,800 |
| Price (R$/sc) | 120 | 55 |
| GDD: start of reproductive stage / grain fill | 800 / 1,200 | 700 / 1,100 |
| Ky | 1.10 | 1.20 |

Both crops default to a base temperature of 10 °C and a 130-day cycle.

## Data

The app reads no external data at runtime.

- **Weather is synthetic.** It is generated from the hard-coded monthly parameters.
- **Economic inputs are defaults** that the user can edit. They are not market quotes.

## Known limitations

These are deliberate simplifications in the prototype. Each one lists what it would take to fix it.

- **No wet/dry persistence.** Rain occurrence is drawn independently each day, which underestimates dry spells ("veranicos"). A first-order Markov chain, or resampling of historical seasons, would capture persistence.
- **Yield response.** Ky is applied to the share of reproductive stress days rather than to the relative evapotranspiration deficit (1 − ETa/ETm) used in FAO Irrigation and Drainage Paper 33. Tracking actual ET with a FAO-56 stress coefficient (Ks) would match the standard formulation.
- **Stress slows the thermal clock.** Halving GDD on stressed days is a simplification that stretches the growth stages during drought.
- **Simplified soil and crop.** One fixed bucket serves all soils, Kc has only two steps, ETc is not reduced under stress, and the cycle length is fixed.
- **Not reproducible.** No random seed is set, so repeated runs give slightly different results. Exposing a seed would allow exact comparisons.
- **Performance.** The simulation steps through each day in Python/pandas, so large runs are slow. Vectorizing with NumPy would fix this.
- **LLM integration.** No page calls `gemini_integration.py`. It also uses the deprecated `google-generativeai` SDK and the legacy `gemini-1.5-flash` model. It needs the current `google-genai` SDK, a current model, and wiring into the UI.
- **Packaging.** `requirements.txt` has the `ddash` typo (see Getting started), and compiled `__pycache__` files are committed.

## Next steps

- Calibrate the weather generator on historical station data and check its dry-spell statistics.
- Replace the stress-day yield rule with an ET-based Ky response and validate it against observed yields.
- Add a random seed, vectorize the simulation, and add unit tests for ETo and the water balance.
