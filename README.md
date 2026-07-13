# Fraud Detection Risk Analytics Project

## Overview
This project uses credit card transaction data to build a fraud detection model. The goal is to identify fraudulent transactions while balancing fraud losses and false positive review costs.

## Tools Used
- Python
- pandas
- scikit-learn
- matplotlib
- Logistic Regression
- Random Forest

## Key Results
- Fraud represented only 0.17% of transactions.
- Random Forest achieved stronger PR-AUC than Logistic Regression.
- Threshold tuning showed the tradeoff between catching fraud and creating false alerts.
- A business cost framework was used to recommend a fraud threshold.

## Business Recommendation
Using the assumed cost framework, the 0.1 threshold minimized estimated cost by catching more fraud cases, even though it created more false alerts.

## How to Run
This project uses the Kaggle Credit Card Fraud Detection dataset. The raw dataset is not included in this repository because of file size.
1. Clone this repository.
2. Download the Kaggle Credit Card Fraud Detection dataset.
3. Place `creditcard.csv` inside a folder named `data/`.
4. Install the required packages using:

```bash
pip install -r requirements.txt
