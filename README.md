# Diabetes Data Preparation and Feature Engineering Project

This repository contains a complete data preparation and feature engineering pipeline for the Pima Indians Diabetes dataset.
The project focuses on transforming raw medical data into a clean, structured format ready for machine learning model training.

## Objective

Diabetes prediction models rely heavily on data quality.
Raw medical datasets often contain missing values, inconsistent units, and biologically impossible zeros.

This project aims to:
- Clean and validate patient medical data
- Handle missing values appropriately
- Perform scaling, encoding, and feature engineering
- Balance class distribution for robust model training
- Export a ready-to-use dataset for predictive modeling

## Project Workflow

The data preparation process is divided into the following phases:

1. Data Loading and Understanding
   - Load and inspect raw data (`Diabetes Missing Data.csv`), identifying structure, types, and initial statistics.

2. Data Cleaning
   - Replace biologically invalid zero values with `NaN`
   - Impute missing values using the median

3. Feature Engineering
   - Create new categorical bins for BMI, glucose, and age
   - Encode categorical variables using one-hot encoding
   - Scale numeric features using StandardScaler

4. Data Imbalance Handling
   - Apply SMOTE (Synthetic Minority Oversampling Technique) to balance the dataset

5. Data Reduction (Optional)
   - Perform correlation analysis, SelectKBest feature selection, and PCA for dimensionality reduction

6. Export Final Data
   - Save the processed dataset as `output/diabetes_processed_data.csv`

## Repository Structure

