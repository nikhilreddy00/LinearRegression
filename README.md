# 📊 Linear Regression — Sales Forecasting for Mobile & Tablet Retail

## 🎯 Objective

Build a **Linear Regression** model to forecast sales for an online retailer selling mobiles and tablets, leveraging attributes such as advertising spend, pricing strategies, promotional activities, and customer engagement to enable data-driven decisions on inventory management and resource allocation.

## 📌 Business Context

A renowned online retailer needs to accurately forecast sales to:
- Minimize **stockouts** and **overstock** situations
- Optimize **marketing spend** and **inventory allocation**
- Gain a **competitive advantage** through informed decision-making

## 📁 Repository Structure

```
LinearRegression/
├── Sales.csv                                  # Source dataset (3,001 rows × 10 columns)
├── Hands_on_Linear_Regression.ipynb           # Jupyter Notebook (code + analysis)
├── Hands_on_Linear_Regression (1).ipynb       # Jupyter Notebook (with detailed outputs & plots)
└── README.md                                  # Project documentation
```

## 📋 Dataset Description

The dataset (`Sales.csv`) contains **3,000 records** across **10 features**:

| # | Feature | Type | Description |
|---|---------|------|-------------|
| 1 | `Advertising Expenditure` | Numerical | Amount spent on advertisements ($) across marketing channels |
| 2 | `Campaign Engagement Score` | Numerical | Score based on social media engagement (likes, comments, shares) |
| 3 | `Discount Percentage` | Numerical | Average discount offered on a product |
| 4 | `Average Customer Rating` | Numerical | Average rating provided by customers |
| 5 | `Product Price` | Numerical | Price of the product ($) |
| 6 | `Return Rate` | Numerical | Average rate of return after delivery |
| 7 | `Length of Product Description` | Numerical | Number of words in the product description |
| 8 | `Region` | Categorical | Region of sale — North, South, East, or West |
| 9 | `Popularity` | Categorical | Product popularity level (Very Low → Very High) |
| 10 | `Sales` | Numerical | **Target variable** — Sales amount ($) |

## 🔍 Analysis Workflow

### 1. Data Overview
- Inspected shape, data types, statistical summary
- Confirmed **no missing values** and **no duplicate records**
- 8 numerical + 2 categorical features

### 2. Exploratory Data Analysis (EDA)
- **Univariate**: Histograms & box plots for distributions and outlier detection
- **Bivariate**: Pair plots, heatmaps, and grouped box plots
- **Key findings**:
  - Sales positively correlated with Advertising Expenditure & Campaign Engagement Score
  - Outliers present across all numerical attributes
  - Sales are uniform across regions; lower for unpopular products

### 3. Model Building
Three linear regression models were built and compared:

| Model | Independent Variables |
|-------|----------------------|
| **Simple Linear Regression** | Advertising Expenditure |
| **Multiple Linear Regression (3 features)** | Advertising Expenditure, Discount Percentage, Product Price |
| **Multiple Linear Regression (All features)** | All independent variables (with label encoding for Popularity, one-hot encoding for Region) |

### 4. Key Results
- **Advertising Expenditure** is the strongest single predictor of Sales
- Adding Discount Percentage and Product Price improves predictive power
- The **full model with all features** delivers the best performance
- Evaluation metrics include R², RMSE, and MAE on both train and test sets

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3** | Core programming language |
| **Pandas** | Data loading & manipulation |
| **NumPy** | Numerical computations |
| **Matplotlib / Seaborn** | Data visualization |
| **Scikit-learn** | Linear Regression, train-test split, metrics |

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the Notebook
```bash
jupyter notebook "Hands_on_Linear_Regression.ipynb"
```

## 📄 License

This project is for **educational purposes** as part of the Great Learning curriculum.
