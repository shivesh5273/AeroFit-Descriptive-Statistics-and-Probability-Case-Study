# AeroFit Descriptive Statistics and Probability Case Study

## Business Problem
AeroFit wants to understand the characteristics of customers who purchase each treadmill model so that the company can recommend the most suitable treadmill to new customers.

This project analyzes customer data for three treadmill products:
- KP281
- KP481
- KP781

The goal is to identify customer profiles, compare product segments, compute marginal and conditional probabilities, and generate business recommendations.

## Dataset
The dataset contains 180 customer records and 9 columns:

- Product
- Age
- Gender
- Education
- MaritalStatus
- Usage
- Fitness
- Income
- Miles

## Project Workflow
- Data loading and overview
- Data quality check
- Summary statistics
- Non-graphical analysis
- Contingency tables and probability analysis
- Visual analysis
- Missing value and outlier detection
- Business insights
- Recommendations and conclusion

## Key Insights
- KP281 is the most frequently purchased treadmill and serves as the entry-level option.
- KP481 is a mid-level product with a customer profile close to KP281.
- KP781 is the premium treadmill and is purchased by customers with:
  - higher income
  - higher fitness
  - higher usage
  - higher expected weekly miles
- Gender shows a stronger relationship with premium treadmill purchase than marital status.
- Income, usage, fitness, and miles are the strongest differentiators of product choice.

## Business Recommendations
- Position KP281 for beginner and budget-conscious users.
- Position KP481 for regular mid-level users.
- Position KP781 for serious runners and premium customers.
- Use behavior-based recommendation variables such as usage, fitness, miles, and income.
- Avoid relying heavily on marital status in customer targeting.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Files in this Repository
- `sample.ipynb` → complete notebook
- `Aerofit_Descriptive_Statistics_and_Probability.pdf` → exported report
- `aerofit_treadmill.csv` → dataset
- `requirements.txt` → required packages

## Outcome
This case study shows how descriptive statistics, visualization, and probability analysis can be used to create customer profiles and support product recommendation decisions.
