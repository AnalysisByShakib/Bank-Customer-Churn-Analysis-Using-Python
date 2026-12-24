# Bank Customer Churn Analysis Using Python
This project focuses on analyzing bank customer churn to identify key factors influencing customer attrition. Using Python, Pandas, NumPy, Matplotlib, and Seaborn, Exploratory Data Analysis (EDA) is performed to understand customer demographics, financial behavior, banking relationships, and churn patterns.

# Business Question
The Bank want to know what factor influence customer churn in the bank and how can the bank identify the customers who are more likely to leave in order to improve customer retention.

# Business Objective
The primary objective of this project is to analyze customer churn patters and identify the key factors influencing customer churn in the bank by performing exploratory data analysis (EDA) using python to improve customer retention and reduce churn.

## 🛠️ Tools & Technologies
- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Data Manipulation & Analysis:** NumPy, Pandas
- **Data Visualization:** Matplotlib, Seaborn
  
## Data Source 
The Bank_Churn_Messy excel dataset used in the exploratory data analysis contains two tables:
1. Customer_Info = 10001 rows & 8 columns:
CustomerId,	Surname,	CreditScore,	Geography,	Gender,	Age,	Tenure,	EstimatedSalary

2. Account_Info = 10002 & 7 columns:
 CustomerId,	Balance,	NumOfProducts,	HasCrCard,	Tenure,	IsActiveMember,	Exited

The dataset used in this project was sourced from Maven Analytics and is used for educational and portfolio purposes. It contains bank churn information, which was analyzed using Python to identify customers who are more likely to leave the bank in order to improve customer retention.

## 🧹 Data Cleaning & Preprocessing
- Dropped unnecessary columns.
- Removed the € symbol from relevant values.
- Replaced values in the (IsActiveMember) column.
- Replaced values in the (Geography) column.
- Changed data types to ensure data consistency.
- Mapped values in HasCrCard
- Dropped NaN values.
- Checked for missing and duplicate records.

 ## Data Quality Result
- No duplicate rows were found in the dataset.
- Identified 10 missing (NaN) values during data quality checks.

## Exploratory Data Analysis
The project investigate the following questions:
- What is churn rate?
- What is retention rate?
- What is the average credit score?
- What is average tenure?
- How many customers are active?
- What is the distribution of customers across different credit score group?
- Which age group has the highest customer churn rate?
- Which geographical location has the highest customer churn rate?
- Does gender influence customer churn?
- Does customer age influence the probability of leaving the bank?
- Does credit score influence the customer churn?
- Does customer with higher bank balance have a higher probability of leaving the bank?
- Does estimate salary influence customer churn?
- Does customer tenure influence customer churn?
- Does the number of bank products owned by customers affect churn?
- Are inactive customers more likely to leave the bank compare to active customers?
- Are customers withought credit  card more likely to leave the bak?
- what is the correlation between numerical variables.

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
Bank can use these insights and reccommendations to help banks identify high-risk customers, improve customer retention strategies, and reduce customer attrition.
