# Bangalore House Price Analysis

> I built this to understand what actually drives house prices 
> across Bangalore — and to find where you get the best value 
> for your money.
---

## Project Overview

End-to-end data analytics and machine learning project analysing real estate pricing trends across 241 locations in Bangalore. Includes a complete data cleaning pipeline, statistical outlier removal, 6 visualisations, and a Linear Regression model that predicts house prices with R² ≥ 0.80.

---

## Key Results

| Metric | Value |
|---|---|
| Raw dataset size | 13,320 rows |
| Final clean dataset | ~7,300 rows (after 3-stage outlier removal) |
| Unique locations analysed | 241 |
| Model | Linear Regression |
| R² Score | ≥ 0.80 |
| Cross-validation R² | ~0.83 (5-fold) |
| Top price predictor | Location + Total Sqft + BHK |

---

## Key Findings

1. **Location is the strongest price driver** — Rajaji Nagar, Hebbal, and Indiranagar command 2–3× the city median price per sqft.
2. **3 BHK is the most listed property type** — highest market demand across Bangalore.
3. **Price per sqft ranges from ₹267 to ₹1,76,000** — extreme market segmentation across neighbourhoods.
4. **Total sqft and BHK count are highly correlated (0.87)** — larger homes consistently have more bedrooms.
5. **Linear Regression explains 80%+ of price variance** — location, sqft, and BHK are the top 3 predictors.

---

## Project Structure

```
bangalore_price_analysis/
├── data/
│   ├── bengaluru_house_prices.csv     ← raw dataset
│   └── cleaned_bangalore.csv          ← cleaned (7,300 rows)
├── notebooks/
│   └── analysis.ipynb                 ← full analysis notebook
├── charts/
│   ├── 01_price_distribution.png
│   ├── 02_correlation_heatmap.png
│   ├── 03_top_locations_price.png
│   ├── 04_bhk_vs_price.png
│   ├── 05_sqft_vs_price_scatter.png
│   ├── 06_interactive_location_pps.html
│   └── 07_actual_vs_predicted.png
└── README.md
```

---

## Data Cleaning Pipeline

| Step | Action | Rows Remaining |
|---|---|---|
| Raw data | Load CSV | 13,320 |
| Drop irrelevant columns | Remove area_type, society, balcony, availability | 13,320 |
| Drop nulls | Remove missing values | 13,246 |
| Convert sqft ranges | "1200–1500" → 1350.0 | 13,200 |
| Remove sqft anomalies | < 300 sqft per BHK removed | 12,456 |
| Remove price/sqft outliers | Mean ± 1 std per location | ~10,200 |
| Remove BHK price anomalies | 2BHK priced > 3BHK in same location | ~7,300 |

---

## Visualisations

### 1. Price Distribution
![Price Distribution](charts/01_price_distribution.png)

### 2. Correlation Heatmap
![Correlation Heatmap](charts/02_correlation_heatmap.png)

### 3. Top 10 Locations by Average Price
![Top Locations](charts/03_top_locations_price.png)

### 4. BHK vs Price Distribution
![BHK vs Price](charts/04_bhk_vs_price.png)

### 5. Sqft vs Price Scatter
![Scatter Plot](charts/05_sqft_vs_price_scatter.png)

### 6. Actual vs Predicted Prices
![Model Performance](charts/07_actual_vs_predicted.png)

> Chart 6 is an interactive Plotly HTML — open `charts/06_interactive_location_pps.html` in your browser.

---

## Price Prediction

The trained model can predict prices for any Bangalore location:

```python
predict_price('Whitefield',    sqft=1000, bath=2, bhk=2)  # → ~₹52 Lakhs
predict_price('Rajaji Nagar',  sqft=2000, bath=3, bhk=3)  # → ~₹320 Lakhs
predict_price('Indiranagar',   sqft=1800, bath=3, bhk=3)  # → ~₹180 Lakhs
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/devivekrt/bangalore-house-price-analysis.git
cd bangalore-house-price-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter

# 3. Open notebook
jupyter notebook notebooks/analysis.ipynb
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Pandas | Data loading, cleaning, feature engineering |
| NumPy | Statistical calculations, outlier detection |
| Matplotlib | Static charts and visualisations |
| Seaborn | Heatmap and box plots |
| Plotly | Interactive HTML dashboard |
| Scikit-learn | Linear Regression, train/test split, cross-validation |
