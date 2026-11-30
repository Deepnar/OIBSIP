# Email Spam Detection with Machine Learning

**Oasis Infobyte Internship (OIBSIP) · Data Science · Task 4** · Deepesh Sonar

A text classifier that separates spam messages from genuine ones (ham).

## Dataset
Kaggle, [SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset), file `spam.csv` in `data/`. 5,572 messages; 5,169 after removing duplicates, 12.6% of them spam.

## Approach
- Preprocessing: HTML leftovers fixed, lowercase, numbers mapped to `num`, punctuation and stopwords removed, Porter stemming
- TF-IDF features on words and word pairs, fitted on the training set only
- Stratified 80/20 split
- Models: Multinomial Naive Bayes, Logistic Regression, Linear SVM
- Evaluation: accuracy, precision, recall, F1, confusion matrices, plus spam and ham word clouds

## Results
| Model | Accuracy | Precision (spam) | Recall (spam) | F1 (spam) |
|---|---|---|---|---|
| **Multinomial NB** | **0.986** | **0.960** | 0.924 | **0.942** |
| Logistic Regression | 0.969 | 0.832 | **0.947** | 0.886 |
| Linear SVM | 0.984 | 0.932 | 0.939 | 0.935 |

- **Best model: Multinomial Naive Bayes.** It flags only 5 of 903 genuine messages as spam.
- Logistic Regression catches the most spam (124 of 131) but raises 25 false alarms. The notebook discusses why recall matters for spam, and where it has to be traded against precision.

## Screenshots
![Confusion matrices](outputs/confusion_matrices.png)
![Word clouds](outputs/wordclouds.png)

## How to run
```bash
cd OIBSIP
uv sync
uv run jupyter lab DataScience-Task4-EmailSpamDetection/Deepesh_Sonar_Task4.ipynb
```
