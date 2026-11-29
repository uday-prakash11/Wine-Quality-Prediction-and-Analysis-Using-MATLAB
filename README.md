
#  Wine Quality Prediction and Analysis Using MATLAB



## 📌 Project Overview

This project focuses on analyzing and predicting wine quality using MATLAB and machine learning techniques.

The analysis uses physicochemical properties of red and white wine samples to identify patterns, explore relationships between chemical characteristics, and evaluate predictive models.

The project applies three major analytical approaches:

- **Classification:** Categorizing wines into Low, Medium, and High quality groups.
- **Regression:** Predicting numerical wine quality scores.
- **Clustering:** Identifying hidden patterns and natural groupings using K-means.

The objective is to demonstrate how statistical analysis and machine learning can transform raw datasets into meaningful analytical insights.

## 🎯 Project Objectives

- Analyze physicochemical characteristics of red and white wines.
- Explore relationships between chemical properties and wine quality.
- Apply classification and regression algorithms.
- Identify hidden patterns using unsupervised learning.
- Reduce data dimensionality using PCA.
- Compare machine learning models using appropriate evaluation metrics.

## 📊 Dataset Description

The project uses the Wine Quality dataset containing 6,497 red and white wine samples.

### Key Features

| Feature | Description |
|---|---|
| Fixed Acidity | Measures non-volatile acids |
| Volatile Acidity | Measures volatile acid content |
| Citric Acid | Measures citric acid concentration |
| Residual Sugar | Amount of sugar remaining |
| Chlorides | Salt concentration |
| Free SO2 | Free sulfur dioxide |
| Total SO2 | Total sulfur dioxide |
| Density | Wine density |
| pH | Acidity level |
| Sulphates | Sulphate concentration |
| Alcohol | Alcohol percentage |
| Quality | Expert-assigned quality score |

## 🛠️ Technologies & Tools

| Technology | Application |
|---|---|
| MATLAB | Data analysis and model development |
| Classification Learner | Classification modeling |
| Regression Learner | Regression modeling |
| Machine Learning Toolbox | Model training and evaluation |
| PCA | Dimensionality reduction |
| K-means | Unsupervised clustering |
| Data Visualization | Analytical result interpretation |

## 🔍 Project Methodology

### 1. Classification Analysis

**Objective:** Predict wine quality categories based on physicochemical properties.

Algorithms investigated:

- Decision Trees
- Support Vector Machines (SVM)
- Gaussian SVM
- Bagged Trees Ensemble

**Best documented result:**
- Model: Bagged Trees
- Validation Accuracy: 71.7%

### 2. Regression Analysis

**Objective:** Predict numerical wine quality scores using regression algorithms.

Models investigated:

- Linear Regression
- Regression Trees
- Support Vector Regression
- Bagged Trees Regression
- Gaussian Process Regression

**Best documented result:**
- Model: Rational Quadratic Gaussian Process Regression
- Validation RMSE: 0.58041

### 3. K-Means Clustering

**Objective:** Discover natural groupings in wine samples without using predefined quality labels during clustering.

Key activities:

- Feature standardization
- K-means clustering
- Cluster evaluation
- Silhouette score analysis
- Cluster comparison

### 4. Principal Component Analysis (PCA)

PCA was applied to reduce the dimensionality of the dataset and visualize patterns across wine samples.

**Variance explained:**
- First Principal Component: 28.17%
- Second Principal Component: 17.51%
- Combined Variance: 45.68%

## 📈 Model Performance Summary

| Analysis | Model / Technique | Result |
|---|---|---|
| Classification | Bagged Trees | 71.7% Accuracy |
| Regression | Rational Quadratic GPR | 0.58041 RMSE |
| Clustering | K-means (3 clusters) | 0.2978 Silhouette Score |
| Dimensionality Reduction | PCA (2 components) | 45.68% Variance |

## 📊 Evaluation Techniques

The project documents the use of:

- Confusion Matrix
- Validation Accuracy
- Root Mean Squared Error (RMSE)
- Residual Analysis
- Silhouette Score
- PCA Variance Analysis
- Predicted vs Actual Comparison

## 💡 Key Analytical Insights

- Wine quality can be investigated using measurable physicochemical properties.
- Ensemble learning achieved better classification performance than the initially investigated Gaussian SVM.
- Gaussian Process Regression produced the lowest documented validation RMSE among the tested regression models.
- K-means identified underlying data groupings, although the clusters showed some overlap.
- PCA provided a two-dimensional representation of the high-dimensional dataset.

## 🧠 Skills Demonstrated

- MATLAB Programming
- Data Analytics
- Exploratory Data Analysis
- Statistical Analysis
- Machine Learning
- Classification and Regression
- K-means Clustering
- Principal Component Analysis
- Predictive Analytics
- Model Evaluation
- Data Visualization

## 📁 Project Evidence

The archived project contains documented analytical outputs, including:

- Classification confusion matrices
- Regression prediction plots
- Residual analysis
- K-means clustering visualizations
- PCA plots
- Silhouette analysis
- Model evaluation results



## 📚 Learning Outcomes

This project demonstrates the application of multiple machine learning techniques to a real-world analytical dataset.

It provides practical exposure to predictive modeling, statistical evaluation, clustering, dimensionality reduction, and interpreting analytical results.


