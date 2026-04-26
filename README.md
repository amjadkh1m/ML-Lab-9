# Loan Data Analysis & Prediction

## Overview
This project focuses on analyzing loan data and building machine learning models to predict whether a borrower will fully repay a loan or not.

It includes data exploration, visualization, preprocessing, and classification models using Decision Tree and Random Forest algorithms.


## Dataset
The dataset used in this project is loan_data.csv.

It contains financial and behavioral information about borrowers, including:

- credit.policy  
- purpose  
- int.rate  
- installment  
- log.annual.inc  
- dti  
- fico  
- days.with.cr.line  
- revol.bal  
- revol.util  
- inq.last.6mths  
- delinq.2yrs  
- pub.rec  
- not.fully.paid (Target Variable)


## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Load dataset using pandas  
- Explore structure using:
  - info()
  - head()
  - describe()


### 2. Data Visualization
- FICO distribution by credit policy  
- FICO distribution by repayment status  
- Loan purpose vs repayment status  
- Relationship between FICO and interest rate using:
  - Joint Plot  
  - Linear Model Plot  


### 3. Data Preprocessing
- Convert categorical variable purpose into dummy variables  
- Define feature matrix (X) and target variable (y)


### 4. Train-Test Split
- Split dataset into training and testing sets using sklearn


### 5. Model Building

#### Decision Tree
- Train Decision Tree Classifier  
- Make predictions on test data  

#### Random Forest
- Train Random Forest Classifier  
- Make predictions on test data  


### 6. Model Evaluation
- Confusion Matrix  
- Classification Report  
- Performance comparison between models  


## Results
The Random Forest model performs better than the Decision Tree model due to its ensemble learning approach, which reduces overfitting and improves accuracy.


## Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  


## How to Run

1. Clone the repository:  git clone <repository-link>
2. Install dependencies: pip install pandas numpy matplotlib seaborn scikit-learn
3. Add dataset file:
- Place loan_data.csv in the project directory

4. Run the script: python main.py
