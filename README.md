# Titanic Survival Analysis (Exploratory Data Analysis & Baseline Model)

## Project Overview
This project explores the Titanic dataset to understand which factors influenced passenger survival. The analysis focuses on basic exploratory data analysis (EDA), feature engineering, visualization, and a simple baseline machine learning model.

> **Note:** Only the `train.csv` file from the Titanic dataset was used in this project.

---

## Objectives
- Explore survival patterns in the Titanic dataset
- Identify key factors related to survival
- Perform basic feature engineering
- Build a simple and interpretable baseline model
- Practice end-to-end data analysis using Python

---

## Dataset
- **Source:** Titanic dataset (Kaggle)
- **File used:** `train.csv`
- **Target variable:** `Survived`
  - `0` = Did not survive  
  - `1` = Survived  

---

## Tools & Libraries
- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

## Project Structure
The analysis is divided into three main steps:

### 1. Exploratory Data Analysis (EDA)
- Overall survival distribution
- Survival by:
  - Sex
  - Passenger class
  - Age group (child vs adult)
  - Family size
- Grouped statistical analysis using `groupby`

### 2. Data Visualization
- Bar plots for survival rates by key features
- Comparison of survival across sex and passenger class
- Family size survival trends
- Fare distribution using box plots

### 3. Baseline Modeling
- Feature selection based on EDA findings
- One-hot encoding for categorical variables
- Train-test split with stratification
- Logistic Regression model using a pipeline
- Model evaluation using:
  - Confusion matrix
  - Classification report
- Interpretation of model coefficients

---

## Features Used
- Sex
- Passenger class (`Pclass`)
- Child indicator (`is_child`)
- Family size and family category
- Traveling alone indicator (`is_alone`)
- Fare

---

## Model Performance
- **Model:** Logistic Regression
- **Accuracy:** ~81%
- The model provides reasonable performance while remaining simple and interpretable.
- Results align well with insights discovered during EDA.

---

## Key Insights
- Female passengers had much higher survival rates.
- Higher passenger class and higher fares were associated with survival.
- Children survived at higher rates than adults.
- Passengers traveling with small families had better survival chances.
- Traveling alone reduced survival probability.

---

## Limitations
- Only the training dataset was used.
- No hyperparameter tuning was performed.
- The model is intended as a baseline, not an optimized solution.

---

## Future Improvements
This project may be expanded as learning progresses, including:
- Using `test.csv` for final predictions
- Trying additional models (Decision Trees, Random Forests, etc.)
- Feature scaling and selection improvements
- Cross-validation and hyperparameter tuning
- More advanced visualizations

---

📌 Note

*This project is part of my learning journey in data analysis and machine learning. Feedback and suggestions are always welcome*.

— **Ghost**