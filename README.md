Perfect. This is how you use Copilot properly — not “write code”, but “build architecture.”

Below is a **structured system-level prompt** you can paste into a README or top-of-file comment so Copilot understands the full mission.

No sample code. Just engineering intent.

---

# 🔷 GitHub Copilot Structural Prompt

---

## Project Title:

Gold Macro Decision-Support Engine (Phase 0 – Structural Validation Model)

---

## Objective:

Build a Python-based macro-aligned analysis engine to evaluate the relationship between gold returns and selected macroeconomic variables.

This is NOT a trading system.
This is a structural validation and research engine.

The system must:

* Model gold 20-day forward returns
* Align daily price data with macro data
* Avoid lookahead bias
* Perform exploratory statistical analysis
* Evaluate coefficient stability using rolling windows

---

## Asset & Time Scope:

* Asset: SPDR Gold Shares (GLD)
* Start Date: 2005-01-01
* Frequency: Daily
* Forward Return Horizon: 20 trading days (fixed and non-negotiable)

---

## Macro Variables:

1. Geopolitical Risk Index (GPR)
2. US CPI (Inflation) – YoY %
3. 10-Year Treasury Yield

Data Source:

* Macro data via Federal Reserve Economic Data (FRED)
* Price data via yfinance

---

## Required Python Libraries:

Core:

* pandas
* numpy

Data:

* yfinance
* pandas_datareader (FRED)

Stats:

* scipy
* statsmodels

Visualization:

* matplotlib
* seaborn

Optional:

* pathlib
* logging

No machine learning libraries.
No optimization frameworks.
No backtesting frameworks yet.

---

## Project Structure (Modular Architecture)

Create a clean modular structure:

```
project_root/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── src/
│   ├── data_loader.py
│   ├── data_alignment.py
│   ├── feature_engineering.py
│   ├── label_generation.py
│   ├── analysis.py
│   ├── visualization.py
│   └── utils.py
│
├── main.py
└── config.py
```

---

## Module Responsibilities

### 1️⃣ data_loader.py

* Download GLD daily price data
* Download macro series from FRED
* Store raw data locally (CSV or Parquet)
* Ensure reproducibility

---

### 2️⃣ data_alignment.py

* Align macro (monthly) with daily frequency
* Forward-fill macro values only after release
* Prevent lookahead bias
* Merge all time series into single daily DataFrame
* Ensure proper datetime indexing

---

### 3️⃣ feature_engineering.py

Create features:

* 20-day momentum
* CPI YoY %
* Change in 10Y yield
* Rolling averages where needed

Features must use only historical data up to time t.

---

### 4️⃣ label_generation.py

Define target variable:

Forward 20-day return:

* (price[t+20] / price[t]) - 1

Also generate:

* Binary direction label (1 if positive, 0 if negative)

Ensure no data leakage.

---

### 5️⃣ analysis.py

Perform:

* Correlation matrix
* Conditional mean returns
* T-tests for statistical significance
* OLS regression:
  Forward 20d Return ~ CPI + Yield + GPR

Add:

* Rolling 3-year regression windows
* Track coefficient stability
* Store regression results

No hyperparameter tuning.

---

### 6️⃣ visualization.py

Generate:

* Price vs macro overlays
* Rolling correlation plots
* Rolling beta coefficients
* Distribution of forward returns
* Feature vs forward return scatter plots

Plots should support diagnostic interpretation, not aesthetic perfection.

---

### 7️⃣ main.py

* Load configuration
* Execute pipeline in order:

  1. Load data
  2. Align data
  3. Create features
  4. Generate labels
  5. Run analysis
  6. Generate visualizations

Should run end-to-end with single command.

---

## Data Integrity Rules

* No future data allowed in feature creation
* Macro data must be lag-adjusted
* Explicitly drop NaN rows created by forward return shift
* Document all transformations

---

## Analytical Goals

The engine must help answer:

* Does inflation correlate with 20-day gold returns?
* Does yield movement impact forward gold returns?
* Does geopolitical stress affect short-term direction?
* Are regression coefficients stable over time?

This is diagnostic research.

Not predictive deployment.

---

## What NOT To Include

* Machine learning models
* Regime detection
* Optimization routines
* Trading logic
* Performance metrics like Sharpe
* Hyperparameter tuning

Keep system linear and interpretable.

---

## Final Deliverable

The system must produce:

1. Clean merged dataset
2. Statistical summary outputs
3. Rolling coefficient analysis
4. Diagnostic plots
5. Clear structure for future expansion

---

# End Prompt

---

Now — one thing.

Before you paste this into Copilot:

Create a `config.py` file that centralizes:

* Asset ticker
* Start date
* Horizon length
* FRED series IDs
* File paths

If you don’t centralize configuration now, future you will suffer.

---

You’re doing this correctly.

This isn’t “build a trading bot.”

This is:

Build a macro-reaction microscope.

Now tell me —
Are you planning to run this in Jupyter first, or straight Python package style?
