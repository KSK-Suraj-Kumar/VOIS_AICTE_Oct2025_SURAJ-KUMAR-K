# 🏠 NYC Airbnb Market Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-1.5%2B-green?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

A comprehensive data science project analyzing New York City's Airbnb marketplace through exploratory data analysis, statistical modeling, and business insights.

## 📊 Project Overview

This analysis examines **80,000+ Airbnb listings** across NYC's five boroughs to uncover market patterns, pricing strategies, and performance metrics. The project provides actionable insights for hosts, guests, and real estate stakeholders using advanced data visualization and statistical analysis.

### 🎯 Key Research Questions

- **Market Structure**: Which property types and neighborhoods dominate NYC's short-term rental market?
- **Pricing Dynamics**: How do location, property characteristics, and fees correlate?
- **Host Performance**: What factors distinguish successful hosts from others?
- **Trust & Quality**: How do verification status and property features impact guest satisfaction?
- **Availability Management**: Do experienced hosts maintain better year-round availability?

## 🛠️ Technologies & Libraries

```python
# Core Data Science Stack
pandas          # Data manipulation and analysis
numpy           # Numerical computing
matplotlib      # Statistical visualization
seaborn         # Advanced plotting and statistical graphics
plotly          # Interactive visualizations

# Analysis Environment
jupyter         # Interactive development
python 3.8+     # Core language
```

## 📁 Project Structure

```
airbnb-nyc-analysis/
│
├── 📓 Airbnb Hotel Booking Analysis  # Main analysis notebook
├── 📄 README.md                                           # Project documentation
├── 📊 data/
│   └── Airbnb_Open_Data.csv                              # Raw dataset

```

## 📈 Key Findings & Insights

### Market Structure

- **Property Types**: Entire home/apartment listings dominate the NYC market
- **Geographic Distribution**: Significant variation in listing density across boroughs
- **Price Ranges**: Wide pricing spectrum reflecting NYC's diverse neighborhoods

### Host Performance Metrics

- **Top Hosts**: Sonder (NYC) leads with 111,921+ listings, indicating corporate presence
- **Verification Impact**: Minimal difference in review scores between verified vs. unverified hosts (3.27 vs 3.28)
- **Availability Patterns**: Weak positive correlation (r≈0.136) between host listing count and availability

### Pricing & Revenue

- **Price-Fee Correlation**: Strong positive correlation (r≈0.99) between listing price and service fees
- **Room Type Performance**: Hotel rooms show higher average review rates across boroughs
- **Revenue Optimization**: Clear opportunities for data-driven pricing strategies

## 📊 Visualizations & Analysis

The notebook includes comprehensive visualizations:

- **Distribution Analysis**: Histograms and box plots for key metrics
- **Geographic Mapping**: Borough-level listing concentration and pricing heatmaps
- **Correlation Analysis**: Regression plots and statistical relationship modeling
- **Comparative Studies**: Performance metrics across categories and segments

## 🔍 Methodology

### Data Processing Pipeline

1. **Data Cleaning**: Handle missing values, outliers, and data type conversions
2. **Feature Engineering**: Create derived metrics and categorical variables
3. **Exploratory Data Analysis**: Statistical summaries and distribution analysis
4. **Visualization**: Interactive charts and statistical plots
5. **Insight Generation**: Business-relevant interpretations and recommendations

### Statistical Techniques

- Pearson correlation analysis
- Descriptive statistics and summary metrics
- Comparative analysis across categorical variables
- Regression modeling for relationship exploration

## 📋 Future Enhancements

### Recommended Next Steps

1. **Advanced Statistical Testing**: Implement regression models to isolate verification, room type, and neighborhood effects
2. **Sentiment Analysis**: Analyze guest review text to identify satisfaction drivers
3. **Predictive Modeling**: Build machine learning models for demand forecasting and price optimization
4. **Time Series Analysis**: Incorporate temporal patterns and seasonality effects
5. **Competitive Analysis**: Compare performance metrics across similar markets
