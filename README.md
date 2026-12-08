# AWS Data Engineering & Machine Learning Projects

## Project Overview

This repository contains three practical projects developed as part of the Terminal 34 Data Science program, covering data analytics, ETL pipelines, machine learning, and serverless inference.

Due to AWS Free Tier account access issues, the original AWS workflows were adapted to Google Colab and Google Drive while preserving their core processing logic and learning objectives.

## AWS Architecture Adaptation

| AWS Service | Alternative Implementation |
|---|---|
| Amazon EC2 | Google Colab runtime |
| Amazon S3 | Google Drive and local file storage |
| AWS Lambda | Python processing and inference functions |
| Amazon API Gateway | Simulated JSON requests and responses |
| Amazon CloudWatch | Notebook execution outputs and validation tests |
| AWS IAM | Theoretical and practical training through AWS Educate |

## Task 01 — Airbnb Data Analytics

### Objective

Analyze Airbnb listings to identify pricing patterns, property distribution, and neighborhood trends.

### Implementation

- Data extraction and preprocessing.
- Missing value management and data cleaning.
- Exploratory data analysis.
- Descriptive statistics.
- Neighborhood and room-type analysis.
- Data visualization.
- Export of processed datasets to Google Drive.

### Results

| Metric | Result |
|---|---:|
| Original records | 500 |
| Cleaned records | 467 |
| Neighborhoods | 15 |
| Average price | $292.59 |
| Median price | $144.00 |

### Deliverables

- Jupyter notebook.
- Three data visualizations.
- Two exported CSV files.

## Task 02 — Retail ETL Pipeline

### Objective

Develop an ETL pipeline to process retail transactions, validate data quality, and generate business reports.

### Implementation

- Extracted data from the UCI Online Retail dataset.
- Validated required columns.
- Removed missing values, duplicate records, and invalid transactions.
- Calculated revenue and business metrics.
- Implemented reusable Python processing functions.
- Tested valid and invalid datasets.
- Exported cleaned data and structured JSON reports.

### Results

| Metric | Result |
|---|---:|
| Original records processed | 10,000 |
| Cleaned records | 7,412 |
| Removed records | 2,588 |
| Total revenue | £147,487.63 |
| Countries | 15 |
| Unique customers | 303 |
| Units sold | 82,479 |

### Deliverables

- Jupyter notebook.
- `sales_clean.csv`
- `sales_report.json`

## Task 03 — Customer Churn Prediction

### Objective

Develop and validate a machine learning inference pipeline to predict customer churn using Logistic Regression.

### Implementation

- Loaded the IBM Telco Customer Churn dataset.
- Cleaned and transformed numerical features.
- Applied stratified training and testing splits.
- Trained a Logistic Regression model using Scikit-learn.
- Evaluated classification performance.
- Serialized model artifacts using Joblib and JSON.
- Implemented a simulated AWS Lambda inference handler.
- Calculated churn probabilities using the sigmoid function.
- Compared inference results against the original model.
- Validated invalid requests using simulated HTTP status codes.

### Model Features

- Customer tenure.
- Monthly charges.
- Total charges.

### Model Performance

| Metric | Result |
|---|---:|
| Original records | 7,043 |
| Cleaned records | 7,032 |
| Accuracy | 77% |
| Macro F1-score | 0.68 |
| Prediction consistency | 5/5 |
| Invalid request validation | 3/3 |

### Customer Risk Ranking

| Customer | Churn Probability | Prediction |
|---|---:|---|
| A | 76.36% | Yes |
| B | 53.91% | Yes |
| C | 33.73% | No |
| D | 5.02% | No |
| E | 0.57% | No |

All five simulated inference results matched the original Scikit-learn model within rounding precision. Invalid requests returned simulated HTTP status code 400.

### Deliverables

- Jupyter notebook.
- `model.joblib`
- `model.json`
- Customer prediction results.
- Input validation tests.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- JSON and CSV
- Google Colab
- Google Drive
- Git and GitHub

## Technical Skills Demonstrated

- Exploratory data analysis.
- Data preprocessing and validation.
- ETL pipeline development.
- Statistical analysis and visualization.
- Supervised machine learning.
- Model evaluation and serialization.
- Serverless inference simulation.
- Error handling and input validation.
- Cloud architecture fundamentals.
- Version control and technical documentation.

## AWS Educate Training

Completed seven AWS Educate badges:

- Getting Started with Storage
- Getting Started with Compute
- Getting Started with Networking
- Getting Started with Databases
- Getting Started with Cloud Operations
- Getting Started with Security
- Getting Started with Serverless

## Limitations

The projects reproduce the core data processing, analytics, machine learning, and inference logic using an alternative execution environment.

Actual AWS infrastructure provisioning, S3 event triggers, Lambda deployment, API Gateway hosting, IAM authentication, and CloudWatch monitoring were not implemented due to account access limitations.

The simulated components demonstrate application logic but do not constitute a production AWS deployment.

## Conclusion

These projects demonstrate the ability to adapt technical workflows across execution environments, implement data engineering and machine learning solutions, validate results, and document cloud architecture alternatives.

## Author

Lariza Amoros

Data Science | Machine Learning | Applied AI

Terminal 34 — 2026
