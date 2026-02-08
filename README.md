## Sales Data Analysis & Revenue Prediction

This project analyzes sales data from an electronics store and builds a baseline machine learning model to predict daily revenue.

The goal of the project is to demonstrate practical skills in data cleaning, exploratory data analysis, feature engineering, visualization, and basic machine learning.

---

### Dataset

The dataset consists of multiple CSV files with sales data, including:

- Order Date  
- Product  
- Quantity Ordered  
- Price Each  
- Purchase Address  

Files were merged into a single dataset before analysis.

---

### Data Cleaning

- Removed missing and corrupted rows  
- Converted columns to numeric types  
- Parsed `Order Date` into datetime format  
- Created new features:
  - Month  
  - Hour  
  - City  
  - State  

---

### Exploratory Data Analysis

Key questions explored:

- Which month had the highest revenue  
- Which city generated the most sales  
- At what time of day sales peak  
- Which products are sold most frequently  

Visualizations were created using Matplotlib.

---

### Feature Engineering

- Revenue = Quantity Ordered × Price Each  
- Aggregation to daily sales level  
- Calendar-based features extracted from dates  

---

### Machine Learning

- Problem: Regression  
- Target: Daily total revenue  
- Features:
  - Day  
  - Month  
  - Weekday  

Model used:
- Linear Regression (baseline)

Evaluation:
- Mean Absolute Error (MAE)  
- R² score  

The model is intended as a baseline to demonstrate an end-to-end ML workflow.

---

### Technologies

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

### How to Run

Install dependencies and open the notebook:

```bash
pip install pandas numpy matplotlib scikit-learn
