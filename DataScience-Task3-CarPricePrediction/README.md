# Car Price Prediction with Machine Learning

**Oasis Infobyte Internship (OIBSIP) · Data Science · Task 3** · Deepesh Sonar

Predicting the selling price of a used car from its age, kilometres driven, fuel, seller type, transmission, owners and brand.

## Dataset
Kaggle, [Vehicle dataset from cardekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho), file `CAR DETAILS FROM CAR DEKHO.csv` in `data/`.

## Approach
- Cleaning: removed 763 duplicate listings (3,577 cars left) and normalised the categories
- Feature engineering: car age from year, brand from the car name (rare brands grouped as "Other")
- EDA: price distribution, price by fuel and transmission, price vs age and kilometres, median price by brand
- One-hot encoding, correlation heatmap, 80/20 split
- Models trained on log(price): Linear Regression, Random Forest, Gradient Boosting
- Evaluation in rupees (MAE, RMSE, R2), plus 5-fold cross-validation

## Results
| Model | MAE (Rs) | RMSE (Rs) | R2 | CV R2 (log price) |
|---|---|---|---|---|
| Linear Regression | 1,50,776 | 3,09,835 | 0.702 | 0.760 |
| Random Forest | 1,52,772 | 3,65,656 | 0.585 | 0.739 |
| **Gradient Boosting** | **1,49,104** | 3,63,713 | 0.589 | **0.776** |

- **Best model: Gradient Boosting**, with the best cross-validated R2 and the lowest MAE. The median error is about 24% of the car's price.
- **Car age** is by far the most important feature (0.59), then transmission and diesel fuel (0.11 each), then brand.
- Rupee-scale RMSE and R2 are dominated by a few very expensive cars. The dataset has no engine, model or condition information, and that is the main limit on accuracy.

## Screenshots
![Price vs age](outputs/price_vs_age.png)
![Actual vs predicted](outputs/actual_vs_predicted.png)
![Feature importance](outputs/feature_importance.png)

## How to run
```bash
cd OIBSIP
uv sync
uv run jupyter lab DataScience-Task3-CarPricePrediction/Deepesh_Sonar_Task3.ipynb
```
