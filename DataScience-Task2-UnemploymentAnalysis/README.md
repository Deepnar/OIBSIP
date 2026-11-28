# Unemployment Analysis with Python

**Oasis Infobyte Internship (OIBSIP) · Data Science · Task 2** · Deepesh Sonar

Exploratory analysis of unemployment in India: differences between states, monthly trends, and the impact of the COVID-19 lockdown.

## Dataset
Kaggle, [Unemployment in India](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india) (CMIE data), both files in `data/`:
- `Unemployment in India.csv`: monthly, per state, rural and urban, May 2019 to June 2020
- `Unemployment_Rate_upto_11_2020.csv`: monthly, per state with region, January to October 2020

## Approach
- Cleaning: stripped column names, dropped 28 empty rows, parsed dates
- State-wise averages and month-wise trends, rural vs urban
- Time series for six major states, top-10 states bar chart, correlation heatmap
- Pre-COVID (to Feb 2020) vs COVID period (Mar to Jun 2020), per state and per region

## Key findings
- The average unemployment rate was steady at **9 to 10%** before the lockdown, then jumped to **23.6% in April** and **24.9% in May 2020**.
- Comparing the two periods, it went from **9.5% to 17.8%**, while labour participation fell from 43.9% to 39.3%.
- The largest increases were **Puducherry (+37 points)**, **Tamil Nadu (+22.6)** and **Jharkhand (+22.1)**. Urban areas were hit harder than rural ones.
- **Tripura (28.4%)** and **Haryana (26.3%)** have the highest average rates, and were already high before COVID.
- Most regions recovered close to pre-lockdown levels by July to October 2020.

## Screenshots
![Monthly trend](outputs/monthly_trend.png)
![Top 10 states](outputs/top10_states.png)
![Change during COVID](outputs/covid_change.png)

## How to run
```bash
cd OIBSIP
uv sync
uv run jupyter lab DataScience-Task2-UnemploymentAnalysis/Deepesh_Sonar_Task2.ipynb
```
