# Trader Behavior Insights Using Market Sentiment

## Objective
This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader behavior on the Hyperliquid platform.  
The objective is to understand how profitability, trade direction, and risk-taking behavior change across different sentiment regimes and to uncover patterns that can drive smarter trading strategies.

---

## Datasets Used
1. **Bitcoin Fear & Greed Index**
   - Provides daily market sentiment classifications such as Fear, Greed, Extreme Fear, Extreme Greed, and Neutral.

2. **Hyperliquid Historical Trader Data**
   - Contains trade-level information including account, trade direction (BUY/SELL), position size, timestamps, and closed PnL.

> Note: Raw datasets are not included in this repository as they were provided separately as part of the assignment.

---

## Project Structure

ds_assignment/
├── notebook_1.ipynb
├── csv_files/
│ ├── sentiment_summary.csv
│ ├── side_sentiment_summary.csv
│ ├── trader_metrics.csv
│ └── top_20_traders.csv
├── outputs/
│ ├── avg_pnl_by_sentiment.png
│ ├── winrate_by_sentiment.png
│ ├── avg_pnl_by_side_sentiment.png
│ └── leverage_vs_pnl.png
├── ds_report.pdf
└── README.md


---

## Analysis Overview
- Merged trader activity with daily market sentiment data
- Analyzed trader performance across different sentiment regimes
- Compared BUY vs SELL (long vs short) behavior
- Studied risk behavior using derived effective leverage
- Evaluated trader-level performance and consistency

---

## Key Insights
- SELL (short) trades significantly outperform BUY trades during Greed markets, indicating strong contrarian behavior.
- Fear markets exhibit higher volatility and reward disciplined positioning.
- Extreme Greed shows higher win rates but weaker risk–reward.
- High leverage does not consistently lead to higher profitability.
- A small number of traders generate disproportionate profits through asymmetric payoff strategies.

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Google Colab

---

## Notebook Access
All analysis was performed using Google Colab.

📎 **Colab Notebook Link:**  
(https://colab.research.google.com/drive/1Cv8kZpkXd5y2E048T4L2rleSwSkVn4A2?usp=sharing)

---

## Author
**Narjis Faroza Haqqani**  
Junior Data Scientist – Trader Behavior Insights
