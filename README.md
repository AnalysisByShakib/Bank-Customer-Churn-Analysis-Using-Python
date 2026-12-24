# Bank Customer Churn Analysis Using Python
This project focuses on analyzing bank customer churn to identify key factors influencing customer attrition. Using Python, Pandas, NumPy, Matplotlib, and Seaborn, Exploratory Data Analysis (EDA) is performed to understand customer demographics, financial behavior, banking relationships, and churn patterns.

# Business Question
The Bank want to know what factor influence customer churn in the bank and how can the bank identify the customers who are more likely to leave in order to improve customer retention.

## 🛠️ Teck Stack
- 🗄️ **SQL Server** – Data Cleaning, Data Extraction, Data Transformation & Data Analysis.
- 📊 **Power BI** – Data Visualization, Interactive Dashboards & Business Insights.
- 📈 **DAX** – Creating Measures & KPIs.
- 📁 **Microsoft Excel** – Data Inspection & Preliminary Analysis.

## Data Source 
The Amazon delivery csv dataset used in the dashboard contains 43739 rows and 16 columns these columns are:

Order_ID,	Agent_Age,	Agent_Rating,	Store_Latitude,	Store_Longitude,	Drop_Latitude,	Drop_Longitude,	Order_Date,	Order_Time,	Pickup_Time, Weather,	Traffic, Vehicle, Area, Delivery_Time,	Category.

The dataset used in this project was sourced from kaggle and is used for educational and portfolio purposes. It contains Amazon delivery  information, which was analyzed using SQL and visualized through Power BI to evaluate Amazon's delivery performance and generate key business insights.


## Key Features & Insights
📌  KPIs
- Total Order= 43739
- Average Delivery Time = 124.9
- On Time Delivery Percentage = 10.8%
- Delayed Order = 39.01k
- Average Agent Rating = 4.6


## 🔍 Key Insights
- Customer Churn rate is 20.38.
- Customer Retantion rate is 79.62.
- Average CreditScore is 650.55.
- Customers Average Tenure is 5.01.
- Active Customers are 5149.
- Credit score 650-750 has the highest customer count by 3476 whereas 350-450 has the lowest customer count by 185 only.
- Highest and lowest age group heve the lowest customer churn rate while mid age group  36 to 72 have the highest churne rate.
- Germany has the highest customer churn rate at 32.4%, indicating that customers in Germany are more likely to leave the bank compared to customers in France and Spain.
- Female customer has the highest churn rate by gender.
- Customers between 54-72 AgeGroup are significantly more likely to leave the bank.
- lowest creditscore has the highest churn rate and the highest creditscore has the lowest churn rate.
- lowest creditscore is one of the most important reason of customer churn.
- The customers with highest bank balance has the highest probablity of leaving the bank.
- The highest estimatedSalary influencing customer churn.
- Tenure has litle impact on churn because the diffrence here is 0.10.
- Customer with 2 product have the lowest churn rate (7.58) while customers with (3,4) products have the highest churn rate  whereas customrts with only 1 product have a moderately high churn rate (27.73).
- Inactive customers are most likely to leave the bank.
- The Customers with a credit card are slightly more likely to leave the bank compare to customer withought a credit card the diffrence is minimal 1 % means it has almost no imapact weather a customer leaves.


## Business Recommendation
- Bank should do retention campaigns targetting customers from germany, perticularly  54-72 age  and female customers.
- Bank should focus on helping customers adopt a suitable combination of 2 products and investigate why customers with 3 or 4 products have higherchurn rate and try to improve their overall banking experience.
- Bank should encourage inactive customers to use banking service regularly and introduce them digital banking service like e-KYC, online
transections and digital banking benefits.
- Bank should provide suitable credit card offers to eligible customers and financial guidance programs for customers with low credit scores.
- Bank should communicate to high-value customers to understand their expectations and introduce them premium banking services.

## Business Impact
