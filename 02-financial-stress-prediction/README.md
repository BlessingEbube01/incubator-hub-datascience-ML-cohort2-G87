# Customer Liquidity Stress Prediction

## Project Overview

This project applies machine learning techniques to mobile money transaction data to identify customers who may experience financial hardship within the next 30 days.

The objective is to develop a predictive model that uses historical transaction patterns to identify early indicators of potential liquidity stress.

## Project Objectives

- Analyse customer mobile money transaction patterns.
- Identify indicators associated with potential liquidity stress.
- Develop and compare machine learning classification models.
- Evaluate model performance using Log Loss, ROC-AUC and classification metrics.
- Generate predictions for customers in the independent test dataset.

## Dataset

The project uses two datasets:

- **Training dataset:** 40,000 customer records, including the target variable.
- **Independent test dataset:** 30,000 customer records.

The target variable is `liquidity_stress_next_30d`, which indicates whether a customer experiences liquidity stress within the next 30 days.

## Methodology

The project follows an end-to-end machine learning workflow:

1. Data loading and exploratory data analysis.
2. Data cleaning and preprocessing.
3. Handling missing values and encoding categorical variables.
4. Training and validation using a stratified split.
5. Model development and comparison.
6. Classification threshold optimisation.
7. Feature importance analysis.
8. Prediction generation for the independent test dataset.

## Models Evaluated

The following models were evaluated:

- Dummy Classifier (baseline)
- Logistic Regression
- Random Forest
- Gradient Boosting

Random Forest achieved the strongest probability-based validation performance.

## Model Evaluation

The evaluation focused particularly on Log Loss and ROC-AUC.

| Model | Log Loss | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 0.5948 | 0.7532 |
| Random Forest | **0.3731** | **0.8043** |
| Gradient Boosting | 0.5508 | 0.7954 |

Random Forest achieved the lowest Log Loss and highest ROC-AUC among the evaluated models.

An optimised classification threshold of 0.32 was also selected for Random Forest, producing an F1-score of 0.4811 on the validation dataset.

## Key Findings

- Average daily balance features were among the most influential predictors.
- Deposit-related transaction features also contributed to the model's predictions.
- Random Forest demonstrated the strongest probability-based performance.
- Threshold optimisation improved the balance between precision and recall.

## Project Files

| File | Description |
|---|---|
| `financial_stress_prediction.ipynb` | Documented machine learning notebook |
| `final_liquidity_stress_predictions.csv` | Predictions for the independent test dataset |
| `random_forest_feature_importance.csv` | Random Forest feature importance results |

## Limitations

The independent test dataset does not contain the target labels required for direct performance evaluation. Therefore, the reported evaluation metrics are based on the validation dataset.

Feature importance indicates predictive contribution and should not be interpreted as evidence of causation.

## Conclusion

The project demonstrates how machine learning can be applied to mobile money transaction histories to identify patterns associated with potential financial hardship. The findings highlight the potential value of predictive analytics in supporting early identification of customers who may require financial support.

---

**Programme:** Data Science and Machine Learning  
**Institution:** Incubator Hub – Cohort 2.0  
**Project:** Financial Stress Prediction  
**By:** Blessing Ebube Chimezie
