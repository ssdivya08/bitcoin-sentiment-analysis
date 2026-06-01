# Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using:

* Historical Hyperliquid trading data
* Bitcoin Fear & Greed Index

The objective is to identify how market sentiment affects profitability, win rates, trading activity, and directional trading performance.

---

## Dataset Information

### Historical Trader Data

Contains:

* Account
* Coin
* Execution Price
* Size Tokens
* Size USD
* Side
* Direction
* Closed PnL
* Timestamp

Total Records: 211,224

### Fear & Greed Index

Contains:

* Date
* Classification
* Fear & Greed Score

Total Records: 2,644

---

## Methodology

1. Data Cleaning and Validation
2. Timestamp Standardization
3. Date-Based Dataset Merging
4. Exploratory Data Analysis
5. Sentiment-Based Performance Evaluation
6. Directional Trading Analysis

---

## Key Findings

### 1. Extreme Greed Produced Highest Profitability

* Average PnL: 67.89
* Win Rate: 46.49%

### 2. Fear Generated Largest Total Profit

* Total PnL: 3.36 Million
* Trade Count: 61,837

### 3. Extreme Fear Showed Weakest Performance

* Win Rate: 37.06%

### 4. Market Sentiment Influences Trading Outcomes

Trader profitability and trading frequency varied significantly across sentiment categories.

### 5. Direction Matters

* Short-oriented trades performed strongly during Fear periods.
* Long-oriented strategies performed better during Greed and Extreme Greed periods.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Google Colab

---

## Repository Structure

```text
bitcoin-sentiment-analysis/
│
├── historical_data.csv
├── fear_greed_index.csv
├── analysis.ipynb
├── report.pdf
├── README.md
└── .gitignore
```

---

## Conclusion

The analysis demonstrates a meaningful relationship between Bitcoin market sentiment and trader performance. Incorporating sentiment indicators into trading strategies can improve decision-making, risk management, and profitability.
