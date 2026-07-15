<div align="center">

<img src="assets/tunindex-banner.svg" alt="TUNindex volatility analysis banner" width="100%">

# TUNindex Volatility Analysis & Forecasting

**Structural breaks · GARCH family · Long memory · Leverage effects · ANN-TGARCH**

Master's thesis project by **Yasmine Sellaouti**  
EDC Paris Business School · Academic supervisor: **Dr. Hassen RAÏS**

[Clean notebook](notebooks/TUNindex_Volatility_Analysis.ipynb) ·
[Original notebook](archive/TUNindex_original.ipynb) ·
[Full thesis](reports/TUNindex_Volatility_Thesis.pdf) ·
[Methodology](docs/methodology.md) ·
[Model card](docs/model-card.md)

</div>

## Project overview

This research examines the volatility dynamics of **TUNindex**, Tunisia's
principal stock-market index. It combines financial econometrics and machine
learning to study:

- volatility clustering and persistence;
- asymmetry and leverage effects;
- long-memory behavior;
- structural breaks around the 2011 Tunisian Revolution;
- the effects of the 2008 financial crisis and COVID-19;
- hybrid ANN-TGARCH volatility forecasting.

The final thesis covers **3 January 2000 to 8 April 2026**.

## Research question

Do advanced GARCH-family models and hybrid machine-learning methods improve
the modeling and forecasting of TUNindex volatility compared with a standard
GARCH specification?

## Main findings

| Question | Finding |
|---|---|
| Structural stability | Strong evidence of regime change around 2010-2011 |
| Pre-revolution model | **GARCH(1,1)** |
| Post-revolution models | **TGARCH(1,1)** and **APGARCH(1,1)** |
| Pre-revolution asymmetry | Significant in EGARCH |
| Post-revolution leverage | Captured by TGARCH and APGARCH |
| Long memory | FIGARCH evidence in both regimes |
| 2008 crisis | Significant increase in volatility |
| COVID-19 | Mild effect, significant only at the 10% level |
| Hybrid forecasting | ANN improves stored TGARCH forecast metrics |

## Structural breaks

The thesis combines exogenous and endogenous break analysis.

- The 2011 Revolution is validated as a meaningful regime shift.
- Quandt-Andrews identifies **17 September 2004**.
- Bai-Perron selects two breaks:
  - **17 September 2004**
  - **10 November 2010**
- The second endogenous break occurs immediately before the revolution,
  supporting the pre/post-revolution modeling strategy.

![Structural break detection](assets/figures/structural-break-detection.png)

## Volatility and regime behavior

![Pre- and post-revolution returns](assets/figures/pre-post-revolution-returns.png)

The post-revolution regime differs statistically from the earlier period,
especially in absolute and squared returns. This indicates that the political
transition affected conditional variance more strongly than average returns.

## Econometric model strategy

```mermaid
flowchart LR
    A[TUNindex prices and returns] --> B[Cleaning and exploratory analysis]
    B --> C[Stationarity and ARCH tests]
    C --> D[Structural break analysis]
    D --> E[Pre-revolution regime]
    D --> F[Post-revolution regime]
    E --> G[MA1-GARCH family]
    F --> H[AR1-GARCH family]
    G --> I[GARCH EGARCH TGARCH APGARCH FIGARCH]
    H --> I
    I --> J[Residual validation and forecast comparison]
    J --> K[Select GARCH before revolution]
    J --> L[Select TGARCH or APGARCH after revolution]
    L --> M[ANN-TGARCH enhancement]
```

Student-t innovations are used because financial returns exhibit heavy tails.

## Crisis effects

Selected variance-equation findings reported in the thesis:

| Event | Estimated effect |
|---|---:|
| 2008 financial crisis | **+0.111148** |
| COVID-19 | **+0.02248** |

The 2008 crisis materially increases volatility. COVID-19 has a smaller
effect and does not improve the model sufficiently to justify retaining the
dummy in later specifications.

## ANN-TGARCH results

The stored notebook experiment uses TGARCH parameters as the basis for a
feed-forward neural-network forecast.

| Metric | Training | Test |
|---|---:|---:|
| RMSE | 0.125957 | **0.073039** |
| MAE | 0.069359 | **0.051268** |
| Theil U | 0.123877 | **0.092032** |

![ANN-TGARCH forecast](assets/figures/ann-tgarch-actual-vs-predicted.png)

Lower test metrics indicate close alignment between predicted and observed
volatility in the stored experiment. Re-estimation may produce small
differences across runtimes and data revisions.

## Repository structure

```text
.
├── .github/workflows/python-checks.yml
├── archive/TUNindex_original.ipynb
├── assets/
│   ├── thesis-cover.png
│   ├── tunindex-banner.svg
│   └── figures/
├── data/README.md
├── docs/
│   ├── methodology.md
│   ├── model-card.md
│   └── reproducibility.md
├── notebooks/TUNindex_Volatility_Analysis.ipynb
├── reports/TUNindex_Volatility_Thesis.pdf
├── results/
├── src/tunindex_volatility/
│   ├── ann.py
│   ├── data.py
│   ├── diagnostics.py
│   ├── metrics.py
│   ├── models.py
│   ├── pipeline.py
│   └── structural_breaks.py
├── tests/
├── CITATION.cff
├── environment.yml
├── LICENSE
├── pyproject.toml
└── requirements.txt
```

## Quick start

### 1. Clone

```bash
git clone https://github.com/YOUR-USERNAME/tunindex-volatility-forecasting.git
cd tunindex-volatility-forecasting
```

### 2. Install

```bash
python -m venv .venv
pip install -r requirements.txt
```

For the ANN component:

```bash
pip install -r requirements-ann.txt
```

### 3. Add the dataset

Place the historical CSV at:

```text
data/Tunindex Data final - CSV Copy.csv
```

See [data/README.md](data/README.md).

### 4. Run the notebook

```bash
jupyter notebook notebooks/TUNindex_Volatility_Analysis.ipynb
```

### 5. Run the command-line comparison

```bash
python -m tunindex_volatility.pipeline       --data "data/Tunindex Data final - CSV Copy.csv"
```

## Transparency and reproducibility

- The exact uploaded notebook is preserved in `archive/`.
- A cleaned notebook provides a coherent Python workflow.
- The full final thesis is included.
- The final thesis extends the sample to April 2026.
- Some original notebook outputs are intermediate results ending in 2024.
- Raw market data is excluded from version control.
- Statistical results may vary slightly across data and library versions.

## Limitations

- volatility is latent and must be proxied or estimated;
- structural breaks can affect apparent persistence and long memory;
- market liquidity and data revisions may influence results;
- the ANN experiment is sensitive to sample splits and architecture choices;
- volatility predictability does not imply predictable abnormal returns;
- this repository is research material, not investment advice.

## Potential improvements

- rolling and expanding-window backtesting;
- Diebold-Mariano forecast comparison;
- realized-volatility proxies if intraday data becomes available;
- Bayesian or regime-switching GARCH models;
- LSTM and ensemble hybrid forecasting;
- explainability and uncertainty intervals for ANN forecasts;
- robustness testing across Tunisian sector indices.

## Thesis cover

<img src="assets/thesis-cover.png" alt="Thesis cover" width="380">

## License

Repository code is released under the [MIT License](LICENSE). The thesis,
external references and historical market data remain subject to their
original rights and terms.

## Author

**Yasmine Sellaouti**
