# UCSD Baseball — Pitcher Effectiveness Analysis (2026 Season)

Pitch-by-pitch effectiveness analysis for UCSD pitchers **Nic Gregson** and **Jake Villar** using live Trackman data pulled from Google BigQuery. The project tracks how each pitcher's performance evolves across a game — by batters faced, pitch count, time through the order, and inning — using advanced baseball metrics to identify fatigue patterns, command trends, and velocity degradation.

---

## Project Structure

| Notebook | Description |
|---|---|
| `GregsonEffectiveness.ipynb` | Full effectiveness trend analysis for Gregson (TTO, inning, BF buckets, pitch count) |
| `GregsonEffectivenessBF.ipynb` | Gregson batters-faced breakdown in groups of 3 (OPS, wOBA, xwOBA, BB%, Hard Hit%) |
| `GregsonEffectivenessBF3.ipynb` | Extended Gregson BF-3 analysis with pitch-level fatigue indicators |
| `GregsonEffectiveness3.ipynb` | Gregson analysis filtered to last 3 appearances |
| `VillarEffectiveness.ipynb` | Full effectiveness trend analysis for Villar (same structure as Gregson) |
| `VillarEffectivenessBF.ipynb` | Villar batters-faced breakdown in groups of 3 |
| `VillarEffectivenessBF3.ipynb` | Extended Villar BF-3 analysis with pitch-level fatigue indicators |
| `VillarEffectiveness3.ipynb` | Villar analysis filtered to last 3 appearances |
| `VeloComparison.ipynb` | Side-by-side velocity comparison for both pitchers (full season vs. last 3 games) |

---

## Data Source

- **Platform:** Google BigQuery (`master-trackman-project.master_trackman_dataset.2026_data`)
- **Tool:** Trackman pitch-tracking system
- **Coverage:** 2026 UCSD season through May 14, 2026
- **Granularity:** Pitch-level data aggregated to plate appearance (PA) level

### Key Fields Used
- `RelSpeed` — pitch velocity
- `ExitSpeed`, `Angle` — batted ball data for xwOBA proxy
- `PlateLocHeight`, `PlateLocSide` — zone location for Zone%
- `TaggedPitchType` — pitch type classification (Fastball, Sinker, Cutter, etc.)
- `KorBB`, `PlayResult`, `PitchCall` — PA outcome classification
- `delta_run_exp` — run expectancy change per pitch

---

## Metrics Computed

| Metric | Description |
|---|---|
| **OPS Against** | On-base plus slugging allowed |
| **wOBA Against** | Weighted on-base average against (2024 weights) |
| **xwOBA Against** | Expected wOBA proxy using exit velocity and launch angle |
| **BB%** | Walk rate per batter faced bucket |
| **Hard Hit%** | Rate of batted balls with exit velocity ≥ 95 mph |
| **Zone%** | Percentage of pitches thrown in the strike zone |
| **Avg Velo** | Average velocity across all pitch types |
| **Fastball Velo** | Average velocity for Fastball, Sinker, and Cutter only |

---

## Analysis Dimensions

Each pitcher is evaluated across four dimensions to capture different aspects of within-game fatigue and effectiveness:

- **Time Through the Order (TTO)** — 1st, 2nd, 3rd time facing each batter
- **Inning** — performance broken out by inning
- **Batters Faced (every 3)** — rolling effectiveness in 3-BF windows (1–3, 4–6, ..., 28–30)
- **Pitch Count (every 10)** — velocity and command trends at 10-pitch intervals (1–10, 11–20, ..., 91–100)

---

## Visualizations

All notebooks produce annotated line charts tracking how metrics evolve across a game. Examples include:

- OPS / wOBA / xwOBA against by batters faced (every 3)
- Hard Hit% and BB% trends across BF windows
- Zone% across pitch count buckets
- Avg Velo vs. Fastball Velo by pitch count (full season and last 3 games)
- Side-by-side velocity comparison: Gregson vs. Villar

---

## Tech Stack

- **Python** — pandas, NumPy, matplotlib
- **Google Cloud BigQuery** — `google-cloud-bigquery` for live data querying
- **Jupyter Notebooks** — analysis and visualization environment
- **Trackman** — pitch-tracking data source

---

## Setup

### Requirements
```bash
pip install google-cloud-bigquery pandas numpy matplotlib
```

### BigQuery Authentication
This project queries a private BigQuery dataset. To run the notebooks, you need access to the `master-trackman-project` GCP project and a valid service account or user credential:

```bash
gcloud auth application-default login
```

Or set the environment variable:
```bash
export GOOGLE_APPLICATION_CREDENTIALS="path/to/service-account.json"
```

---

## Notes

- xwOBA is computed as a proxy using exit velocity and launch angle thresholds, not Statcast-derived expected values.
- wOBA weights used: BB=0.690, HBP=0.722, 1B=0.880, 2B=1.254, 3B=1.590, HR=2.048
- Fastball velocity tracks Fastball, Sinker, and Cutter pitch types only.
- Small sample sizes in late BF buckets (25–30+) should be interpreted with caution.

---

*Built for UCSD Baseball analytics — 2026 season*
