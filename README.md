
Project Summary: Fraud Detection in Financial Transactions

1. Objective:  
    The project aims to detect fraudulent financial transactions using machine learning techniques, focusing on a highly imbalanced dataset with a very small fraction of fraud cases.

2. Data Overview:  
    - The dataset contains over 6.3 million transactions with features such as transaction type, amount, account balances, and fraud labels.
    - Fraudulent transactions (`isFraud=1`) make up only about 0.13% of the data, highlighting a significant class imbalance.

3. Exploratory Data Analysis (EDA):  
    - No missing values were found in the dataset.
    - Most fraudulent transactions are associated with the "CASH_OUT" and "TRANSFER" types.
    - Visualizations and groupings confirmed that fraudsters often use these transaction types to move and withdraw funds.

4. Data Cleaning and Feature Engineering:  
    - Created a focused dataframe (`new_df`) containing only "CASH_OUT" and "TRANSFER" transactions.
    - Removed transactions with zero or negative amounts.
    - Verified the consistency of sender and receiver balances before and after transactions.
    - Applied Box-Cox transformations and standardization to reduce skewness in numerical features.
    - Dropped unnecessary columns and retained only relevant, transformed features for modeling.

5. Handling Class Imbalance:  
    - Performed random undersampling to create a balanced dataset (`under_sample_data`) with equal numbers of fraud and normal transactions.
    - Split both the full and undersampled datasets into training and testing sets.

6. Modeling:  
    - Used Logistic Regression as the classification model.
    - Encoded target labels for compatibility with scikit-learn.
    - Trained the model on the undersampled dataset to address class imbalance.

7. Evaluation:  
    - Evaluated the model using accuracy, confusion matrix, classification report, and ROC-AUC score.
    - Achieved a ROC-AUC score of approximately 0.94 on the undersampled test set, indicating strong discrimination between fraud and non-fraud cases.
    - Visualized the confusion matrix and ROC curve for further insights.

8. Key Insights:  
    - The model performs well on the balanced (undersampled) dataset, but real-world deployment would require careful handling of class imbalance and cost-sensitive evaluation.
    - Most fraud is concentrated in specific transaction types, suggesting targeted monitoring can be effective.
    - Feature engineering and transformation significantly improved data quality for modeling.

Conclusion:  
This project demonstrates a complete workflow for fraud detection, from data exploration and cleaning to feature engineering, handling class imbalance, model training, and evaluation. The approach can be extended with more advanced models and techniques for further improvements in real-world applications.


