# Hyperliquid Trader Behavior vs Bitcoin Fear & Greed Index
**Junior Data Scientist Assignment — PrimeTrade.ai**

This analysis investigates the relationship between Hyperliquid trader performance and Bitcoin market sentiment using the Fear & Greed Index. The objective is to identify behavioral patterns and derive actionable trading insights.

---

## Objective

Analyze how market sentiment impacts trader profitability, directional bias, and risk-taking behavior.  
Identify statistically significant relationships and segment traders into behavioral clusters.

---

## Datasets

The datasets were provided as part of the assignment.

### Hyperliquid Historical Trader Data
https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing

### Bitcoin Fear & Greed Index
https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing


After downloading, place both CSV files in the project root:
```
historical_trades.csv
fear_greed_index.csv
```

---

## Key Analyses

plots/
├── 01_overall_pnl.png
├── 02_sentiment_timeline.png
├── 03_pnl_by_sentiment.png
├── 04_pnl_boxplot.png
├── 06_long_short_sentiment.png
├── 07_symbol_sentiment_heatmap.png
├── 08_lagged_sentiment.png
├── 09_intraday_sentiment.png
├── 10_volume_sentiment.png
├── 12_trader_clusters_pca.png
├── 13_cluster_radar.png
├── 14_cluster_sentiment_heatmap.png
├── 15_contrarian_momentum.png
└── 16_cumulative_pnl_by_regime.png

---

## Methodology

1. Data preprocessing and timestamp normalization  
2. Merge trades with daily Fear & Greed sentiment  
3. Exploratory data analysis of PnL distributions  
4. Statistical significance testing  
5. Directional bias analysis (long vs short)  
6. Trader clustering using KMeans  
7. PCA visualization of trader clusters  
8. Contrarian vs momentum behavior classification  
9. Strategy-level performance evaluation  

---

## Key Findings

### Sentiment Significantly Impacts Profitability
Kruskal-Wallis test confirms statistically significant differences in PnL distributions across sentiment regimes (p < 0.001).

### Greed Regimes Show Strongest Mean Returns
Trades executed during Greed sentiment demonstrate higher mean PnL and improved win rate compared to Neutral conditions.

### Extreme Greed Shows Diminishing Returns
Although win rate increases, average PnL compresses in Extreme Greed, indicating overextended market conditions.

### Short Bias Dominates During Greed
Short trades outperform long trades during Greed regimes, suggesting contrarian opportunities.

### Contrarian Strategy Outperforms Momentum
Shorting into Greed sentiment produces higher mean PnL compared to momentum-following trades.

### Trader Clustering Reveals Three Archetypes
KMeans clustering identifies:

- **Precision Operators** — highest risk-adjusted returns  
- **Misaligned Size Traders** — large size, weaker timing  
- **Retail Core** — small size, trend-dependent profitability  

### Cluster × Sentiment Interaction
Precision operators remain profitable across regimes, while size-heavy traders underperform during Greed conditions.

### Lagged Sentiment Shows Predictive Signal
Previous-day sentiment exhibits measurable influence on next-day trader performance.

---


## Setup

Install dependencies:
```bash
pip install -r requirements.txt
```

Or manually:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

Run the notebook:
```bash
jupyter notebook trader_sentiment_analysis.ipynb
```

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

---

## Author

**Arushi Sagar**  
Junior Data Scientist Assignment — PrimeTrade.ai