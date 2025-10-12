# ⚡ Ecommerce Store Sales Analysis

_Analyzing sales performance, product/category trends, customer insights, and payment mode mix using PowerBI and Excel._

---

## 📌 Table of Contents
- [Overview](#overview)
- [Problem Statement & KPIs](#problem-statement--kpis)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [KPIs & Chart Requirements](#kpis--chart-requirements-powerbi)
- [Dashboard](#dashboard)
- [Key Findings](#key-findings)
- [Author & Contact](#author--contact)

---

## 🔎 Overview
This project analyzes sales transactions for an ecommerce business across regions, categories, and customer segments. Excel is used for data preparation, and PowerBI visualizes KPIs and generates an interactive dashboard showing sales, profit, customer behavior, and payment trends.

---

## 🧭 Problem Statement & KPIs
**Objective:** Provide stakeholders a comprehensive view of sales performance, profitability, customer and regional breakdowns, and payment mixes for decision support.

**KPIs required**
1. **Total Sales Amount** — total revenue across all orders.
2. **Total Profit** — overall profit generated.
3. **Total Quantity Sold** — total units sold.
4. **Average Order Value (AOV)** — mean revenue per order.
5. **Top Categories & Sub-Categories** — by sales and profit.
6. **Top Customers** — by purchase amount.
7. **Sales & Profit by State** — regional analysis.
8. **Sales by Payment Mode** — cash/card/UPI mix.

---

## 📂 Dataset
- **Data Folder:** `Data/`
    - `Details.csv`: Contains order details (`Order ID`, `Amount`, `Profit`, `Quantity`, `Category`, `Sub-Category`, `PaymentMode`)
    - `Order_Excel.xlsx`: Contains supplementary order data (`Order ID`, `Order Date`, `CustomerName`, `State`, `City`)

---

## 🛠️ Tools & Technologies
- **PowerBI Desktop** — dashboard building, KPI tiles, interactive visuals (`.pbix`)
- **Excel** — cleaning, preprocessing, pivot tables
- **Git & GitHub** — version control, repository management

---

## 📁 Project Structure
ecommerce-sales-analysis/
│
├── README.md
├── .gitignore
│
├── Data/
│   ├── Details.csv
│   └── Order_Excel.xlsx
│
├── Images/
│   └── Ecommerce_dashboard_image.png
│
├── Ecommerce_Store_Sales_Dashboard.pbix
│
└── docs/
    └── KPI_definitions.md

---

## 📈 KPIs & Chart Requirements (PowerBI)

### 1. Sales Amount, Profit & Quantity Tiles
- **Visualization:** Card Tiles
    - Total Amount, Profit, Quantity, Average Order Value

### 2. Sales Amount by State
- **Visualization:** Bar Chart or Map
    - Axis: State
    - Value: SUM(Amount)

### 3. Sales Amount by CustomerName
- **Visualization:** Bar Chart
    - Axis: CustomerName
    - Value: SUM(Amount)
    - Top customers filter

### 4. Sales Quantity by Category
- **Visualization:** Donut/Pie Chart
    - Values: SUM(Quantity)
    - Legend: Category

### 5. Profit by Sub-Category
- **Visualization:** Horizontal Bar Chart
    - Axis: Sub-Category
    - Value: SUM(Profit)

### 6. Quantity by Payment Mode
- **Visualization:** Donut Chart
    - Values: SUM(Quantity)
    - Legend: PaymentMode

### 7. Monthly Profit Trend
- **Visualization:** Line Chart
    - Axis: Month
    - Values: SUM(Profit)

---

## 🖥️ Dashboard

### Header KPI Tiles
- **Sales Amount:** 438K
- **Profit:** 37K
- **Quantity Sold:** 5,615
- **AOV:** 121K

### Visuals
- **Bar Chart (State):** Sales amounts by top 4 states.
- **Bar Chart (Customer):** Top customer sales.
- **Pie Chart (Category):** Quantity distribution by product category.
- **Donut Chart (Payment Mode):** Proportion of Quantity by payment type (COD, UPI, Debit Card, etc).
- **Bar Chart (Sub-Category):** Sub-category profits.
- **Line Chart (Monthly Profit):** Profit trend across months.

### Filters
- **Quarter Selection:** Qtr 1–4.
- **State Selector:** All states.
- **Customer Selector:** All customers.

---

## 📸 Dashboard Preview
![Ecommerce Dashboard Preview](Images/Ecommerce_dashboard_image.png)

---

## 📊 Key Findings

### Key Statistics
- Total sales: **438K**
- Total profit: **37K**
- Total quantity sold: **5,615**
- Highest average order value: **121K**

### Regional Breakdown
- Top states by sales: **Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi**

### Customer Insights
- Top customers: **Hariom, Madhav, Madan Mohan, Shiva**

### Category Mix
- **Clothing** is the largest category (63% of quantity).
- **Electronics** and **Furniture** follow as major categories.

### Payment Trends
- **COD** is the most popular payment mode (44% of all quantities).
- UPI is second (21%), followed by Debit Card (13%).

### Sub-Category Profit Leaders
- Printers, Bookcases, Saree, Accessories, Tables are most profitable.

### Monthly Profit Trends
- Profit peaks in January, March, November.
- Declines seen in July, August, December.

---

## 🧑‍💻 Author & Contact

**Dev Nandgavkar**  
Data Analyst / Data Visualization Enthusiast  

📧 **Email:** devnandgavkar@gmail.com  

🔗 [GitHub](https://github.com/devnandgavkar) | 🔗 [LinkedIn](https://www.linkedin.com/in/dev-nandgavkar-935432330/)