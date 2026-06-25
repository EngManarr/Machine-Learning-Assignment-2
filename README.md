# Machine Learning Assignment 2

## Customer Personality Analysis

### Project Overview

This project applies supervised and unsupervised machine learning techniques to the Customer Personality Analysis dataset. The objective is to analyze customer behavior, predict campaign responses, and segment customers into meaningful groups.

### Dataset

The dataset used in this project is:

* **File:** `marketing_campaign.csv`
* **Source:** Kaggle - Customer Personality Analysis

### Project Tasks

#### 1. Data Preprocessing

* Handling missing values
* Data cleaning and filtering
* Feature encoding
* Feature scaling

#### 2. Feature Engineering

* Creating Age from Year_Birth
* Creating TotalSpending from customer purchase amounts
* Creating TotalChildren from household information

#### 3. Regression Models

Predicting customer spending using:

* Linear Regression
* Ridge Regression
* Decision Tree Regressor

Evaluation Metrics:

* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

#### 4. Classification Models

Predicting customer response to marketing campaigns using:

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Random Forest Classifier

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

#### 5. Customer Segmentation

Applying K-Means Clustering for customer segmentation based on:

* Income
* Total Spending
* Age
* Total Children

Visualization:

* Elbow Method
* PCA Scatter Plot

### Requirements

Install the required Python packages:

```bash
pip install -r requirements.txt
```

### Running the Project

1. Download the dataset (`marketing_campaign.csv`).
2. Place the dataset in the project directory.
3. Open the Jupyter Notebook file.
4. Run all notebook cells sequentially.

### Repository Contents

* `Machine_Learning_Assignment_2.ipynb`
* `marketing_campaign.csv`
* `requirements.txt`
* `README.md`

### Author

Machine Learning Assignment 2
