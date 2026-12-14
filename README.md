# Delhi Air Quality Analysis: Historical PM2.5 Trends (2015–2026)

## Introduction

Air pollution is one of the major environmental challenges in Delhi, India. This project analyses historical PM2.5 air quality data to understand pollution fluctuations, seasonal patterns, and yearly changes.

Using Python and data visualization techniques, the project transforms raw air quality data into meaningful insights.

## Problem Statement

Delhi experiences changing air pollution levels across different days, months, and years. Understanding these variations is important for identifying high-pollution periods and monitoring historical air quality patterns.

This project analyses historical PM2.5 data to identify daily, monthly, and yearly pollution trends and examine data quality issues.

## Project Objectives

- Analyse daily PM2.5 concentration levels.
  
- Identify monthly and seasonal pollution patterns.
  
- Compare yearly average pollution levels.
  
- Identify high and low pollution periods.
  
- Examine missing values and measurement coverage.
  
- Perform Exploratory Data Analysis (EDA).
  
- Create meaningful visualizations.
  
- Generate data-driven insights and recommendations.

## Project Solution

The project follows a Python-based data analytics workflow:

1. Dataset collection and loading.
   
2. Data inspection and cleaning.
   
3. Missing value analysis.
   
4. Exploratory Data Analysis.
   
5. Statistical analysis using Pandas and NumPy.
    
6. Data visualization using Matplotlib and Seaborn.
    
7. Findings, recommendations, and reporting.

## Dataset Information

- Location: Delhi, India
  
- Period: 2015–2026
  
- Original records: 4,366
  
- Original columns: 3
  
- Missing PM2.5 values: 3

### Dataset Columns

| Column | Description |

|---|---|

| date | Date of measurement |

| PM2.5_µg/m³ | Daily PM2.5 concentration |

| hours_measured | Number of measurement hours |

### Dataset Source

India Air Quality Portal:

https://airquality.aqmsat.com/downloads

Data attribution:

Central Pollution Control Board (CPCB), National AQI bulletin and CAAQMS data; analysis by EnviroCatalysts, India Air Quality Portal.

## Technology Stack

- Python
  
- Pandas
  
- NumPy
  
- Matplotlib
  
- Seaborn
  
- Jupyter Notebook
  
- Git and GitHub

## Analysis and Visualizations

1. Daily PM2.5 Trend Analysis
   
2. Monthly Average Pollution Analysis
   
3. Yearly Average Pollution Analysis
   
4. Monthly-Yearly Pollution Heatmap
   
5. Missing Values Analysis
    
6. Measurement Hours Distribution

## Key Findings

- November recorded the highest monthly average PM2.5 at approximately 221.59 µg/m³.
  
- August recorded the lowest monthly average at approximately 37.91 µg/m³.
  
- 2016 recorded the highest annual average at approximately 136.38 µg/m³.
  
- The dataset contains three missing PM2.5 records.
  
- Seasonal and yearly variations are visible in the historical data.

Note: 2026 contains partial-year data and is not directly comparable with complete calendar years.

## Recommendations

- Monitor high-pollution periods more closely.
  
- Improve daily measurement coverage.
  
- Integrate weather information for further investigation.
  
- Include additional air pollutants.
  
- Perform separate Diwali event-based pollution analysis.

## Project Limitations

- Analysis focuses on Delhi PM2.5 data.
  
- Weather information is not included.
  
- Other pollutants are not included in the existing dataset.
  
- Missing measurements may affect some results.
  
- The analysis identifies patterns but does not prove pollution causes.
  
- Diwali-specific statistical comparison is planned as a future enhancement.

## Future Scope

- Analyse pollution before and after Diwali.
  
- Integrate weather datasets.
  
- Include PM10, NO2 and SO2.
  
- Compare air quality across Indian cities.
  
- Develop an interactive dashboard.

## Conclusion

This project demonstrates how Python-based data analytics can help understand historical air pollution patterns.

By applying data cleaning, exploratory analysis, statistical calculations, and visualization, the project provides meaningful insights into Delhi's PM2.5 levels and seasonal variations.
