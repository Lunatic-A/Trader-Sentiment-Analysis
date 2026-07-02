# Trader Sentiment Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

The objective is to explore how different market sentiment conditions (Fear, Greed, Neutral, and Extreme Greed) influence trading performance and to generate insights that can support better trading strategies.

---

## Dataset

### 1. Historical Trader Data
Contains historical trading records including:
- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side
- Closed PnL
- Fee
- Timestamp
- Direction

### 2. Bitcoin Fear & Greed Index
Contains daily market sentiment information including:
- Date
- Sentiment Classification
- Fear & Greed Value

---

## Project Workflow

1. Load both datasets.
2. Explore and understand the data.
3. Clean the datasets.
4. Convert timestamps into a common date format.
5. Merge trader data with market sentiment.
6. Perform exploratory data analysis (EDA).
7. Compare trader performance across market sentiment categories.
8. Identify the most profitable traders and cryptocurrencies.
9. Generate visualizations.
10. Summarize insights and trading recommendations.

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

---

## Project Structure

```
Trader-Sentiment-Analysis/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── images/
│
├── report/
│   └── report.md
│
├── README.md
└── requirements.txt
```

---

## Key Insights

- Fear accounted for the highest trading activity.
- Greed produced the highest average profit per trade.
- Overall profits were significantly higher than total losses.
- Trading performance varied across market sentiment categories.
- A small number of traders generated a large share of the total profits.

---

## Conclusion

The analysis indicates that Bitcoin market sentiment has a measurable relationship with trader performance. While traders achieved the highest average profit during Greed periods, Fear periods contributed the highest total realized profit due to greater trading activity.

These findings suggest that market sentiment can serve as a useful supporting indicator when combined with disciplined risk management and sound trading strategies.

---

## Author

Prepared as part of the Round-0 Data Analysis Assignment.