Customer Segmentation Practice Project

Project Overview: 
    - This project simulates a real-world data cleaning and feature engineering workflow. 
    - The starting dataset contains synthetic customer records with common issues like duplicate rows, missing values, and inconsistent formatting 

Stakeholder Objective: 
    - "A marketing team wants to identify high-value customers by country and age group so they can target them with promotions. They need a clean dataset showing customer demographics, average spend, and tenure since joining." 

Dataset: 
    - Rows: 75 sample customer records 
    Columns: 
        - CustomerID
        - Name
        - Age 
        - Gender 
        - Email
        - PurchaseAmount (last recorded purchase)
        - JoinDate
        - Country 
        - SpendCategory - engineered feature: Low, Medium, High
        - Tenure - engineered feature: years since joining 

Data Cleaning: 
    - Dropped duplicate CustomerIds 
    - Handled missing values:
        - dropped rows with missing CustomerID, Email, or PurchaseAmount, Age and Country 
    - Normalized Data:
        - Standardized Country names 
        - Cleaned Gneder Values 
    - Feature Engineering: 
        - SpendCategory: Binned purchase amounts into Low, Medium, High 
        - Tenure: Calculated years since JoinDate

    Example Insights: 
        - Distribution of High/Medium/Low spenders by country 
