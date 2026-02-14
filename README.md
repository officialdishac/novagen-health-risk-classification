# NovaGen Health Risk Classification System

This project builds a supervised machine learning system to classify individuals as Healthy or High Risk based on biomedical and lifestyle data.

## Problem Statement

NovaGen Research Labs aims to identify individuals at higher health risk using large-scale health records. The objective is to develop a predictive model that minimizes missed high-risk cases.

In this project, Recall is prioritized over accuracy because failing to identify a high-risk individual can have serious consequences.

---

## Dataset Overview

The dataset contains ~9,800 individual health records including:

- Age
- BMI
- Blood Pressure
- Cholesterol
- Glucose Level
- Heart Rate
- Sleep Hours
- Exercise Hours
- Stress Level
- Smoking & Alcohol Habits
- Diet Type (One-Hot Encoded)
- Blood Group (One-Hot Encoded)
- Medical History
- Target (Healthy / High Risk)

---

## Machine Learning Models Used

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest Classifier
- Gradient Boosting Classifier
- Voting Classifier (Ensemble)

---

## Model Evaluation Strategy

- Train/Test Split (80/20, Stratified)
- Standard Scaling (for distance-based models)
- Accuracy
- Recall (Primary Metric)
- Classification Report

Recall is emphasized to reduce false negatives (missed high-risk individuals).

---

## How to Run

1. Place `novagen_dataset.csv` inside the `data` folder.
2. Install required libraries.
3. Open the notebook and run all cells.

Dataset is not included in this repository.