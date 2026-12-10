# Retail Store Inventory Forecasting

**An Academic Statistics for Data Science Project | CSE303 | East West University**

## Project Overview

Retail Store Inventory Forecasting is an academic data science project developed as part of the **Statistics for Data Science** course at the **East West University**.

The project explores retail inventory management and demand forecasting using statistical analysis, exploratory data analysis (EDA), and machine learning techniques. It investigates historical retail sales and inventory data to understand the factors influencing product demand, sales patterns, and inventory levels.

The primary objective is to analyse retail data, identify meaningful relationships between business variables, conduct statistical hypothesis testing, and develop predictive models to estimate product sales. By comparing different regression algorithms, the project aims to identify an effective approach for predicting sales demand and supporting data-driven inventory management decisions.

## Project Objectives

- Explore and understand retail sales, inventory, and demand-related data.
- Perform exploratory data analysis (EDA) to identify patterns, trends, and relationships.
- Investigate the effects of pricing, discounts, promotions, weather, seasonality, and regional differences on retail sales.
- Apply statistical methods to test research hypotheses and evaluate relationships between variables.
- Engineer time-based features to capture historical sales patterns and trends.
- Develop and compare multiple machine learning regression models for sales prediction.
- Evaluate model performance using appropriate regression evaluation metrics.

## Dataset Description

The project uses the **Retail Store Inventory Forecasting Dataset**, obtained from Kaggle. The dataset contains 73,100 records covering 731 days of retail operations, with information about five stores and twenty products.

**Dataset Source:** [Retail Store Inventory Forecasting Dataset – Kaggle](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset)

## Methodology and Implementation

The project follows a structured data science workflow:

### 1. Data Collection and Understanding
- Obtained the retail inventory dataset from Kaggle.
- Explored the dataset structure, dimensions, data types, and descriptive statistics.
- Examined the available retail, sales, inventory, and pricing variables.

### 2. Exploratory Data Analysis (EDA)
- Analysed distributions of numerical variables.
- Investigated sales and inventory patterns.
- Explored relationships between inventory levels, demand forecasts, and units sold.
- Used visualisations, including distribution plots, time-series plots, and correlation heatmaps.
- Examined inventory conditions, including stockout and overstock frequencies.

### 3. Feature Engineering and Data Preparation
- Created historical sales lag features (1-day and 7-day lags).
- Calculated 7-day and 14-day rolling average sales.
- Extracted day-of-week and month features to capture temporal patterns.
- Prepared the dataset for predictive modelling and handled missing values generated during feature engineering.

### 4. Machine Learning and Demand Prediction

Developed and compared five regression models to predict the target variable, **Units Sold**.

The models implemented were:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

Model performance was evaluated using:
- Root Mean Squared Error (RMSE)
- R-squared (R²)

The models were also examined using learning curves and cross-validation.

### 5. Statistical Hypothesis Testing

Conducted 15 statistical hypothesis investigations to examine different relationships and patterns in retail data.

The investigations covered:

- Inventory levels and sales relationships.
- Discount and promotional effects on sales.
- Regional differences in demand forecasts.
- Competitor pricing and product pricing.
- Seasonal variations in ordering patterns.
- Weather conditions and sales behaviour.
- Forecast accuracy across product categories.
- Dynamic pricing and revenue.
- Price elasticity and sales volume.
- Weekday and weekend sales differences.
- Sales variability across different stores.

Statistical techniques included:

- Pearson Correlation
- Independent Samples T-Test
- Analysis of Variance (ANOVA)
- Linear Regression
- Kruskal–Wallis Test
- Chi-Square Test
- Spearman Rank Correlation
- Wilcoxon Signed-Rank Test
- Mann–Whitney U Test
- Levene's Test

A significance level of 0.05 was used in the relevant hypothesis tests.

## Model Performance and Results

The five regression models produced the following recorded results:

| Machine Learning Model | RMSE | R² |
|---|---:|---:|
| Linear Regression | 8.641 | 0.994 |
| Decision Tree Regressor | 11.878 | 0.988 |
| Random Forest Regressor | 8.568 | 0.994 |
| Gradient Boosting Regressor | **8.477** | **0.994** |
| XGBoost Regressor | 8.548 | 0.994 |

**Best Performing Model: Gradient Boosting Regressor**

Gradient Boosting achieved the lowest recorded RMSE of 8.477, with an R² score of 0.994, making it the best-performing model among the five models evaluated in the notebook.

The statistical investigations provided an additional perspective on the relationships between retail sales, inventory, pricing, promotions, and other influencing factors.

## Technologies and Libraries

The project was implemented using Python and the following tools and libraries:

- **Python** – Primary programming language.
- **Jupyter Notebook / Google Colab** – Development and analysis environment.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computing.
- **Matplotlib** – Data visualisation.
- **Seaborn** – Statistical data visualisation.
- **Scikit-learn** – Machine learning, preprocessing, and model evaluation.
- **XGBoost** – Gradient boosting-based regression.
- **SciPy** – Statistical hypothesis testing.
- **Statsmodels** – Statistical modelling and regression analysis.
- **KaggleHub** – Dataset retrieval.

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/sanjana514/Retail_Store_Inventory_Forecasting.git
```

2. Navigate to the project directory:

```bash
cd Retail_Store_Inventory_Forecasting
```

3. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost scipy statsmodels kagglehub
```

4. Open the notebooks using Jupyter Notebook or Google Colab.

5. Run the notebooks sequentially, ensuring that the required dataset is available.

**Note:** The main notebook retrieves its dataset through KaggleHub, while the hypothesis-testing notebook uses a separately downloaded preprocessed CSV file. Ensure the relevant dataset access and download steps are configured before running the notebooks.

This project demonstrates the practical application of data science, statistical analysis, hypothesis testing, feature engineering, and machine learning in a retail business context.


*This repository represents an academic project completed.*
