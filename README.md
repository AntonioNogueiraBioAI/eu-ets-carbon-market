# Two Decades of the EU Carbon Market (2005–2025)

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue?logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Stats%20Plots-blue?logo=seaborn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-blue?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-green)
![License](https://img.shields.io/badge/License-MIT-green)

A data-driven portfolio analysis of the **EU Emissions Trading System (EU ETS)** — the world's first and
largest carbon market — combining the **EEA EU ETS compliance database** (2005–2025) with **Ember's European
wholesale electricity prices** (2015–2026).

<p align="center">
  <img src="assets/fig_emissions_trend.png" alt="Verified emissions trend 2005-2025" width="700"/>
</p>

> **The one-line answer:** the EU ETS has cut stationary emissions from **2.01 Gt (2005) to 1.03 Gt (2024),
> −49%** (≈ −44% on a like-for-like scope), and the system flipped from handing out a surplus of allowances to
> running a structural shortfall in Phase 4 -the precondition for the modern carbon price.

## Key findings

1. **The ETS has cut emissions.** Stationary verified emissions fell from 2 014 Mt (2005) to 1 033 Mt (2024),
   a **−49% headline reduction** and **−44%** when the UK is excluded from both endpoints (the 2021 UK exit
   accounts for only ~7pp of the headline -not the story).
2. **The market went from long to short.** Free allocation fell from ~100% to ~53–57%; the annual allowance
   balance flipped from a **+300 Mt surplus (2012)** to a **structural shortfall of ≈ −240 Mt/yr in Phase 4**
   -the mechanism behind the non-trivial EUA price.
3. **The reduction is concentrated.** The top-10 countries ≈ 82% of emissions (Germany ≈ 26% in 2024); power &
   heat delivers most of the cuts (−56% in 2013–2024), while process industries and aviation remain the
   stubborn remainder.
4. **Carbon market ↔ power prices co-move as expected.** The Ember record shows the 2021–22 price crisis, and
   the ETS net-position (scarcity) panel correlation is negative as theory predicts -but it is exploratory,
   not causal (see limitations).

## Repository structure

```
eu-ets-carbon-market/
├── notebooks/
│   ├── 01_data_download.ipynb   # download, clean & sanity-check; builds data/processed/*.csv
│   ├── 02_eda.ipynb             # exploratory analysis: trends, allocation, countries, sectors
│   └── 03_insights.ipynb        # counterfactual, phase economics, carbon↔power linkage
├── reports/                     # static HTML exports - run all 3
├── data/
│   ├── raw/                     # downloaded sources (gitignored)
│   └── processed/               # cleaned tables produced by Notebook 01
└── assets/                      # headline PNG charts
```

## Data sources

| Dataset | Provider | Scope | URL |
|---|---|---|---|
| EU ETS compliance database (April 2026 release) | European Environment Agency | 83 906 records, 21 years, 32 countries | `https://sdi.eea.europa.eu/datashare/s/b9SGaYerAH3HyX9/download` |
| European wholesale electricity prices (daily + monthly) | Ember | 2015–2026, 32 countries | `https://files.ember-energy.org/public-downloads/price/outputs/european_wholesale_electricity_price_data_monthly.csv` |

Notebook 01 downloads from these URLs (with a datahub.io mirror fallback for the EEA file) and caches the
files in `data/raw/`. The EUA price history in Notebook 03 is **documented, not fabricated** -it is described
qualitatively with cited reference points (European Commission Carbon Market Reports, EEX auction data).

## How to run

```powershell
# 1. environment
python -m venv venv
venv\Scripts\pip install -r requirements.txt

# 2. execute & export everything as clean reports (charts + narrative, code hidden)
foreach ($nb in @("01_data_download", "02_eda", "03_insights")) {
  venv\Scripts\python -m jupyter nbconvert --to html --no-input --execute `
    --ExecutePreprocessor.timeout=600 --output-dir reports "notebooks\$nb.ipynb"
}
```

Notebooks are idempotent: they cache downloads and rebuild `data/processed/` from scratch on every run.
The `.ipynb` files hold the full reproducible code; the `reports/*.html` are the clean
chart-and-narrative exports (code stripped via `--no-input`) intended for GitHub Pages.

## Methodological notes & honest limitations

- **Scope.** All headline series use the **stationary** scope (activity aggregate `20-99`), which is
  consistent across all years; aviation (`10`) is analysed separately (data from 2012). The 2025 figures are
  EEA's **expected/gap-filled** estimates and are flagged with `*` in charts.
- **Aggregates.** Sums of individual activity rows reproduce the official `20-99` totals to within rounding
  (verified for 2013 and 2024). EU-fund rows (NER 300, Modernisation Fund, Innovation Fund, RRF) are excluded.
- **UK exit.** The UK left the EU ETS at end-2020; like-for-like comparisons exclude it from both endpoints.
- **Counterfactual.** The business-as-usual line in Notebook 03 is a transparent two-point trend extrapolation
  (≈19 Gt cumulative "avoided" 2005–24) -an **upper-bound illustration**, not an econometric causal estimate
  of the ETS's contribution (no GDP/fuel-price controls).
- **Carbon↔power correlation** is annual/country-level vs. an hourly market-level price; sign-reliable,
  magnitude-not. The free-allocation share is a weak proxy for the carbon cost power generators actually face
  (they buy at auction).

## License & data

- **Code** (this repository) is licensed under the [MIT License](LICENSE). Feel free to reuse the
  analysis and scripts with attribution.
- **Data** is **not** ours — it remains property of its providers: the **EEA** (EU ETS compliance
  database) and **Ember** (wholesale electricity prices, CC BY 4.0). Download terms and attribution
  requirements of each provider apply.

## Author

**António Nogueira** — GitHub: [@AntonioNogueiraBioAI](https://github.com/AntonioNogueiraBioAI)