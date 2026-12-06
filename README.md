# Ecommerce Customer Behavior Analysis

An Exploratory Data Analysis (EDA) project on 500 customers of an online clothing store.
The project analyzes customer behavior and purchase patterns — how membership length,
time on the mobile app and time on the website relate to yearly spending.

**Live Streamlit App:** <!-- LIVE_APP_LINK --> (link added after deployment on share.streamlit.io)

## Files in this repo

- `analysis.ipynb` — full notebook analysis: 9 research questions (Part 1) and the complete
  step-by-step EDA (Part 2): basic analysis, missing values, duplicates, outliers (IQR rule),
  univariate and bivariate analysis, answers to every question, and the conclusion.
- `app.py` — Streamlit dashboard with sidebar filters, 4 key numbers, 6 graphs
  (univariate, bivariate, correlation heatmap and a segment comparison), a raw-data
  checkbox and the main findings.
- `ecommerce_customers.csv` — the dataset (500 customers, 8 columns).
- `requirements.txt` — the Python packages used.

## 3 Key Findings

1. **Length of Membership is the strongest driver of yearly spending** (correlation 0.81) —
   loyal, long-term customers spend the most.
2. **Time on App matters, Time on Website does not** — app time correlates 0.50 with spending,
   website time is almost 0 (-0.00), even though customers spend more total time on the website.
3. **Loyal members are worth much more** — members of over 4 years spend about $570/year on
   average, compared to about $370/year for new members (2 years or less). The Top 10 spenders
   are almost all long-term members.

## How to run the app locally

```bash
pip install -r requirements.txt
streamlit run app.py
```
