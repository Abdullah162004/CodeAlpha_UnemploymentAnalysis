# Unemployment Analysis with Python

**CodeAlpha Data Science Internship - Task 2**

## Overview

This project analyzes unemployment rate trends in India using two datasets covering the period from 2019 to late 2020. The analysis focuses on identifying key patterns, seasonal trends, regional differences, and the significant impact of the Covid-19 pandemic and national lockdown on unemployment rates across Indian states.

## Datasets

**Unemployment_in_India.csv** - 768 records covering 2019 to 2020:

| Column | Description |
|--------|-------------|
| Region | Indian state name |
| Date | Date of record |
| Frequency | Reporting frequency (Monthly) |
| Estimated Unemployment Rate (%) | Unemployment rate for that period |
| Estimated Employed | Estimated number of employed persons |
| Estimated Labour Participation Rate (%) | Labour participation rate |
| Area | Rural or Urban |

**Unemployment_Rate_upto_11_2020.csv** - 267 records covering Jan to Nov 2020 with additional geographic information:

| Column | Description |
|--------|-------------|
| Region | Indian state name |
| Zone | Geographic zone (North, South, East, West, Northeast) |
| longitude / latitude | Coordinates of the state |

## Project Structure

```
CodeAlpha_UnemploymentAnalysis/
├── Unemployment_Analysis.ipynb              # Main Colab notebook
├── Unemployment_in_India.csv                # Dataset 1
├── Unemployment_Rate_upto_11_2020.csv       # Dataset 2
└── README.md
```

## Steps Performed

1. **Import Libraries** - Pandas, NumPy, Matplotlib, Seaborn
2. **Load Datasets** - Both datasets loaded and previewed
3. **Data Cleaning and Preprocessing**
   - Stripped whitespace from all string columns
   - Parsed date columns to datetime format
   - Renamed columns for convenience
   - Checked for missing values
4. **Exploratory Data Analysis**
   - National average unemployment rate trend over time
   - Urban vs Rural unemployment comparison
   - State-wise average unemployment rate (horizontal bar chart)
   - Distribution analysis (histogram and boxplot)
   - Correlation heatmap
5. **Covid-19 Impact Analysis**
   - Pre-Covid vs Post-Covid period comparison
   - Boxplot comparison of both periods
   - State-wise Covid impact (change in unemployment rate)
   - Monthly unemployment trend throughout 2020
6. **Regional Analysis**
   - Zone-wise average unemployment rate
   - Zone-wise unemployment trend over 2020
7. **Seasonal Trend Analysis**
   - Monthly average unemployment pattern across all years
   - Top 5 highest and lowest unemployment states
8. **Labour Participation Rate Analysis**
   - Dual-axis chart comparing unemployment rate vs labour participation rate over time
9. **Key Insights and Conclusion**

## Key Findings

- The national average unemployment rate jumped significantly after the Covid-19 lockdown in March 2020.
- April and May 2020 saw peak unemployment, with rates exceeding 20% nationally.
- Urban areas were more severely affected by Covid-19 than rural areas.
- Unemployment recovered gradually after June 2020 as restrictions eased.
- States like Tripura and Haryana consistently showed higher unemployment rates.
- Southern states generally maintained lower unemployment rates.
- Labour participation rate dropped simultaneously with rising unemployment during the lockdown period.
- Strong seasonal patterns exist with certain months showing consistently higher unemployment.

## How to Run

1. Open `Unemployment_Analysis.ipynb` in Google Colab or Jupyter.
2. Upload both CSV files to the Colab session files (or place them in the same directory).
3. Run all cells sequentially from top to bottom.

**Required libraries** (all pre-installed in Colab):
```
numpy, pandas, matplotlib, seaborn
```

## Tools and Libraries

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Author

CodeAlpha Data Science Internship
