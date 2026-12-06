# ML-Customer-Churn-Prediction
# Customer Churn Prediction

Predicts the probability that a telecom customer will churn.

## Files
- churn.ipynb: full analysis and model
- churn-bigml-80.csv: dataset
- Customer Churn Report.pdf: written report

## Dataset
The brief names churn-ml-data.csv, which was not provided.
I used churn-bigml-80.csv (Telecom Churn Dataset, Kaggle):
[Kaggle, Telecom Churn Dataset]
It matches the brief: 2,666 rows, 20 columns, 388 churners.

## Requirements
- Python 3.14.0
- pandas 3.0.6
- scikit-learn 1.9.1
- numpy 2.5.3
- matplotlib 3.11.2
- ipykernel

## How to run
1. pip install pandas scikit-learn numpy matplotlib ipykernel
2. Keep churn.ipynb and the CSV in the same folder.
3. Open churn.ipynb and click Run All.

## Random seed
42

## Results (test set, threshold 0.25)
- Recall: 0.782
- Precision: 0.616
- F1: 0.689
- ROC-AUC: 0.879
- PR-AUC: 0.799

## Acknowledgements
Libraries: pandas, NumPy, matplotlib, scikit-learn.
AI assistance: Claude helped write the code and explain the results.
