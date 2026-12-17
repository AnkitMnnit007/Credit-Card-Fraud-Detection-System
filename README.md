# Credit-Card-Fraud-Detection-System

## Project Overview

The Credit Card Fraud Detection System is a machine learning project designed to identify fraudulent credit card transactions and distinguish them from genuine transactions.

The main objective is to build a model that can recognize suspicious transaction patterns and help detect fraud using machine learning techniques.

Since fraudulent transactions are very rare compared to genuine transactions, detecting them accurately is a challenging classification problem.

This project covers exploratory data analysis, data preprocessing, handling imbalanced data, machine learning model development, model optimization, and evaluation.

## Problem Statement

Credit card fraud is a major concern for banks and financial institutions. Fraudulent transactions can lead to financial losses for customers and businesses.

The challenge is to identify fraudulent transactions accurately while minimizing incorrect fraud alerts for genuine transactions.

This project explores machine learning approaches to detect fraudulent transactions in highly imbalanced financial data.

## Objectives

- Analyze credit card transaction data to understand fraud patterns.
- Perform exploratory data analysis and data preprocessing.
- Handle the imbalance between fraudulent and genuine transactions.
- Train and compare multiple machine learning classification models.
- Improve model performance using hyperparameter tuning and cross-validation.
- Evaluate models using suitable classification metrics.

## Dataset

The project uses a credit card transaction dataset containing anonymized transaction features, transaction amounts, and labels indicating whether a transaction is fraudulent.

### Dataset Features

- **Time:** Time elapsed between a transaction and the first transaction in the dataset.
- **V1 to V28:** Anonymized numerical features obtained using Principal Component Analysis (PCA).
- **Amount:** Transaction amount.
- **Class:** Indicates whether a transaction is genuine or fraudulent.

### Target Variable

| Class | Description |
|---|---|
| 0 | Genuine Transaction |
| 1 | Fraudulent Transaction |

The dataset is highly imbalanced because fraudulent transactions account for only a very small percentage of all transactions.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset and identify patterns related to fraudulent transactions.

Key activities included:

- Understanding the structure and features of the dataset.
- Analyzing genuine and fraudulent transactions.
- Studying the imbalance between the two classes.
- Exploring relationships between transaction features.
- Creating visualizations to understand the data.

### 2. Data Preprocessing

The data was prepared for machine learning by performing the required preprocessing steps.

Activities included:

- Separating input features and target labels.
- Splitting the dataset into training and testing sets.
- Using stratified splitting to maintain class distribution.
- Scaling numerical features where required.
- Preparing the data for model training and evaluation.

### 3. Handling Imbalanced Data

The dataset contains significantly more genuine transactions than fraudulent transactions.

To address this issue, the project uses SMOTE (Synthetic Minority Over-sampling Technique).

SMOTE generates synthetic examples of fraudulent transactions in the training data, helping machine learning models learn patterns from the minority class.

### 4. Machine Learning Models

The following classification algorithms were implemented and evaluated:

- Logistic Regression
- Random Forest Classifier
- K-Nearest Neighbors (KNN) Classifier

These models were trained to classify credit card transactions as genuine or fraudulent.

### 5. Model Optimization

GridSearchCV was used to find suitable model parameters and improve model performance.

Five-fold cross-validation was used to evaluate model performance across multiple training and validation splits.

This helped compare different model configurations and select suitable parameters.

### 6. Model Evaluation

The models were evaluated using different classification metrics.

- **Accuracy:** Measures the percentage of correctly classified transactions.
- **Precision:** Measures how many transactions predicted as fraud were actually fraudulent.
- **Recall:** Measures how many actual fraudulent transactions were correctly detected.
- **F1-Score:** Balances precision and recall.

These metrics help evaluate the model beyond overall accuracy, which can be misleading for highly imbalanced datasets.

## Model Results

The K-Nearest Neighbors classifier achieved the following results on the test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 99.83% |
| Precision | 50% |
| Recall | 86% |
| F1-Score | 63.18% |
| ROC-AUC | 92.83% |

The model achieved high overall accuracy and successfully identified a substantial proportion of fraudulent transactions.

Since the dataset is highly imbalanced, accuracy alone is not sufficient to measure model effectiveness. Precision, recall, and F1-score provide a better understanding of fraud detection performance.

## Project Structure

```text
Credit-Card-Fraud-Detection-System/
│
├── Credit Card Fraud Detection.ipynb
├── Model_Final.ipynb
├── CreditCardFraud.ipynb
├── README.md
│
└── creditcard.csv
```

### Files Description

- **Credit Card Fraud Detection.ipynb:** Exploratory data analysis and initial project exploration.
- **Model_Final.ipynb:** Machine learning model development, preprocessing, optimization, and evaluation.
- **CreditCardFraud.ipynb:** Additional fraud detection experiments and model implementation.
- **README.md:** Project documentation.
- **creditcard.csv:** Dataset used for analysis and model training.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AnkitMnnit007/Credit-Card-Fraud-Detection-System.git
cd Credit-Card-Fraud-Detection-System
```

### 2. Prepare the Dataset

Place the required credit card transaction dataset file named `creditcard.csv` in the project directory.

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
```

### 4. Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the required notebook and execute the cells sequentially.

## Key Learnings

- Understanding highly imbalanced datasets.
- Performing exploratory data analysis on financial transaction data.
- Preparing data for machine learning models.
- Using SMOTE to handle class imbalance.
- Training and comparing different classification algorithms.
- Improving model performance using GridSearchCV and cross-validation.
- Evaluating classification models using precision, recall, and F1-score.
- Understanding why accuracy alone can be misleading in fraud detection.

## Future Improvements

- Explore additional machine learning and ensemble models.
- Improve fraud detection while reducing false alarms.
- Develop a dashboard to visualize suspicious transactions.
- Build a real-time fraud detection system.

## Acknowledgements

This project explores machine learning classification techniques for identifying fraudulent credit card transactions using anonymized financial transaction data.

---

**Credit Card Fraud Detection System | Python | Machine Learning | Scikit-learn**
