# 📊 E-Commerce Return Rate Reduction Analysis

## 🔍 Project Overview

This project focuses on analyzing and reducing product return rates in an e-commerce platform using **data analytics, machine learning, and visualization tools**.

High return rates negatively impact profitability and customer experience. This project identifies key return drivers and builds predictive models to help businesses minimize unnecessary returns.

---

## 🎯 Objectives

* Identify major reasons for product returns
* Detect high-risk product categories and customer segments
* Build a predictive model to estimate return probability
* Create interactive dashboards for business insights

---

## 📁 Dataset

The dataset contains **30,000+ e-commerce orders**, including:

* Customer demographics (age, gender, location)
* Product details (category, price, quantity)
* Order information (payment method, shipping method)
* Return details (status, reason, days to return)

---

## 🛠️ Tech Stack

* **Python** – Data preprocessing & machine learning
* **SQL (MySQL)** – Data querying & aggregation
* **Power BI** – Dashboard & data visualization
* **Pandas & Scikit-learn** – Data analysis & modeling

---

## ⚙️ Project Workflow

### 1️⃣ Data Cleaning & Preprocessing

* Handled missing values (Days_to_Return)
* Converted data types
* Encoded categorical variables

### 2️⃣ Exploratory Data Analysis (EDA)

* Top return reasons:

  * Defective
  * Wrong Item
  * Changed Mind
* Analyzed return trends across:

  * Product categories
  * Locations
  * Price & discounts

### 3️⃣ Feature Engineering

* Created:

  * `Return_Probability`
  * `Is_High_Risk`
  * Age groups
* Segmented price and quantity ranges

### 4️⃣ Machine Learning Model

* Used **Logistic Regression**
* Features:

  * Category
  * Price
  * Discount
  * Shipping Method
* Output:

  * Return probability score
  * High-risk product identification

### 5️⃣ SQL Analysis

Example queries:

```sql
SELECT Product_Category,
COUNT(*) AS Total_Orders,
SUM(CASE WHEN Return_Status = 'Returned' THEN 1 ELSE 0 END) AS Returned_Orders
FROM orders_with_risk
GROUP BY Product_Category;
```

### 6️⃣ Power BI Dashboard

📌 Includes 3 pages:

* Return Overview
* Risk Analysis (Price, Discount, Quantity)
* Customer Insights

👉 Dashboard Preview: 

---

## 📊 Key Insights

* **Clothing, Electronics, and Books** have the highest return rates
* Returns are mostly due to **product issues**, not customer remorse
* **Mid-price range ($11–$50)** shows higher return probability
* **Customers aged 50+** return more products
* Discounts increase impulse purchases → higher returns

---

## 📈 Results

* Built a predictive model to estimate return risk
* Identified high-risk products for business action
* Developed interactive dashboards for decision-making

---

## 🚀 Business Impact

This project helps:

* Reduce return rates
* Improve product quality
* Optimize pricing & discount strategies
* Enhance customer targeting

---

## 📂 Project Structure

```
├── data/
│   ├── ecommerce_returns_synthetic_data.csv
│   ├── orders_for_mysql.csv
│   ├── high_risk_products.csv
│
├── notebooks/
│   └── E-commerce Return Rate.ipynb
│
├── sql/
│   └── Ecommerce return rate.sql
│
├── dashboard/
│   └── Ecommerce_returns.pbix
│
├── report/
│   └── ECommerce Report.pdf
│
└── README.md
```

---

## 👤 Author

**Joshua James**
