# Telecom Customer Churn Analysis

## Project Overview
This project analyzes customer churn in a telecommunications company using Python and Machine Learning. The goal is to identify factors associated with customer churn and develop a baseline prediction model.

## Dataset
The project uses the Telco Customer Churn dataset containing 7,043 customer records and 21 attributes.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Workflow
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Statistical analysis
5. Model training and evaluation
6. Model comparison
7. Recommendations and conclusion

## Models
- Logistic Regression
- K-Nearest Neighbors (KNN)

## Results

| Model | Accuracy | F1 Score | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 0.806 | 0.604 | 0.842 |
| KNN | 0.780 | 0.578 | 0.821 |

Logistic Regression performed better across all three evaluation metrics.

## How to Run
1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload the `.ipynb` notebook.
4. Run the cells sequentially.

## Dataset Acquisition
The dataset is the Telco Customer Churn dataset. It can be obtained from the IBM Sample Data Sets repository or Kaggle. Refer to the original dataset source and its usage terms.

## Conclusion
The analysis provides insights into customer churn patterns. Logistic Regression was selected as the better-performing baseline model based on the evaluation results.
