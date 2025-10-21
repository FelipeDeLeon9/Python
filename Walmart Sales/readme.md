# 🛒 Walmart Sales Data Analysis

## 📋 Project Overview

End-to-end Python project for retail sales and economic factor analysis. This project implements comprehensive exploratory data analysis (EDA) with statistical testing, data quality assessment, and 20+ advanced visualizations to uncover business insights across sales performance, store operations, seasonal patterns, and external economic influences.

## 🎯 Objectives

- Analyze weekly sales patterns and distribution across Walmart stores
- Identify top and bottom performing stores
- Discover seasonal trends and temporal patterns
- Evaluate the impact of holidays on sales performance
- Examine correlations between sales and external economic factors (temperature, fuel prices, CPI, unemployment)
- Perform data quality assessment and outlier detection

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **SciPy** - Statistical testing and analysis

## 📊 Key Insights

### Sales Distribution Analysis
- **Bimodal weekly sales pattern** with mean at ~$1.04M and median at ~$0.96M
- Slight positive skew with heavy tails in the upper range (confirmed by Q-Q plot)
- Significant outliers present in the upper range (>$3.5M weekly sales)

### Store Performance Segmentation
- **Top 15 stores** achieve $2M+ in average weekly sales
- **Bottom 15 stores** average under $600K weekly
- Store #20 exhibits highest sales variance (25% coefficient of variation)

### Temporal Patterns

#### Monthly Trends
- **Peak performance**: December with $1.28M average sales
- **Lowest performance**: September at $989K average sales
- **27% variance** between highest and lowest performing months

#### Quarterly Analysis
- **Q4 dominance**: $1.13M average (10% above Q2 baseline)
- **Strong holiday season impact** driving year-end performance

#### Day-of-Week Patterns
- **Mondays in November-December** generate highest weekly sales (>$1.25M)
- Mid-week periods show more stable and consistent patterns

### Holiday Impact
- **7.8% higher average sales** during festive periods ($1.12M vs $1.04M)
- Greater sales variance during holiday weeks indicating increased customer spending volatility

### Economic Factor Correlations
- **Temperature**: r = -0.064 (weak negative correlation)
- **Fuel Price**: r = 0.009 (near-zero correlation)
- **CPI**: r = -0.073 (weak negative correlation)
- **Unemployment**: r = -0.106 (weak negative correlation)

*Conclusion*: External economic factors show minimal direct impact on weekly sales performance

## 📁 Project Structure

```
Walmart-Sales/
│
├── code.ipynb                 # Main analysis notebook
├── README.md                  # Project documentation
├── data/
│   └── walmart_sales.csv      # Dataset (if applicable)
└── images/
    ├── sales_distribution.png
    ├── store_performance.png
    ├── temporal_patterns.png
    ├── holiday_comparison.png
    └── correlations.png
```

## 📈 Visualizations

The project includes 20+ comprehensive visualizations:

1. **Distribution Analysis**
   - Histogram with mean/median indicators
   - Box plot for outlier detection
   - Kernel density estimation
   - Q-Q plot for normality assessment

2. **Store Performance**
   - Top 15 stores by average sales
   - Bottom 15 stores by average sales
   - Sales distribution by store (sample)
   - Store variability analysis (coefficient of variation)

3. **Temporal Analysis**
   - Average sales by month
   - Total sales by month (trend line)
   - Average sales by quarter
   - Heatmap: Sales by day of week and month

4. **Holiday Impact**
   - Comparison: Holiday vs Non-holiday sales
   - Box plot comparison
   - Violin plot: Sales density distribution

5. **Economic Correlations**
   - Temperature vs Sales scatter plot
   - Fuel Price vs Sales scatter plot
   - CPI vs Sales scatter plot
   - Unemployment vs Sales scatter plot

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/FelipeDeLeon9/Python.git
cd Python/Walmart\ Sales
```

2. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook code.ipynb
```

4. Run all cells to reproduce the analysis

## 📊 Dataset

The analysis uses Walmart sales data containing the following features:
- `Store`: Store number
- `Date`: Week of sales
- `Weekly_Sales`: Sales for the given store in that week
- `Holiday_Flag`: Whether the week contains a holiday (1) or not (0)
- `Temperature`: Average temperature in the region
- `Fuel_Price`: Cost of fuel in the region
- `CPI`: Consumer Price Index
- `Unemployment`: Unemployment rate in the region

## 🔍 Methodology

1. **Data Loading & Cleaning**: Import data and handle missing values
2. **Exploratory Data Analysis**: Statistical summaries and distributions
3. **Store Performance Analysis**: Ranking and segmentation
4. **Temporal Analysis**: Monthly, quarterly, and weekly patterns
5. **Holiday Impact Assessment**: Comparative analysis
6. **Correlation Studies**: Economic factors vs sales
7. **Data Quality Validation**: Outlier detection and statistical testing

## 💡 Business Recommendations

Based on the analysis:
- Focus resources on underperforming stores (bottom 15) to improve consistency
- Optimize inventory and staffing for Q4, particularly November-December Mondays
- Develop targeted holiday marketing campaigns (7.8% uplift opportunity)
- Investigate Store #20's high variance for operational improvements
- Plan promotions around September (lowest performing month) to boost sales

## 👤 Author

**Felipe De León**
- GitHub: [@FelipeDeLeon9](https://github.com/FelipeDeLeon9)
- Portfolio: [felipedeleon9.github.io](https://felipedeleon9.github.io)

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

---

⭐ If you found this project helpful, please consider giving it a star!
