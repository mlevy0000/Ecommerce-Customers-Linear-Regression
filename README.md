# Ecommerce-Customers-Linear-Regression
Analyzing 500 e-commerce customers using Python for exploratory data analysis &amp; to create a linear regression model to predict yearly spending and evaluate the relationship between mobile app usage, website engagement, membership duration, and customer spending.
# E-Commerce Customer Spending Analysis

## Project Overview

This project analyzes 500 e-commerce customers using Python and
multiple linear regression to predict yearly customer spending
and identify factors associated with purchasing behavior.

The primary business objective is to determine whether the company
should prioritize mobile app development, website improvements,
or customer retention initiatives.

## Business Questions

- Which factors have the strongest relationship with yearly spending?
- Should the company prioritize mobile app or website development?
- How accurately can customer spending be predicted?

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

The dataset contains 500 observations and 8 variables.

| Feature | Description |
|---|---|
| Avg. Session Length | Average duration of in-store consultation sessions 
| Time on App | Average time spent on the mobile app in minutes |
| Time on Website | Average time spent on the website in minutes |
| Length of Membership | Customer membership duration in years |
| Yearly Amount Spent | Annual customer spending in dollars (target) |
| Email | | Email address of the customers |
| Address | Street address of the customer |
| Avatar | The colors associated with customers' profiles 

## Exploratory Data Analysis

- Examined descriptive statistics and data types.
- Checked for missing values and duplicate records.
- Analyzed relationships using scatterplots and pairplots.
- Created a correlation heatmap to identify relationships.
- Examined the distribution of numerical variables.

## Correlation Analysis

| Feature | Correlation with Yearly Spending |
|---|---:|
| Length of Membership | 0.81 |
| Time on App | 0.50 |
| Avg. Session Length | 0.36 |
| Time on Website | -0.003 |

Membership duration demonstrated the strongest positive correlation
with yearly customer spending, followed by mobile app engagement.

## Model Development

A multiple linear regression model was developed using four
numerical features to predict yearly customer spending.

- Training data: 70% (350 customers)
- Testing data: 30% (150 customers)
- Random state: 101
- Algorithm: Multiple Linear Regression

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | $7.23 |
| Mean Squared Error (MSE) | 79.81 |
| Root Mean Squared Error (RMSE) | $8.93 |

The model predicted yearly customer spending with an average
absolute error of $7.23, compared with average annual customer
spending of $499.31 across the dataset.

Residual analysis indicated an approximately normal distribution
centered near zero.

## Regression Coefficients

| Feature | Coefficient |
|---|---:|
| Avg. Session Length | 25.98 |
| Time on App | 38.59 |
| Time on Website | 0.19 |
| Length of Membership | 61.28 |

## Key Findings

Holding all other independent variables constant:

- Each additional minute of average mobile app usage is associated
  with $38.59 more in yearly spending.
- Each additional minute of average website usage is associated
  with $0.19 more in yearly spending.
- Each additional year of membership is associated with $61.28
  more in yearly spending.
- Each additional minute of average consultation time is associated
  with $25.98 more in yearly spending.

## Business Recommendations

- Prioritize testing mobile app improvements to increase engagement.
- Develop customer retention and loyalty initiatives.
- Investigate opportunities to improve website conversion rates.
- Conduct A/B testing to evaluate the financial impact of proposed
  improvements before allocating additional resources.

## Limitations

The dataset was provided for educational purposes.
The regression model identifies statistical associations and
does not establish causation or guarantee future business outcomes.


## Acknowledgments

This project was completed as part of the Python for Data Science
and Machine Learning Bootcamp by Jose Portilla on Udemy.

## Author

Matthew Levy
