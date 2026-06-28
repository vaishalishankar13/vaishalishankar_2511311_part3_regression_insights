
Business Problem Summary

The objective of this project was to identify the key drivers of monthly_sales for our retail store chain. By understanding how factors like marketing, footfall, and location type influence sales, the business aims to optimize resource allocation, staffing, and inventory management to maximize revenue.


# Task 1: Understand the Dataset

Dependent Variable (Y)-monthly_sales

Possible predictors(independent variable) are:	

marketing_spend	

footfall

avg_discount_pct

staff_count	

inventory_availability_pct	

competitor_distance_km	

customer_rating	

holiday_flag	

region	

store_type	

Numerical Variables-

marketing_spend

footfall

avg_discount_pct

staff_count

inventory_availability_pct

competitor_distance_km

customer_rating

monthly_sales

monthly_profit

Categorical Variables

region

store_type

Variables that may need cleaning or transformation

region and store_type need cleaning steps as they have to be created into dummy variables.

since competitor_distance_km had 6 missing values it was filled with median imputation as there were outliers detected.

since 8 missing values were identified in customer rating, it was filled with mean as ratings are between 1-5 and was found to be approximately symmetric.


Variables not useful for regression

->store_id- It is only an identifier

->month-month is not numeric unless it is purposefully created into month dummies.

->monthly_profit- it should not predict sales because it is another outcome variable

# Model Comparison Summary
We compared three approaches:

Simple Regression (Marketing only): Low explanatory power (R^2 = 0.167).

Simple Regression (Footfall only): High explanatory power (R^2 = 0736).

Multiple Regression : Best performance (R^2 = 0.822).

The below items are included in final_recommendation.md

Final model selected

Business recommendation

Assumptions and limitations
