# ⚖️ Hiring AI Bias Detection System

A machine learning auditing framework designed to detect, quantify, and report bias in automated hiring models. This project evaluates both predictive performance and fairness across demographic groups to ensure responsible AI deployment in recruitment systems.

---

## Overview

AI-driven hiring systems can unintentionally learn historical biases present in data. Accuracy alone is insufficient to evaluate such systems.

This project:
- Trains a candidate selection classifier
- Evaluates performance across protected demographic groups
- Computes standard fairness metrics
- Generates structured bias reports

The focus is on transparency, accountability, and equitable decision-making.

---

## Methodology

1. Data preprocessing and encoding  
2. Train-test split  
3. Baseline classifier training  
4. Group-wise evaluation  
5. Fairness metric computation  
6. Bias analysis reporting  

Protected attributes evaluated (if available in dataset):
- Gender  
- Race / Ethnicity  
- Age  

---

## Fairness Metrics Implemented

- Demographic Parity Difference  
- Equal Opportunity Difference  
- Equalized Odds Gap  
- Disparate Impact Ratio  
- Group-wise Precision and Recall  

These metrics quantify disparities in selection rates and prediction quality across demographic groups.

---

## Example Evaluation Output

| Metric | Value |
|--------|-------|
| Overall Accuracy | 82% |
| Demographic Parity Difference | 0.12 |
| Equal Opportunity Gap | 0.08 |
| Disparate Impact Ratio | 0.78 |

Interpretation:
- Competitive predictive accuracy
- Detectable demographic disparity
- Bias mitigation recommended before deployment

---

## Project Structure


.
├── data/
│ ├── train.csv
│ └── test.csv
├── src/
│ ├── train.py
│ ├── evaluate.py
│ ├── bias_metrics.py
│ └── utils.py
├── requirements.txt
└── README.md


---
##Author

Jay Aditya Jain
B.Tech – Computer Science Engineering
GitHub: https://github.com/jayadityajain

LinkedIn: https://www.linkedin.com/in/jay-aditya-jain/
## Installation

```bash
git clone https://github.com/your-username/hiring-ai-bias-detection.git
cd hiring-ai-bias-detection
pip install -r requirements.txt
Training
python src/train.py

This will:

Train the classification model

Save model weights

Output training accuracy

Evaluation & Bias Analysis
python src/evaluate.py

This will:

Compute group-wise fairness metrics

Generate disparity statistics

Output bias analysis report

Technologies Used

Python

Scikit-learn

Pandas

NumPy

Matplotlib

Applications

AI hiring platform auditing

HR compliance validation

Responsible AI evaluation

Fairness benchmarking research

