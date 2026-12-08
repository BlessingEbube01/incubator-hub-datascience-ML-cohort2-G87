
# Climate Risk and Health Prediction

## Project Overview

This project applies Machine Learning techniques to predict climate sensitivity using demographic, geographical and environmental variables.

The objective is to develop a classification model capable of identifying individuals who may be more vulnerable to climate-related health risks.

## Project Objectives

- Explore and understand the available dataset.
- Perform data quality assessment and exploratory data analysis.
- Investigate unusual data patterns and distributions.
- Perform feature engineering and preprocessing.
- Train and compare multiple Machine Learning algorithms.
- Evaluate model performance using appropriate classification metrics.
- Generate predictions for the unseen test dataset.

## Dataset Information

- Training records: 3,146
- Testing records: 1,030
- Target variable: `is_climate_sensitive`
- Classification type: Binary classification.

Target classes:
- 0: Not climate-sensitive
- 1: Climate-sensitive

## Data Investigation

An unusual concentration of zero values was identified in the age variable. Further investigation showed that these records had valid associated demographic and death-date information.

Rather than automatically replacing these values, the pattern was investigated and retained for modelling.

## Models Evaluated

The following algorithms were compared:

1. Logistic Regression
2. Random Forest
3. Extra Trees Classifier

## Model Selection and Evaluation

Random Forest was selected as the final model.

Validation results:

- Accuracy: approximately 75.24%
- F1-score: 0.8184 at the selected threshold
- ROC-AUC: 0.819
- PR-AUC: 0.8963
- Selected classification threshold: 0.49

The model demonstrated stronger recall for the climate-sensitive class.

## Prediction Results

The selected model generated predictions for all 1,030 test records.

Predicted distribution:

- Class 1: 713 records
- Class 0: 317 records

The generated prediction file contains:

`ID` and `is_climate_sensitive`

## Project Files

- `climate_risk_health_prediction.ipynb` — Complete analysis, preprocessing, model training and evaluation.
- `climate_health_predictions.csv` — Generated test predictions.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion

The project demonstrates an end-to-end Machine Learning workflow, from data exploration and preprocessing to model development, evaluation and prediction generation.

The resulting model provides a foundation for identifying climate-sensitive populations and supporting further investigation into climate-related health vulnerability.
