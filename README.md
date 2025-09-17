# Credit Card Fraud Detection

## Problem
Credit card fraud is rare but costly. Traditional rule-based detection systems often fail to adapt to new fraud patterns. This project applies machine learning to detect fraudulent transactions.

## Data
- Source: Kaggle anonymized credit card transaction dataset (284,807 transactions, 492 frauds).
- Features: 28 anonymized principal components (V1–V28) + Amount.
- Labels: 0 = legitimate, 1 = fraud.

## Method
1. Preprocessing
   - Checked for missing values (none found).
   - Balanced dataset using sampling.
   - Train-test split (random_state=42).
2. Model
   - Random Forest Classifier.
3. Evaluation
   - Confusion matrix.
   - Accuracy, precision, recall, F1-score.
   - Feature importance.

## Results
- Accuracy: 99.95%
- Precision (fraud): 97%
- Recall (fraud): 77%
- F1-score (fraud): 0.86
- Confusion matrix:
  - Legitimate detected correctly: 56,862
  - False positives: 2
  - Frauds detected correctly: 75
  - Frauds missed: 23
- Top features: V17, V12, V14, V10, V16

## Insights
- Very high accuracy and precision.
- Some frauds still missed → recall improvement needed.
- Important features suggest which dimensions most affect fraud prediction.

## Future Work
- Improve recall with ensemble models (XGBoost, LightGBM).
- Test anomaly detection methods (autoencoders, isolation forests).
- Deploy real-time fraud detection pipeline.
