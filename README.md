# Tesla Stock Market Performance Analysis

An unsupervised machine learning project exploring 12 years of Tesla (TSLA) daily stock-market behaviour using exploratory data analysis, statistical testing, and clustering.

## Project overview

This project analyses **3,077 daily trading sessions** from **30 June 2010 to 19 September 2022**. Engineered price-behaviour and trading-activity features are used to group trading days into interpretable market conditions.

The goal is to distinguish relatively stable sessions from high-volatility rallies, sell-offs, and unusual trading behaviour—not to generate a direct buy/sell signal.

## Objectives

1. Understand and clean the daily OHLCV data.
2. Engineer price-behaviour and volume features.
3. Explore long-term trends, returns, volatility, and trading activity.
4. Segment trading days using K-Means, Gaussian Mixture Models (GMM), and DBSCAN.
5. Evaluate cluster quality and test whether groups differ statistically.
6. Translate the analysis into risk-focused observations and recommendations.

## Dataset

The project uses daily Tesla stock data with the fields Date, Open, High, Low, Close, Adjusted Close, and Volume. The presentation identifies 3,077 sessions covering 30 June 2010–19 September 2022. The original course-provided dataset is referenced as `Tesla_data.csv`.

## Methodology

### Data preparation and feature engineering
- Parse dates and sort observations chronologically.
- Check OHLC consistency.
- Engineer relative price and activity features, including daily returns, intraday change, price range, and log volume.
- Standardize selected relative features before clustering.

Relative features help prevent changes in Tesla's nominal share price over time from dominating the clustering.

### Exploratory data analysis
Examine long-term price movement, distributions, returns, volume, volatility, rolling statistics, and time-series behaviour.

### Unsupervised learning
- **K-Means:** evaluated across multiple cluster counts; the presentation reports a four-cluster solution with a silhouette score of **0.3508**.
- **Gaussian Mixture Model:** provides probabilistic cluster membership; the four-component solution reports a silhouette score of **0.3088**.
- **DBSCAN:** used to identify dense groups and irregular/outlier sessions.

### Evaluation and statistical testing
The project uses silhouette analysis, GMM AIC/BIC, cluster profiling, and statistical tests including ANOVA, Kruskal-Wallis, Levene, and Tukey comparisons.

## Selected results

The four-cluster K-Means interpretation in the presentation is:

| Market condition | Trading days | Share of days | Median daily return |
|---|---:|---:|---:|
| Stable / normal days | 1,718 | 56% | +0.14% |
| Low-volume early era | 590 | 19% | +0.05% |
| High-volatility sell-off | 386 | 13% | -4.38% |
| High-volatility rally | 382 | 12% | +4.81% |

Additional observations reported in the presentation:
- Tesla rose from **$1.59** at its June 2010 IPO to **$309.07** in September 2022, approximately **195×** growth.
- The reported maximum drawdown was **60.6%**, with the trough on 18 March 2020.
- The all-time high in the analysed period was **$409.97** on 4 November 2021.
- The four K-Means clusters have moderate separation; market states overlap rather than forming perfectly distinct groups.
- The sell-off and rally groups are similar in frequency, so the clusters should be interpreted as market-risk regimes, not trading signals.

## Tools and libraries

Python, Jupyter Notebook, pandas, NumPy, scikit-learn, statsmodels, SciPy, Matplotlib, and Seaborn.

## Repository contents

- `Tesla_Stock_Clustering_Analysis.ipynb` — Jupyter notebook containing the analysis and clustering workflow.
- `Tesla_Stock_Analysis_Report.docx` — written project report.
- `Tesla_Stock_Analysis_ppt.pptx` — project presentation.

## How to explore

1. Open the Jupyter notebook in JupyterLab, Jupyter Notebook, or Google Colab.
2. Install the required Python libraries.
3. Place the source dataset (`Tesla_data.csv`) in the location expected by the notebook, or update the notebook's data path.
4. Run the notebook cells in order.

## Important note

This is a historical, educational analysis of market behaviour. Clustering is unsupervised and does not establish predictive accuracy or provide financial advice. Past market patterns do not guarantee future performance.

---

**Author:** Shubham Prasad Kuiri  
**Project:** Unsupervised Machine Learning — Tesla Stock Market Performance Analysis
