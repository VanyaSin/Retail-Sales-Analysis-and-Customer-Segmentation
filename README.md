Retail Sales Data Analysis & Customer Segmentation

Project Overview
Performed end-to-end sales data analysis on 9K+ retail records, applied
customer segmentation (K-Means) and identified the top 20% customers contributing 48% revenue;
presented findings via an interactive Plotly dashboard.

Business Problem

Retail businesses need to:
1) Identify high-value customers for retention strategies
2) Understand product performance and sales patterns
3) Segment customers for targeted marketing campaigns
4) Optimise the inventory based on sales trends

Technologies Used

Programming
1) Python 3.x
2) Pandas, NumPy (Data manipulation)
3) Scikit-learn (Machine Learning)

Visualization
1) Matplotlib (Static visualisations)
2) Plotly (Interactive dashboards)

Machine Learning
1) K-Means Clustering
2) Elbow Method & Silhouette Analysis

Dataset

1) Source: Kaggle Superstore Sales Dataset
2) Features: Order details, Customer info, Product categories, Sales, Profit

Key Features

A. Data Cleaning & Preprocessing
1) Handled missing values and duplicates
2) Created time-based features (Year, Month, Quarter)
3) Calculated profit margins

B. Exploratory Data Analysis
1) Sales performance across categories and regions
2) Time series analysis of monthly trends
3) Product performance analysis

C. Customer Lifetime Value (CLV) Analysis
1) Pareto Analysis: Top 20% customers=48% revenue
2) Identified high-value customer segments
3) Calculated average order values

D. Customer Segmentation (K-Means Clustering)
1) Tested K=2 to K=10 clusters
2) Selected K=4 using the Elbow Method & Silhouette Analysis
3) Created 4 distinct segments:
  - VIP Customers: High spending, frequent orders
  - Frequent Buyers: Regular purchases
  - Regular Customers: Moderate engagement
  - Discount Seekers: Price-sensitive buyers

E. Interactive Dashboards
1) Plotly-based interactive visualisations

Key Findings

Customer Insights
1) The top 20% of customers contribute 48% of total revenue
2) Identified 4 distinct customer segments with unique behaviours  

Product Performance
1) The top 10 products account for 10.65% of total sales 
2) The technology category has the highest sales 


Regional Analysis
1) The West region leads with the sales  
2) Significant performance variation across regions

Business Recommendations

A. Customer Retention
1) Implement a VIP loyalty program for the top 20% customers
2) Personalised marketing for each segment

B. Inventory Optimisation
1) Stock up on the top 10 products before peak seasons
2) Focus on high-margin categories

