# AWS Tasks — Customer Churn Prediction

## Project Overview

This project implements a customer churn prediction pipeline using Logistic Regression. Due to AWS Free Tier account access issues, the original cloud-based workflow was adapted to Google Colab and Google Drive.

## AWS Workflow Adaptation

| AWS Component | Alternative Implementation |
|---|---|
| Amazon EC2 | Google Colab runtime |
| Amazon S3 | Google Drive |
| AWS Lambda | Local Python inference handler |
| Amazon API Gateway | Simulated JSON request and response |
| AWS IAM | Studied through AWS Educate; not implemented |

## Implementation

- Loaded and cleaned the Telco Customer Churn dataset.
- Trained a Logistic Regression model using Scikit-learn.
- Evaluated model performance using classification metrics.
- Serialized model artifacts using Joblib and JSON.
- Implemented logistic regression inference using the sigmoid function.
- Validated predictions against the original model.
- Tested invalid requests using simulated HTTP status codes.

## Model Performance

- Cleaned dataset: 7,032 records.
- Accuracy: 77%.
- Macro F1-score: 0.68.
- Prediction consistency: 5 out of 5 test cases matched.
- Invalid request validation: 3 out of 3 returned status code 400.

## Customer Risk Ranking

| Customer | Churn Probability |
|---|---:|
| A | 76.36% |
| B | 53.91% |
| C | 33.73% |
| D | 5.02% |
| E | 0.57% |

## Technologies

Python, Pandas, Scikit-learn, Joblib, JSON, Google Colab and Google Drive.

## AWS Educate Training

Completed seven AWS Educate badges covering Storage, Compute, Networking, Databases, Cloud Operations, Security and Serverless.

## Limitations

The implementation reproduces the core machine learning and inference logic locally. AWS infrastructure deployment, REST API hosting and IAM authentication were not performed.

## Conclusion

The adapted workflow successfully demonstrates data preprocessing, model training, serialization, inference, prediction consistency and input validation.
