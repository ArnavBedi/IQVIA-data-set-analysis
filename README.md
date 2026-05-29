# Healthcare Utilization Analysis using Random Forest (IQVIA Dataset)

## Overview
This project explores healthcare utilization patterns using a real-world IQVIA healthcare dataset. The objective was to analyze relationships between healthcare visit channels and identify meaningful patterns using a Random Forest classification model.

The project focuses on understanding how variables such as hospital visits, office visits, telehealth usage, and other healthcare interactions relate to broader healthcare behavior. In addition to model development, the analysis included preprocessing healthcare data, feature engineering, and evaluating feature importance to better understand which variables contribute most to prediction outcomes.

## Dataset
The dataset used in this project comes from IQVIA, a healthcare data and analytics company. The data contains information related to healthcare utilization trends, including:

- Hospital visits  
- Office visits  
- Telehealth visits  
- Other healthcare channels  
- Monthly healthcare activity patterns  

Data preprocessing steps included:
- Cleaning and formatting healthcare records
- Handling missing values
- Transforming date variables into usable features
- Converting abbreviated numerical values (e.g., K, M) into standardized formats
- Preparing categorical features for machine learning

## Model Used
A Random Forest Classifier was selected due to its ability to:

- Handle complex feature interactions
- Reduce overfitting compared to a single decision tree
- Identify feature importance
- Perform well on structured healthcare datasets

The model was trained and evaluated using a train-test split approach to assess predictive performance and generalizability.

## Key Skills Demonstrated
- Python
- Machine Learning
- Random Forest Classification
- Healthcare Data Analysis
- Data Cleaning & Preprocessing
- Feature Engineering
- Model Evaluation
- Data Visualization
- Statistical Analysis

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Key Takeaway
This project strengthened my understanding of applying machine learning techniques to real-world healthcare data. It highlighted how healthcare utilization trends can be analyzed through predictive modeling and demonstrated the importance of preprocessing, feature engineering, and model interpretability in healthcare analytics.


# Predicting Hospital Usage with AdaBoost (IQVIA Healthcare Dataset)

## Overview
This project investigates whether monthly healthcare visit patterns can predict whether hospital usage will be above or below the median level using a Decision Tree AdaBoost classification model.

The goal of this analysis was to understand whether healthcare interactions outside of hospitals, such as office visits, telehealth appointments, and other healthcare channels, contain predictive signals for hospital demand. This type of modeling has practical applications in healthcare resource planning, staffing, and preventive care strategies.

## Problem Statement
The primary research question explored in this project was:

Can monthly healthcare visit patterns predict high or low hospital usage?

To answer this question, hospital utilization was converted into a binary classification problem:

- 1 = Above median hospital usage
- 0 = At or below median hospital usage

The model attempts to classify hospital demand based on a limited but meaningful feature set.

## Dataset
The dataset used for this analysis comes from IQVIA, a healthcare analytics company that provides healthcare-related data for research and industry applications.

### Features Used
The model used the following variables:

- Month → captures seasonal trends  
- Office Visits → non-hospital care activity  
- Other Visits → alternative care interactions  
- Telehealth Visits → remote healthcare utilization  

### Target Variable
- Hospital Usage (Above/Below Median)

Data preprocessing included:
- Handling missing values
- Converting invalid values to numeric
- Feature selection
- Target engineering for classification

## Model Used
The project used an AdaBoost Classifier with a Decision Tree base learner.

### Why AdaBoost?
AdaBoost was chosen because it:
- Improves weak learners through iterative boosting
- Reduces classification error
- Performs well on structured tabular datasets
- Helps improve predictive accuracy compared to a single decision tree

### Model Configuration
- Base Model: Decision Tree (max_depth = 2)
- Estimators: 50
- Learning Rate: 0.5
- Stratified Train/Test Split (80/20)

Performance was evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report

The project also analyzed how model performance changed as the number of estimators increased, helping evaluate model stability and optimization.

## Key Skills Demonstrated
- Healthcare Analytics
- Machine Learning
- Ensemble Learning (AdaBoost)
- Classification Modeling
- Feature Engineering
- Model Evaluation
- Data Visualization
- Python for Data Science

## Technologies
- Python
- Pandas
- Scikit-learn
- Matplotlib

## Real World Significance
Understanding patterns in hospital demand can help healthcare systems make better operational decisions. Predictive models like this could potentially support:

- Staffing optimization
- Hospital resource allocation
- Bed availability planning
- Early intervention through outpatient or telehealth services

## Key Takeaway
This project demonstrated how a relatively small healthcare feature set can still provide meaningful predictive insights. It strengthened my experience working with real-world healthcare data and applying ensemble machine learning methods to healthcare-related problems.
