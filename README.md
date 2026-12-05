# British Airways Customer Booking Analysis

## Project Overview

This project focuses on analyzing customer booking behavior for British Airways using Data Science and Machine Learning techniques.

The objective is to identify patterns in customer booking behavior and predict whether a customer will complete a flight booking based on various factors such as sales channel, trip type, route, booking origin, purchase lead time, and length of stay.

A Random Forest Classification model is developed to predict booking completion and evaluate the factors influencing customer booking decisions.

## Project Objectives

- Analyze customer booking data to identify meaningful patterns.
- Understand factors influencing booking completion.
- Perform data exploration and feature engineering.
- Build a Machine Learning classification model.
- Evaluate model performance using multiple evaluation metrics.
- Identify important features affecting booking behavior.
- Generate insights to support data-driven business decisions.

## Dataset Information

- **Dataset:** Customer Booking Dataset
- **Total Records:** 50,000
- **Total Features:** 14
- **Target Variable:** `booking_complete`

The target variable indicates whether a customer successfully completed a booking.

| Value | Meaning |
|---|---|
| 0 | Booking not completed |
| 1 | Booking completed |

## Technologies & Libraries Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical computations
- Matplotlib – Data visualization
- Scikit-learn – Machine Learning
- Random Forest Classifier – Predictive modeling
- Jupyter Notebook – Development environment

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the customer booking dataset using Pandas.
- Examined the dataset structure and initial records.

### 2. Exploratory Data Analysis (EDA)
- Analyzed dataset dimensions and data types.
- Generated descriptive statistical summaries.
- Checked missing values.
- Examined booking completion counts and proportions.

### 3. Data Preprocessing and Feature Engineering

Created additional features to improve the model's ability to identify booking patterns:

- **Flight Day Encoding:** Converted flight days into cyclical sine and cosine features.
- **Weekend Indicator:** Identified whether a flight was scheduled on Saturday or Sunday.
- **Purchase Lead per Stay:** Calculated the ratio of purchase lead time to length of stay.
- **Purchase Lead Band:** Grouped purchase lead time into meaningful intervals.

Categorical variables were transformed using One-Hot Encoding.

### 4. Model Development

Implemented a **Random Forest Classifier** with the following configuration:

- Number of estimators: 100
- Maximum depth: 16
- Minimum samples per leaf: 5
- Class balancing: Balanced Subsample
- Random state: 42

A Scikit-learn Pipeline was used to combine feature engineering, preprocessing, and model training.

### 5. Model Validation

Used Stratified K-Fold Cross-Validation with 3 splits to evaluate model consistency.

The following evaluation metrics were considered:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Average Precision

### 6. Model Evaluation

The dataset was divided into:

- Training Data: 80%
- Testing Data: 20%

The trained model was evaluated using:

- Accuracy Score
- Precision Score
- Recall Score
- F1-Score
- ROC-AUC Score
- Average Precision
- Classification Report
- Confusion Matrix

### 7. Feature Importance Analysis

Analyzed Random Forest feature importance to identify the variables contributing most to booking predictions.

The encoded feature importance values were grouped by their original features and visualized using a horizontal bar chart.

## Machine Learning Algorithm

**Random Forest Classification**

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

In this project, it is used to classify whether a customer will complete a booking based on the available customer booking information.

## Repository Structure

```text
DataScience-British-Airways/
│
├── British_Airways_Customer_Booking_Analysis.ipynb
│
├── British_Airways_Customer_Booking_Results.pptx
│
├── British_Airways_Lounge_Eligibility_Completed
│
├── customer_booking.csv
│
└── README.md
```

*Note: Update filenames in this structure to match the exact filenames in your repository.*

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd DataScience-British-Airways
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open the British Airways Customer Booking Analysis notebook and execute the cells sequentially.

Make sure `customer_booking.csv` is available in the project directory.

## Key Outcomes

- Analyzed 50,000 customer booking records.
- Explored customer booking completion patterns.
- Developed a Random Forest classification pipeline.
- Applied feature engineering and categorical encoding.
- Evaluated model performance using cross-validation and test data.
- Identified influential features through feature importance analysis.

*Actual model performance scores can be added after running the notebook.*

## Business Applications

- Understanding customer booking behavior.
- Identifying factors associated with booking completion.
- Supporting airline marketing strategies.
- Improving customer booking experience.
- Supporting data-driven business decisions.

## Future Enhancements

- Hyperparameter tuning for improved model performance.
- Comparison with Logistic Regression, XGBoost, and other classifiers.
- Development of an interactive Power BI or Tableau dashboard.
- Deployment of the prediction model using Flask or Streamlit.
- Development of customer booking behavior insights.

## Author

**Shristi Choubey**

Computer Science and Engineering Student

**Project Domain:** Data Science | Machine Learning | Business Analytics
