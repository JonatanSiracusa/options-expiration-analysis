# Options Expiration Analysis

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/status-75%25%20complete-yellow?style=for-the-badge"/>
</p>

Quantitative study of bimonthly options expiration cycles applied to **GGAL** (Grupo Financiero Galicia) from 2000 to present — analyzing price behavior, conditional probabilities, and volume patterns across more than two decades of Argentine market history.

> Although this project focuses on GGAL, the methodology is fully transferable to any asset with listed options.

---

## Overview

Every two months, options on GGAL expire. In the days leading up to expiration, price behavior follows patterns that can be studied, quantified, and expressed as conditional probabilities. This project maps those patterns across every expiration cycle since 2000 — including Argentina's most severe financial crises — to build a probabilistic framework for understanding where the price is likely to be at expiration given its current position in the cycle.

---

## What this project does

**Core analysis**
- Downloads historical price and volume data via `yfinance`
- Maps each bimonthly expiration cycle from `t-45` to `t0`
- Calculates, for each day in the cycle, the distance in percentage points from the current price to the final expiration close
- Computes **conditional probabilities**: given the price position at `t-N`, what is the probability of closing above or below the strike at expiration?

**Visualizations**
- Evolution of price for each expiration cycle from `t-50` to `t0` — all cycles overlaid on a single chart
- Probability cones showing likely price ranges at expiration from any given day in the cycle
- Volume analysis across the expiration cycle

---

## Roadmap

**Planned extensions:**

- **Volatility regimes** — compare price behavior in high vs. low volatility expiration cycles
- **Electoral years** — isolate cycles occurring during Argentine electoral periods and quantify their impact on price behavior
- **Crisis vs. normal market** — segment cycles by macroeconomic context (2001, 2018 FX crisis, 2019 PASO shock, 2023)
- **Seasonality** — identify months where expiration behavior is more predictable
- **Momentum analysis** — assess whether the trend in the last N days before expiration predicts the final close
- **Volume-based signals** — use volume data to identify anomalous accumulation or distribution patterns near expiration

---

## Key context: why GGAL from 2000?

GGAL is one of the most actively traded stocks in the Argentine market, with a long history of listed options. The dataset starts one year before Argentina's **2001 financial crisis** — one of the largest sovereign defaults in history — and covers subsequent crises, currency devaluations, capital controls, and extreme volatility events.

This makes the dataset an exceptionally rich testing ground for options behavior analysis under stress conditions.

---

## Results & outputs

- 📊 **Interactive Bloomberg-style charts** (Plotly):
  - Price evolution for each expiration cycle overlaid (`t-50` to `t0`)
  - Conditional probability distributions at each point in the cycle
  - Volume behavior across the expiration calendar
- 📋 **Probability tables** showing expected price ranges at expiration from any given day

---

## Tech stack

| Tool | Purpose |
|---|---|
| `Python` | Core language |
| `pandas` / `NumPy` | Data manipulation and numerical computation |
| `statsmodels` | Statistical analysis and probability modeling |
| `scipy` | Probability distributions |
| `yfinance` | Historical price and volume data |
| `Plotly` | Interactive visualizations |
| `Jupyter Notebook` | Development and presentation environment |

---

## Project structure

```
options-expiration-analysis/
│
├── notebooks/
│   └── options_expiration_analysis.ipynb  # Main analysis notebook
│
├── src/
│   └── (core Python modules and helper functions)
│
├── data/
│   └── (auto-downloaded via yfinance)
│
├── images/
│   └── (exported chart previews)
│
└── README.md
```

---

## How to run

```bash
# Clone the repository
git clone https://github.com/JonatanSiracusa/options-expiration-analysis.git
cd options-expiration-analysis

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook notebooks/options_expiration_analysis.ipynb
```

---

## Status

🟡 **75% complete** — core analysis and visualizations functional. Probability extensions and roadmap features in progress.

---

## Author

**Jonatan Siracusa**
[LinkedIn](https://www.linkedin.com/in/ajsiracusa) · [GitHub](https://github.com/JonatanSiracusa) · [Medium](https://jonatansiracusa.medium.com)
