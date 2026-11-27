# Iris Flower Classification

**Oasis Infobyte Internship (OIBSIP) · Data Science · Task 1** · Deepesh Sonar

Classifying iris flowers into setosa, versicolor and virginica from four measurements (sepal and petal length and width).

## Dataset
The Iris dataset built into scikit-learn (`load_iris()`): 150 flowers, 50 per species.

## Approach
- EDA: shape, types, missing values, summary statistics, pairplot and box plots by species
- Feature analysis: ANOVA F-scores, correlation heatmap, and accuracy with petal-only vs sepal-only features
- Stratified 80/20 train/test split
- Four classifiers: Logistic Regression, KNN, Decision Tree, Random Forest (scaled inputs for LR and KNN)
- Evaluation: accuracy, 5-fold cross-validation, classification reports, confusion matrices

## Results
| Model | Test accuracy | 5-fold CV accuracy |
|---|---|---|
| Logistic Regression | 0.933 | 0.958 |
| **KNN (k=5)** | **0.933** | **0.967** |
| Decision Tree | 0.933 | 0.942 |
| Random Forest | 0.900 | 0.950 |

- **Best model: KNN (k=5)**, with the highest cross-validated accuracy.
- Petal length and petal width carry almost all the information: petal-only features score the same as all four (0.960), while sepal-only drops to 0.813.
- Setosa is always classified correctly; every error is versicolor vs virginica.

## Screenshots
![Pairplot](outputs/pairplot.png)
![Confusion matrices](outputs/confusion_matrices.png)

## How to run
```bash
cd OIBSIP
uv sync
uv run jupyter lab DataScience-Task1-IrisClassification/Deepesh_Sonar_Task1.ipynb
```
