# Online Fraud Detection System

## Project Overview

This project focuses on developing a Machine Learning-based Online Fraud Detection System to identify potentially fraudulent financial transactions.

The project uses Logistic Regression to classify financial transactions as fraudulent or legitimate based on transaction characteristics and account balance information.

Python and Scikit-learn are used for data preprocessing, model development, and evaluation. The trained model is saved using Joblib for reuse in fraud prediction.

The project also explores the use of Streamlit to develop an interactive interface for fraud prediction and model performance visualization.

## Project Objectives

- Analyze online financial transaction data.
- Identify patterns associated with fraudulent transactions.
- Perform data cleaning and preprocessing.
- Develop a fraud classification model using Logistic Regression.
- Evaluate model performance using classification metrics.
- Explore an interactive application for fraud prediction.

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and model development |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Logistic Regression | Classification algorithm |
| Joblib | Model serialization |
| Streamlit | Interactive application development |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Model development |

## Machine Learning Workflow

### 1. Data Preprocessing
- Handling missing values.
- Removing duplicate records.
- Removing unnecessary columns.
- Separating independent and dependent variables.

### 2. Feature Engineering
- Identifying numerical and categorical variables.
- Applying StandardScaler to numerical features.
- Applying OneHotEncoder to categorical features.
- Combining preprocessing steps using ColumnTransformer.

### 3. Model Development

A Logistic Regression model was developed using Scikit-learn.

The model uses:
- Class balancing.
- A training and testing split of 70:30.
- A maximum iteration limit of 1000.
- A preprocessing and classification pipeline.

### 4. Model Evaluation

The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Classification Report

## Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 94.68% |
| Fraud Precision | 2% |
| Fraud Recall | 93% |
| Fraud F1-score | 4% |

The model demonstrates high fraud detection recall, meaning it identifies a large proportion of actual fraudulent transactions.

However, the low precision indicates that some legitimate transactions are incorrectly classified as fraudulent.

This highlights the importance of balancing precision and recall in fraud detection systems.

## Project Files

| File | Description |
|---|---|
| `Project_9.ipynb` | Jupyter Notebook containing data preprocessing, model development, and analysis |
| `online_fraud_pipeline.pkl` | Saved Machine Learning pipeline for fraud prediction |

## Future Enhancements

- Experiment with Random Forest and XGBoost algorithms.
- Improve fraud detection precision.
- Perform hyperparameter tuning.
- Implement real-time fraud detection.
- Develop an interactive Streamlit dashboard.
- Introduce model explainability techniques.

## Conclusion

This project demonstrates how Machine Learning can be applied to detect potentially fraudulent financial transactions.

By combining data preprocessing, Logistic Regression, and model evaluation, the system provides a foundation for identifying suspicious transactions and supporting financial risk management.

The project also highlights the importance of evaluating classification models using precision and recall, particularly when working with highly imbalanced datasets.

**Disclaimer:** This project is developed for educational purposes and should not be used as the sole basis for real-world financial decisions.
