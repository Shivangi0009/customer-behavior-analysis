# customer-behavior-analysis

![Dashboard](dashboard.png)

## About this project
I built this project to understand how customers of a retail company shop: what they buy, who spends more,
and what the business could do with that information.

Customer Behavior Dashboard.

## The question I tried to answer
How can the company use its shopping data to spot trends, engage customers better and improve its marketing and
product decisions?

## Tools I used
Python (Jupyter Notebook, Pandas, SQLAlchemy): cleaning and preparing the data
PostgreSQL: answering business questions with SQL
Power BI: building an interactive dashboard

## What I did
1. Cleaned the data in Python. I filled 37 missing review ratings with the median rating of each category, 
converted column names to snake_case, and added two columns: age_group (age quartiles) and purchase_frequency_days.
I dropped promo_code_used because it matched discount_applied in every row.
2. Analysed it in PostgreSQL. I loaded the cleaned data into a database and wrote queries for 10 business questions.
3. Built a dashboard in Power BI with filters for subscription status, gender, category and shipping type.

## Questions I answered with PostgreSQL
Q1. Revenue from male vs. female customers?

    Male $157,890, Female $75,191
    
Q2. How many discount users still spent at or above the average?

    839 customers
    
Q3. Top 5 products by average review rating?

    Gloves, Sandals, Boots, Hat, Skirt
    
Q4. Average purchase: Standard vs. Express shipping?

    Standard $58.46, Express $60.48
    
Q5. Do subscribers spend more?

    No. $59.49 vs. $59.87 for non-subscribers
    
Q6. Top 5 products by share of purchases with a discount?

    Hat, Sneakers, Coat, Sweater, Pants
    
Q7. New, Returning and Loyal customers?

    New 83, Returning 701, Loyal 3,116
    
Q8. Top 3 products in each category?

    Accessories: Jewelry, Sunglasses, Belt. 
    
    Clothing: Blouse, Pants, Shirt. 
    
    Footwear: Sandals, Shoes, Sneakers. 
    
    Outerwear: Jacket, Coat (only two products)
    
Q9. Are repeat buyers (more than 5 previous purchases) more likely to subscribe?

    Slightly: 27.6% vs. 22.4%
    
Q10.Revenue by age group?

    Young Adult $62,143, Middle-aged $59,197, Adult $55,978, Senior $55,763

## What I found
The data covers 3,900 customers, with total revenue of $233,081, an average purchase of $59.76 and an average
review rating of 3.75.

Only 27% of customers are subscribers.

Clothing brings in the most revenue (45%), followed by Accessories (32%).

Outerwear has the lowest sales and revenue (8%).

Young Adults contribute the most revenue, but the gap between age groups is small.

In this dataset, no female customer has a subscription or a discount.

## What I would suggest to the business
Grow subscriptions. 73% of customers haven't subscribed. Since subscribers don't spend more per purchase,
test whether new offers actually increase spending or repeat orders.

Review who gets offers. Female customers received no discounts, so check whether this is a targeting rule or a data problem.

Keep Clothing and Accessories well stocked, since they drive most of the revenue.

Look into Outerwear. Check whether price, season or product range is holding it back.

Don't focus on only one age group. All four spend at a similar level.

## Files in this repository
CustomerShoppingBehaviour.ipynb: data cleaning and loading into PostgreSQL

customer_shopping_behavior.csv: raw data

Customer_Behavior_queries.sql: SQL queries

Customer_Behavior_Dashboard.pbix: Power BI dashboard

dashboard.png: dashboard screenshot

Customer_Shopping_Behavior_Analysis.pdf: full project report

## What I learned
The harder part was deciding how to treat the data, such as filling missing ratings by category and choosing limits for
customer segments. I now understand better how Python, SQL and Power BI fit together, and how to use CTEs and window 
functions to answer business questions.
