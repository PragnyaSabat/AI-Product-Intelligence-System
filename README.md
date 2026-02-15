# 📊 AI Product Intelligence System
## 🚀 Project Overview

The AI Product Intelligence System is an end-to-end Data Science project that transforms raw e-commerce data into actionable business insights using web scraping, machine learning, and interactive dashboards.

This project demonstrates a complete real-world data science pipeline — from automated data extraction to predictive modeling and business intelligence visualization.

## 🎯 Business Objective

To build a data-driven pricing intelligence system that:

Analyzes Amazon mobile product pricing and discount behavior

Predicts product prices using regression modeling

Classifies 5G capability using machine learning

Visualizes insights through interactive dashboards

The system supports pricing analytics, technology trend monitoring, and decision-making optimization.

## 📦 Dataset Details

Source: Amazon mobile/electronics listings

Total Records: ~1,400 products

Key Features:

Brand

Current Price & Original Price

Discount Percentage

RAM & Storage

5G Support

After preprocessing and feature engineering, the dataset expanded to ~100 engineered features for modeling.

## 🔧 Project Workflow
### 1️⃣ Web Scraping

Extracted structured product data from publicly available listings

Collected multi-field records (price, brand, storage, discount, etc.)

Generated clean CSV datasets

### 2️⃣ Data Cleaning & Preprocessing

Numeric conversion of price columns

Unit removal (GB formatting cleanup)

Median imputation for missing values

Categorical encoding (Brand, 5G support)

Feature engineering (discount indicators, derived metrics)

## 📊 Exploratory Data Analysis (EDA)

Key findings:

Product prices show right-skewed distribution with premium outliers

Brand significantly influences pricing strategy

5G-enabled devices are priced higher on average

Discounts play a strong role in competitive positioning

EDA insights guided feature selection and model design.

## 🤖 Machine Learning Models
### 📈 Price Prediction (Regression)

Model: Linear Regression

MAE: ~₹5,050

MSE: ~4.26 × 10⁸

R² Score: ~0.49

➡ The model explains nearly 50% of price variance, demonstrating practical predictive capability in real-world market data.

## 📶 5G Capability Classification

Model: Logistic Classification

Accuracy: 87.5%

Precision: 66.3%

Recall: 88.7%

F1-Score: 75.9%

ROC-AUC: 0.939

➡ High recall ensures most 5G devices are correctly identified, making it reliable for technology detection tasks.

## 📊 Interactive Dashboards
### 🖥 Streamlit Dashboard

KPIs: Average price, % 5G products, product count, discounts

Brand & 5G filters

Price distribution charts

Confusion matrix visualization

Drill-through and export features

### 📊 Plotly Dash Implementation

Violin plots

Scatter plots (Price vs Discount)

Stacked bar charts (5G vs Non-5G by Brand)

Median price and discount insights

The dashboards transform model outputs into decision-ready visual intelligence.

## 💡 Business Insights

Distinct pricing strategies across brands

Increasing 5G adoption in mid-to-premium segments

Discounts serve as key competitive levers

ML-driven analytics enhances pricing intelligence

## ⚠️ Limitations

Category-specific dataset

No seasonality or competitor dynamic modeling

Linear regression may not capture nonlinear pricing complexity

Minor class imbalance in 5G classification

## 🔮 Future Enhancements
Technical

Random Forest / XGBoost implementation

Time-series price tracking

SHAP-based explainability

Business

Real-time price monitoring system

Competitor benchmarking framework

Integration with recommendation engines

## 📂 Deliverables

Web Scraping Code

Data Cleaning & ML Modeling Code

Clean CSV Dataset

Interactive Dashboard

Final Report (PDF)

Project Demonstration Video

## 🏁 Conclusion

This project demonstrates how machine learning combined with interactive dashboards can convert raw e-commerce data into structured, predictive, and decision-support intelligence.

It reflects strong capabilities in:

Web Scraping

Feature Engineering

Predictive Modeling

Business Analytics

Dashboard Development

End-to-End Data Science Execution
