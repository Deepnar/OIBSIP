# Sales Prediction Using Python

**Oasis Infobyte Internship (OIBSIP) · Data Science · Task 5** · Deepesh Sonar

Predicting product sales from advertising spend on TV, radio and newspaper.

## Dataset
Kaggle, [Advertising dataset](https://www.kaggle.com/datasets/ashydv/advertising-dataset), file `advertising.csv` in `data/`: 200 markets.

## Approach
- EDA: summary statistics, pairplot, sales vs each channel, correlation heatmap
- 80/20 split
- Models: Linear Regression (baseline), Polynomial Regression (degree 2), Random Forest
- Evaluation: MAE, RMSE, R2, 5-fold cross-validation, residual plots
- Channel impact from raw and standardised coefficients, random forest importances and the polynomial interaction terms

## Results
| Model | MAE | RMSE | R2 | CV R2 |
|---|---|---|---|---|
| Linear Regression | 1.275 | 1.705 | 0.906 | 0.888 |
| Polynomial Regression (deg 2) | 0.903 | 1.201 | 0.953 | 0.913 |
| **Random Forest** | **0.903** | **1.180** | **0.955** | **0.932** |

- **Best model: Random Forest** (R2 0.955), with about 29% less error than the linear baseline.
- **TV has the biggest impact on sales** (correlation 0.90, 84.5% of the forest's importance), then radio. Newspaper adds almost nothing.
- TV and radio work better together (positive TV × Radio term), and TV shows diminishing returns.

## Screenshots
![Sales vs channels](outputs/sales_vs_channels.png)
![Residuals](outputs/residuals.png)
![Channel impact](outputs/channel_impact.png)

## How to run
```bash
cd OIBSIP
uv sync
uv run jupyter lab DataScience-Task5-SalesPrediction/Deepesh_Sonar_Task5.ipynb
```
