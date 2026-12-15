# Task 4: Classification with Logistic Regression

Dataset: Breast Cancer Wisconsin (569 patients, 30 features) in `data/breast_cancer.csv`
Tools: Scikit-learn, Pandas, Matplotlib

## What I did
1. Loaded the data and checked for missing values (none). Set malignant = 1.
2. Split into train (80%) and test (20%) and standardized the features.
3. Trained a Logistic Regression model.
4. Evaluated it with the confusion matrix, accuracy, precision, recall and ROC-AUC (plus ROC curve).
5. Tried different thresholds (0.1 to 0.9) and saw how precision and recall change.
6. Plotted the sigmoid function and explained it.

## Results (threshold 0.5)
| Accuracy | Precision | Recall | ROC-AUC |
|---|---|---|---|
| 0.974 | 0.976 | 0.953 | 0.997 |

## Files
- `logistic_regression.ipynb` - the notebook
- `data/breast_cancer.csv` - dataset
- `images/` - confusion matrix, ROC curve, sigmoid plot

## Run
```
pip install pandas matplotlib scikit-learn jupyter
jupyter notebook logistic_regression.ipynb
```
