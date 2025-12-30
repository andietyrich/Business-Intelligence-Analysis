# Business Intelligence Analysis

## Project Overview
Data analysis project for Moladin BI Analyst assessment, analyzing financing and loan data to derive business insights.

## Technologies Used
- Python
- Pandas
- Matplotlib, Seaborn
- Statistical Analysis

## Dataset
- **Total Records**: 1,000 loan transactions
- **Features**:
  - Loan ID
  - SKU Type (Car categories: A, B, C)
  - Financing Amount
  - Transaction Month (2024)
  - Repayment Status (Repaid/Defaulted)
  - Margin

## Analysis Performed

### 1. Data Exploration
- Data cleaning and preprocessing
- Type conversion for numerical analysis
- Missing value check
- Statistical summary

### 2. Loan Distribution
- **SKU Type A**: 515 loans (51.5%)
- **SKU Type B**: 260 loans (26%)
- **SKU Type C**: 225 loans (22.5%)

### 3. Repayment Analysis
- **Total Repaid**: 939 loans (93.9%)
- **Total Defaulted**: 61 loans (6.1%)
- Breakdown by SKU type:
  - Type A: 22 defaults
  - Type B: 21 defaults
  - Type C: 18 defaults

### 4. Financial Metrics
- Total margin per SKU type
- Average financing amount per category
- Type A: Avg. 135.46M IDR
- Type B: Avg. 223.99M IDR
- Type C: Avg. 260.66M IDR

### 5. Optimal Pricing Analysis
Median financing amounts:
- Type A: 136.5M IDR
- Type B: 226M IDR
- Type C: 262.5M IDR

## Visualizations
- Distribution histograms
- Scatter plots (Financing vs Margin)
- Stacked bar charts (Repayment status by SKU)
- Correlation analysis

## Key Insights
1. Higher-value cars (Type C) have better profit margins
2. Default rate is relatively low across all categories
3. Strong correlation between financing amount and margin
4. Type A has the highest volume but lower margins
5. Type C offers best margin despite lower volume

## Business Recommendations
- Focus on Type C for profitability
- Maintain Type A for market share and volume
- Monitor default patterns for risk management
- Price optimization based on median values

## Files
- `BI Analysis` - Complete analysis notebook
