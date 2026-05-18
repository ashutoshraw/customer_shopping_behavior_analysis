# customer_shopping_behavior_analysis
Customer shopping behavior analysis project using Python, PostgreSQL, Power BI, and Gamma to clean data, run EDA, analyze business questions, and build a recruiter-friendly dashboard and report.

Overview
This project analyzes customer shopping behavior using transactional data to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior. The goal is to support better business decisions through data cleaning, analysis, and visualization.

Dataset

The dataset contains 3,900 rows and 18 columns. It includes customer demographics, purchase details, and shopping behavior fields such as age, gender, location, subscription status, item purchased, category, purchase amount, season, discount applied, review rating, shipping type, and more. The dataset also contains 37 missing values in the Review Rating column.

Tools Used

Python, Pandas, PostgreSQL, SQL, Power BI, and Gamma.

Project Steps
Loaded the dataset in Python using Pandas.
Performed initial exploration with df.info() and describe().
Handled missing values by imputing Review Rating with the median rating of each product category.
Standardized column names to snake case.
Created new features such as age_group and purchase_frequency_days.
Checked data consistency and removed redundant fields where needed.
Loaded the cleaned data into PostgreSQL for SQL-based analysis.
SQL Analysis

The PostgreSQL analysis focused on business questions such as revenue by gender, high-spending discount users, top-rated products, shipping type comparison, subscriber vs. non-subscriber performance, discount-dependent products, customer segmentation, top products per category, repeat buyers, and revenue by age group.

Dashboard

An interactive Power BI dashboard was created to present the insights visually and make the findings easy to understand for business users.

Results

The analysis helped identify important patterns in customer behavior, including top-performing product groups, high-value customer segments, and the relationship between discounts, subscriptions, and repeat purchases. The project also led to recommendations around subscriptions, loyalty programs, discount strategy, product positioning, and targeted marketing.

How to Run
Open the Python notebook or script.
Install required libraries such as Pandas and the PostgreSQL connector.
Load the dataset into Python.
Run the cleaning and feature engineering steps.
Connect to PostgreSQL and load the cleaned data.
Run the SQL queries.
Open the Power BI file to view the dashboard.
Review the PPT created in Gamma for the final presentation.
Conclusion

This project shows the full data analytics workflow, from raw data to cleaned data, SQL analysis, dashboard creation, and business recommendations. It demonstrates practical skills in Python, SQL, Power BI, and data storytelling
