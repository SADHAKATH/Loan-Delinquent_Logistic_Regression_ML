# Loan-Delinquent_Logistic_Regression_ML

# Loan Delinquency Prediction | Python, Machine Learning 

• Built a logistic regression model using Python to predict loan delinquency risk. 
• Performed data preprocessing, feature engineering, and model evaluation to improve prediction performance. 

# row data / csv.file

[Loan Delinquent Dataset.csv](https://github.com/user-attachments/files/37056033/Loan.Delinquent.Dataset.csv)

# process data
[logistic_regression.ipynb](https://github.com/user-attachments/files/37056076/logistic_regression.ipynb)

1. load the data
2. Drop unwanted columns
3. Automatically select columns with object or category dtype
4. converting category to numerical variable to build ML model & label Encoding
5. EDA - Exploratory Data Analysis, used in correlation heatmap & pairplot
6. split the data in train, test
7. choose a model and make predictions a data
8. -- Model Performance Measure --
9. evaluate performance

## steps:
## data ----> model ----> prediction ----> evaluation
that's the complete scikit-learn workflow,
understand this flow, and ML steps feeling confusing.

## Model Evaluation Summary / final report 
1. Confusion Matrix:

a. Train Set:

    True Negatives: 2026
    False Positives: 1037
    False Negatives: 806
    True Positives: 5369
b. Test Set

    True Negatives: 504
    False Positives: 260
    False Negatives: 221
    True Positives: 1325

    # 2. Classification Report:

Accuracy :

    Train Accuracy: 80%
    Test Accuracy: 79%

Precision (Test Set):

    Class 0 (Non-Delinquent): 70%
    Class 1 (Delinquent): 84%

Recall (Test Set):

    Class 0: 66%
    Class 1: 86%

F1-score (Test Set):

    Class 0: 68%
    Class 1: 85%

3. ROC-AUC Score: 0.80 (Good predictive capability)

# Interpretation & Recommendations:
## Performance:

    The model has good accuracy (~79-80%) and a high recall for predicting loan delinquency (86%).

    However, the precision for non-delinquent loans (70%) is lower, meaning there are more false positives (loans wrongly classified as delinquent).
    
## Business Implications:

    A high recall for delinquency prediction is useful for risk assessment, as it helps in identifying most defaulters.

    However, false positives (customers wrongly classified as delinquent) might lead to unnecessary loan rejections.
    
## Improvements:

    Feature Engineering: Add more predictive variables like income level, employment stability, etc.

    Handling Class Imbalance: If delinquent cases dominate, try SMOTE (Synthetic Minority Over-sampling Technique).

    Hyperparameter Tuning: Optimize C parameter in Logistic Regression for better precision-recall tradeoff.

    Try Other Models: Decision Trees, Random Forest, or XGBoost might improve performance.

   # -- finally done👍--
