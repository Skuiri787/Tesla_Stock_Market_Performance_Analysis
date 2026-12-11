# 🚗 Tesla Stock Market Performance Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Machine_Learning-Unsupervised-8A2BE2?style=for-the-badge" alt="Unsupervised ML"/>
  <img src="https://img.shields.io/badge/Domain-Stock_Market-CC0000?style=for-the-badge" alt="Stock market"/>
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" alt="Completed"/>
</p>

<p align="center">
  <b>Exploring 12 years of Tesla stock behaviour through EDA, feature engineering, statistical testing, and unsupervised clustering.</b>
</p>

---

## 📌 Project Overview

This project analyses Tesla (TSLA) historical daily stock data from **30 June 2010 to 19 September 2022**, covering **3,077 trading sessions**. The objective is to identify distinct market-behaviour regimes and understand how price movements, volatility, and trading activity vary across those regimes.

The analysis applies **K-Means, Gaussian Mixture Models (GMM), and DBSCAN** to engineered market features, then profiles the resulting groups and evaluates whether they differ statistically.

### 🖼️ Project Overview

<p align="center">
  <img src="assets/TSA_overview.webp" alt="Tesla Stock Market Performance Analysis — project overview" width="100%"/>
</p>

---

## 🎯 Objectives

- 🧹 Clean and validate historical daily OHLCV data.
- 🛠️ Engineer price-behaviour, return, volatility, and volume features.
- 📊 Explore long-term price trends and market activity.
- 🧩 Segment trading sessions using K-Means, GMM, and DBSCAN.
- 🧪 Evaluate cluster quality and test differences between market regimes.
- 💡 Translate analytical results into risk-focused business observations.

## 🗂️ Dataset

The dataset contains daily Tesla stock-market observations with the following fields:

| Column | Description |
|---|---|
| Date | Trading date |
| Open | Opening price |
| High | Highest price during the session |
| Low | Lowest price during the session |
| Close | Closing price |
| Adj Close | Adjusted closing price |
| Volume | Number of shares traded |

- **Period:** 30 June 2010 – 19 September 2022
- **Observations:** 3,077 trading sessions
- **Source file referenced in the notebook:** `Tesla_data.csv`

## ⚙️ Workflow & Methodology

| Stage | What was done |
|---|---|
| 1. Data preparation | Date parsing, chronological sorting, data checks, and cleaning |
| 2. Feature engineering | Derived return, price-range, intraday behaviour, and volume features |
| 3. Exploratory analysis | Price trends, distributions, volatility, returns, and trading volume |
| 4. Feature scaling | Standardization of selected features for clustering |
| 5. Clustering | K-Means, Gaussian Mixture Model, and DBSCAN |
| 6. Evaluation | Silhouette analysis, AIC/BIC, cluster profiling, and statistical tests |
| 7. Interpretation | Market-regime descriptions and risk-focused recommendations |

### 🤖 Machine Learning Algorithms

- **K-Means Clustering** — groups trading sessions into four interpretable market-behaviour clusters.
- **Gaussian Mixture Model (GMM)** — models probabilistic membership across market regimes.
- **DBSCAN** — explores dense groups and identifies observations that do not fit dense regions.

### 🧪 Statistical Analysis

The project includes cluster comparisons and statistical testing using methods reported in the analysis, including **ANOVA, Kruskal–Wallis, Levene’s test, and Tukey comparisons**.

---

## 📈 Key Results & Insights

### K-Means: Four market regimes

| Market regime | Trading days | Share | Median daily return |
|---|---:|---:|---:|
| 🟢 Stable / normal days | 1,718 | 56% | +0.14% |
| 🔵 Low-volume early era | 590 | 19% | +0.05% |
| 🔴 High-volatility sell-off | 386 | 13% | -4.38% |
| 🟣 High-volatility rally | 382 | 12% | +4.81% |

### 📍 Historical market highlights

| Metric | Result |
|---|---:|
| IPO price referenced in the presentation | $1.59 |
| September 2022 price referenced in the presentation | $309.07 |
| Approximate growth over the period | 195× |
| Analysed-period all-time high | $409.97 (4 Nov 2021) |
| Reported maximum drawdown | 60.6% |
| Drawdown trough | 18 Mar 2020 |
| K-Means silhouette score (4 clusters) | 0.3508 |
| GMM silhouette score (4 components) | 0.3088 |

### 💡 What the results suggest

- Most trading sessions were assigned to the stable/normal regime.
- High-volatility rally and sell-off regimes represent similar proportions of the observations.
- Cluster separation is moderate, indicating that market behaviours overlap rather than forming perfectly distinct groups.
- The clusters are useful for describing historical market regimes and risk patterns; they should **not** be treated as direct buy/sell signals.

---

## 🧰 Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn"/>
</p>

**Libraries:** pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy, and statsmodels.

## 📁 Repository Structure

```
Tesla-Stock-Market-Performance-Analysis/
│
├── Tesla_Stock_Clustering_Analysis.ipynb
├── Tesla_Stock_Analysis_Report.docx
├── Tesla_Stock_Analysis_ppt.pptx
├── assets/
│   └── TSA_overview.webp
└── README.md
```

## 🚀 How to Run the Notebook

1. Clone or download this repository.
2. Open `Tesla_Stock_Clustering_Analysis.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Install the required libraries if they are not already available:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels
   ```

4. Make sure the source dataset `Tesla_data.csv` is available at the path expected by the notebook. Update the path if necessary.
5. Run the notebook cells in sequence.

## 📚 Project Deliverables

- 📓 **Python Notebook:** data preparation, EDA, feature engineering, clustering, and evaluation.
- 📄 **Project Report:** written documentation of the analysis and findings.
- 📊 **Presentation:** visual summary of the project, methodology, and results.

## ⚠️ Disclaimer

This is a historical and educational data-analysis project. Unsupervised clustering describes patterns in the analysed data; it does not establish predictive accuracy, guarantee future performance, or constitute investment advice.

---

<p align="center">
  <b>Created by Shubham Prasad Kuiri</b><br/>
  <sub>Data Analytics • Python • Exploratory Data Analysis • Unsupervised Machine Learning</sub>
</p>
