# McDonald's Store Closure Prediction using Machine Learning

## Overview

This project applies machine learning techniques to analyze operational and geographic factors influencing McDonald’s store closures in the United States. Using large-scale Yelp business data and U.S. population metrics, the project identifies key drivers of closure risk and provides actionable, data-driven insights to support strategic location and operations planning.

## Business Problem

McDonald’s has experienced a net decline in U.S. store count due to rising competition, operational costs, and changing consumer behavior. The goal of this project is to proactively predict store closure risk and identify which factors most strongly impact store survival.

## Objectives

- Predict the likelihood of McDonald’s store closures using machine learning
- Analyze the impact of operating hours, location, population size, and business attributes
- Identify the most important features influencing closure risk
- Provide recommendations for store operations and expansion strategy

## Dataset

- **Source:** Yelp Business Listing Data (AWS Marketplace)
- **Scope:** U.S. McDonald’s locations only
- **Sample Size:** ~13,500 stores
- **Features Include:**
  - Store location (city, state)
  - Operating hours
  - Yelp category tags
  - City population and population category
  - Store closure status (target variable)

## Methodology

1. Data ingestion and filtering using PySpark
2. Data cleaning and feature engineering
3. One-hot encoding for categorical variables
4. Logistic Regression modeling using PySpark ML
5. Model evaluation using ROC-AUC
6. Feature importance analysis to identify key predictors

## Models Used

- Logistic Regression (PySpark ML)
- Feature Importance Analysis

## Key Results

- **ROC-AUC:** ~0.78 (strong predictive performance)
- Stores with **longer operating hours** show lower closure risk
- **State-level location** emerged as the strongest predictor of store closure
- Contrary to expectations, stores in larger cities showed higher closure risk
- Yelp category count did not significantly improve predictive performance

## Tools & Technologies

- Python
- PySpark (SQL & ML)
- Pandas
- Matplotlib
- Jupyter Notebook
- AWS-hosted Yelp data

## Key Insights

- Closure prevention strategies should prioritize **state-level market analysis**
- Extended operating hours may justify higher labor costs to reduce closure risk
- Urban markets may require differentiated strategies due to higher competition
- Machine learning can effectively support location-based decision-making

## How to Run

1. Clone the repository
2. Install required dependencies
3. Open the Jupyter notebooks
4. Run the PySpark workflows for modeling and analysis

## Project Context

This project was completed as part of **BUDT 737: Enterprise Cloud Computing and Big Data** at the University of Maryland.

## Contributors

- Dhruv Narula

## Disclaimer

This project is for academic and analytical purposes only and does not represent official McDonald’s corporate data or decisions.
