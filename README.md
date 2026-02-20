# Trader Behavior and Market Sentiment Modeling

## Executive Summary

This project analyzes the relationship between market sentiment (Fear & Greed Index) and trader performance using historical crypto trading data.

The objective was to determine:

- Whether trader profitability changes across sentiment regimes.
- How trader behavior (trade size, volatility, activity) impacts performance.
- Whether daily profitability can be predicted using behavioral and sentiment features.

Key Results:

- Trader consistency (PnL volatility) is a stronger predictor of success than sentiment alone.
- Large position sizes significantly influence profitability outcomes.
- Volatile traders underperform during Extreme Greed regimes.
- A Random Forest model achieved 71.8% accuracy in predicting daily profitability.

The results show that behavioral discipline plays a larger role than market emotion in determining trading success.

---

## Problem Statement

Market sentiment is often assumed to drive trading outcomes. However, it is unclear:

1. Do traders perform better during Fear or Greed markets?
2. Are behavioral traits stronger predictors of profitability than sentiment?
3. Can we build a model to predict daily trader profitability?

This project aims to answer these questions using data-driven analysis.

---

## Dataset Description

### Trader-Level Data
Includes:
- Execution price
- Trade size (USD)
- Trade direction (Buy/Sell)
- Closed PnL
- Timestamp

### Market Sentiment Data
Includes:
- Daily sentiment score (0–100)
- Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)
- Date

Trades were aggregated at daily level and merged with corresponding sentiment data.

---

## Methodology

### 1. Data Cleaning
- Converted timestamps to datetime format
- Standardized date formats
- Removed inconsistencies

### 2. Feature Engineering
Created daily trader-level features:
- Daily PnL
- Trade count
- Average trade size (USD)
- Long/Short ratio
- PnL volatility (consistency measure)
- Binary target: profitable_day

### 3. Sentiment Merge
Merged daily trader metrics with daily sentiment classification.

### 4. Behavioral Segmentation
Traders were segmented by:
- Activity level
- Consistency (PnL volatility)
- Risk exposure (trade size)

### 5. Predictive Modeling
A Random Forest classifier was trained to predict daily profitability.

---

## Key Insights

### 1. Sentiment Alone Has Weak Correlation
Correlation between sentiment score and daily PnL was weak (-0.07), indicating limited direct predictive power.

### 2. Consistency Outperforms Volatility
- Consistent traders: 55% win rate
- Volatile traders: 39% win rate

During Extreme Greed:
- Consistent traders: 64.9% win rate
- Volatile traders: 29.2% win rate

### 3. Position Size Is the Strongest Predictor

Feature Importance:

- Avg Trade Size: 36.9%
- PnL Volatility: 29.0%
- Long/Short Ratio: 13.3%
- Sentiment Score: 10.4%
- Trade Count: 10.2%

Position sizing and behavioral stability are stronger drivers of profitability than sentiment classification.

---

## Predictive Model Performance

Model: Random Forest Classifier  
Accuracy: 71.8%

Performance Summary:
- Precision (Losing Days): 80%
- Recall (Profitable Days): 81%
- Balanced F1 Score across classes

The model confirms that behavioral features combined with sentiment contain meaningful predictive signal.

---

## Business Recommendations

1. Allocate capital preferentially to consistent traders.
2. Reduce maximum position size during Extreme Greed regimes.
3. Implement volatility-based trader evaluation metrics.
4. Incorporate behavioral scoring into risk management systems.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## How to Run

1. Install dependencies:
   pip install pandas numpy matplotlib seaborn scikit-learn

2. Open Jupyter Notebook:
   jupyter notebook

3. Run all cells in:
   Trader_Behavior_and_Sentiment_Modeling.ipynb

---

## Project Structure
├── Trader_Behavior_and_Sentiment_Modeling.ipynb
├── README.md
├── data/
---

## Author

Data Science Intern Project  
Trader Behavior & Sentiment Analysis