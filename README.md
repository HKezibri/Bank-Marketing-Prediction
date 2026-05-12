# Bank Marketing Prediction

## Description

Bank Marketing Prediction is an academic machine learning project focused on predicting the success of bank telemarketing campaigns.

The project uses a dataset from a Portuguese banking institution, where clients were contacted by phone to subscribe to a long-term deposit offer. The goal is to predict whether a client will subscribe to the offer based on demographic, financial and campaign-related information.

This is a supervised binary classification problem, where the target variable indicates whether the client subscribed to the offer or not.

## Objective

The main objective of this project is to build and compare machine learning models able to predict whether a client will subscribe to a bank term deposit after a marketing campaign.

The project focuses on:

- Understanding the dataset
- Performing exploratory data analysis
- Preparing and encoding the data
- Handling class imbalance
- Training classification models
- Comparing model performance
- Selecting the best model according to the project objective

## Dataset

The dataset used in this project is the Bank Marketing dataset from the UCI Machine Learning Repository.

It contains information about a Portuguese bank marketing campaign based on phone calls.

The dataset includes:

- Client personal information
- Financial information
- Campaign-related variables
- Previous campaign information
- Target variable indicating subscription to a term deposit

## Features

The dataset contains 16 input variables and 1 target variable.

### Client and financial variables

- Age
- Job
- Marital status
- Education
- Default credit
- Account balance
- Housing loan
- Personal loan

### Campaign variables

- Contact type
- Day of last contact
- Month of last contact
- Call duration
- Number of contacts during the campaign
- Number of days since previous contact
- Number of previous contacts
- Outcome of the previous campaign

### Target variable

- `y`: indicates whether the client subscribed to a term deposit (`yes` or `no`)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Imbalanced-learn / SMOTE
- Category Encoders
- Google Colab / Jupyter Notebook

## Exploratory Data Analysis

The project includes an exploratory analysis of both numerical and categorical variables.

The EDA includes:

- Dataset structure analysis
- Data types verification
- Missing values check
- Duplicate values check
- Summary statistics
- Numerical variable distributions
- Categorical variable distributions
- Target variable analysis

The dataset contains 4521 entries and 17 columns, with no missing values.

## Preprocessing

Several preprocessing steps were applied before model training:

- Encoding of categorical variables
- Discretization of numerical variables for the Naïve Bayes model
- Feature transformation
- Train-test split
- Class imbalance handling using SMOTE

SMOTE was used because the dataset is highly imbalanced, with far fewer clients subscribing to the offer compared to those who did not.

## Machine Learning Models

Two classification models were implemented and compared:

- Logistic Regression
- Naïve Bayes Classifier

The models were trained and evaluated on both a sample dataset and the full dataset.

## Evaluation Metrics

The models were evaluated using several classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC AUC
- Confusion matrix
- ROC curve

Since the business objective is to identify potential clients who may subscribe to the offer, recall was considered an important metric.

## Results

The results showed that Naïve Bayes achieved a higher recall than Logistic Regression.

Naïve Bayes was better at identifying clients likely to subscribe to the offer, which makes it more suitable when the objective is to maximize the detection of potential positive clients.

However, this higher recall came with lower precision, meaning that the model also produced more false positives.

## Conclusion

This project highlights the importance of preprocessing, class imbalance handling and model comparison in a binary classification problem.

Logistic Regression provided more balanced results, while Naïve Bayes achieved better recall. Based on the objective of identifying as many potential subscribers as possible, Naïve Bayes was selected as the most suitable model.
