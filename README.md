# 📊 Mastering EDA Project

## 🚀 Project Overview
This project demonstrates a complete Exploratory Data Analysis (EDA) workflow using Python. The objective is to simulate a real-world business dataset, perform data cleaning and preprocessing, validate data quality, transform raw information into meaningful metrics, and generate actionable business insights through statistical analysis and visualizations.

The project follows an end-to-end data analytics pipeline commonly used by Data Analysts and Business Analysts.

---

## 🎯 Project Objectives

- Generate realistic customer and transaction datasets
- Identify and handle missing values
- Detect and remove duplicate records
- Standardize inconsistent categorical data
- Validate data integrity using assertions
- Perform feature engineering and data transformation
- Create business-focused KPIs
- Conduct Exploratory Data Analysis (EDA)
- Build insightful visualizations for decision-making

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

---

## 📂 Project Workflow

### 1️⃣ Data Generation
Created two synthetic datasets:

#### Customers Dataset
- Customer ID
- Age
- Gender
- Region
- Account Status
- Support Tickets Raised

#### Transactions Dataset
- Transaction ID
- Customer ID
- Product Category
- Units Sold
- Unit Price
- Discount Applied
- Payment Method
- Transaction Date

---

### 2️⃣ Data Cleaning

Performed multiple data quality operations:

✔ Removed duplicate customer records

✔ Standardized gender values

✔ Standardized product category labels

✔ Converted transaction dates to datetime format

✔ Fixed inconsistent data entries

✔ Treated missing values using business-driven assumptions

---

### 3️⃣ Missing Value Treatment

Applied suitable imputation techniques:

| Column | Method |
|----------|---------|
| Age | Median Imputation |
| Support Tickets | Filled with 0 |
| Unit Price | Category Median |

---

### 4️⃣ Outlier Handling

- Identified outliers using IQR Method
- Corrected negative sales values
- Applied business logic to maintain data consistency

---

### 5️⃣ Data Validation

Implemented validation checks:

```python
assert customers_df['CustomerID'].is_unique
assert transactions_df['Units_Sold'].ge(0).all()
```

Ensured:
- No duplicate primary keys
- No negative sales quantities
- No remaining missing values

---

### 6️⃣ Feature Engineering

Created new business metrics:

#### Gross Revenue

```python
Gross Revenue = Units Sold × Unit Price
```

#### Net Revenue

```python
Net Revenue = Gross Revenue × (1 - Discount Applied)
```

#### Purchase Tiers

- Low Volume Buyer
- Medium Volume Buyer
- Bulk Buyer

---

### 7️⃣ Data Integration

Merged customer and transaction datasets to create a unified analytical dataset:

```python
master_df
```

This serves as the central dataset for all analyses.

---

## 📈 Exploratory Data Analysis

### Regional Performance Analysis

Measured:

- Total Net Revenue
- Average Units Sold
- Average Discount
- Transaction Count

---

### Customer Segmentation

Classified customers into:

- Low Volume Buyers
- Medium Volume Buyers
- Bulk Buyers

---

### Correlation Analysis

Examined relationships between:

- Units Sold
- Unit Price
- Discount Applied
- Revenue
- Age
- Support Tickets

---

### Revenue Pivot Analysis

Analyzed revenue generation by:

- Product Category
- Purchase Tier

---

### Operational Analysis

Studied:

- Support Ticket Trends
- Revenue Risk
- Customer Account Status

---

## 📊 Visualizations Included

### Revenue by Region
Horizontal Bar Chart

### Transaction Volume Distribution
Histogram + Boxplot

### Discount vs Units Sold
Scatter Plot

### Correlation Matrix
Heatmap

### Category Revenue Dashboard
Interactive Plotly Bar Chart

---

## 🔑 Key Insights

- Identified top-performing regions based on revenue.
- Measured the impact of discounts on sales volume.
- Segmented customers according to purchasing behavior.
- Evaluated operational risks using support ticket patterns.
- Discovered relationships between business performance metrics.

---

## 📷 Sample Dashboard Outputs

- Revenue Analysis Dashboard
- Customer Segmentation Analysis
- Correlation Heatmap
- Interactive Revenue Breakdown

---

## 🎓 Learning Outcomes

Through this project, I gained hands-on experience in:

- Data Cleaning
- Data Validation
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Business Intelligence Reporting
- Data Visualization
- Analytical Storytelling

---

## 👨‍💻 Author

**Yogesh Kumar Mishra**

Aspiring Data Analyst skilled in:

- Excel
- SQL
- Power BI
- Python
- Data Analytics
- Business Intelligence

---

⭐ If you found this project useful, consider giving it a star.
