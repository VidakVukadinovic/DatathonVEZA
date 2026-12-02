# Electrifying Madrid's buses: the grid is the bottleneck

**IE Sustainability Datathon 2026 · Kearney challenge: Zero-Emission Urban Bus Fleets** (40 teams)

Madrid's public bus operator, EMT, runs 2,210 buses and plans to make the fleet fully zero-emission. We modelled what that takes, line by line and depot by depot, and benchmarked Madrid against Brussels and Paris.

## The product view

| | |
|---|---|
| **User** | Planners at EMT Madrid and the city deciding how fast to electrify the bus fleet |
| **Problem** | A 2030 target set top-down, without a line-by-line view of what it takes or what blocks it |
| **Why it matters** | Buses take a year to buy, but a grid upgrade takes several years. Finding the real bottleneck early changes where money and time go first |
| **What we built** | A decision tool: a reproducible model and scenarios, not just a report, so the numbers can be re-run when assumptions change |

## Key findings

- **The power grid is the binding constraint, not buses or budget.** Charging the full fleet overnight needs **71 MW** with managed charging, against about **57 MW** of depot grid connections. Charging every bus at once, without management, would need 204 MW.
- **One depot is far over its limit.** Sanchinarro would need 2.17x its grid connection, because its long lines convert last and all its load arrives in 2030.
- **100% by 2030 is a stress test, not a plan.** It needs **444 new buses a year** (EMT's record is 115) and up to **€336M of capex a year**, about double EMT's whole 2027 investment budget.
- **The charging window matters a lot.** The same network needs 62 MW with an 8-hour window and 99 MW with a 5-hour one.

![Depot load over time](Madrid/outputs/fig_depot_load_la_elipa.png)

## What the Madrid model does

1. **Lines:** the GTFS timetable gives daily km for each of 234 bus lines; EMT supply data gives peak buses per line.
2. **Energy:** km per bus times kWh/km (1.30 standard, 1.85 articulated) gives energy per bus per night; lines beyond battery range are flagged for terminal charging.
3. **Depots:** each line is assigned to its depot, including the interim period while La Elipa depot is closed (until mid-2029).
4. **Order:** lines are ranked by CO2 avoided and range headroom to set each line's electrification year.
5. **Grid check:** night energy per depot is turned into charging power and compared with its grid connection (Ready / Upgrade / Critical).
6. **Scenarios to 2035:** plan-based pace (S0) and 100% by 2030 (S1), with fleet, energy, CO2 and capex per year.

All 34 assumptions are listed with their sources in an assumptions register, and 14 regression checks run inside the notebook so the outputs stay consistent.

![Madrid network and depots](Madrid/outputs/fig_madrid_network_depot_map.png)

## Benchmark cities

The same pipeline runs on other cities' open GTFS data so they can be compared like for like with Madrid:

- **Brussels (STIB):** vehicles in service minute by minute, energy per line, fleet transition and depot grid power.
- **Paris (former RATP network):** 290 lines, energy model and fleet mix.
- **London (TfL):** fleet, garage and network performance data.

Benchmark cities: Brussels and London by Vidak, Paris by Karima, and Berlin and Helsinki by Emma and Zaid (their notebooks are not in this repo).

![Vehicles in service by hour, Brussels vs Madrid](Brussels/outputs/fig_vehicles_by_hour.png)

## Repository structure

| Folder | Contents |
|---|---|
| `Madrid/` | Main model: `data/madrid_model_clean.ipynb`, network maps notebook, source data, outputs (Files 2–4, figures) |
| `Brussels/` | `brussels_benchmark_full.ipynb`, outputs, case study and briefing PDFs |
| `Paris/` | `paris_benchmark_full.ipynb`, outputs ([README](Paris/README.md)) |
| `London/` | TfL fleet, garage and performance data |

## Tech

Python (pandas, NumPy, Matplotlib), Jupyter / Google Colab, GTFS timetable data.

## How to run

1. Clone the repo (large data files are stored with Git LFS: run `git lfs pull`).
2. Open `Madrid/data/madrid_model_clean.ipynb` in Jupyter or Colab and run all cells.
3. The benchmark notebooks read the Madrid outputs, so run Madrid first.

## Team

- **Vidak Vukadinović:** Madrid model, depot and grid analysis; Brussels and London benchmarks
- **Karima Taha El Baba:** Paris benchmark
- **Zaid AbdelQader:** Helsinki benchmark
- **Emma Royo Boatella:** Berlin benchmark

Data: EMT Madrid open data, STIB-MIVB open data (CC-BY-4.0), Île-de-France Mobilités GTFS (ODbL), Transport for London.
