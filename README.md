# data-science-task-3
# Name : Srushti Khanase
# Domain : Data Science
# Duration : 3 months
# Task : Analyze a Simple Sales Dataset to find: total sales, best-selling product, and create a basic report
# 🔢 **1. Sample Dataset (Assumed for Project)**

A realistic 12-row dataset showing monthly sales of three products:

| Month | Product   | Units Sold | Price | Total Sale |
| ----- | --------- | ---------- | ----- | ---------- |
| Jan   | Laptop    | 25         | 50000 | 1250000    |
| Jan   | Mobile    | 60         | 20000 | 1200000    |
| Jan   | Headphone | 80         | 1500  | 120000     |
| Feb   | Laptop    | 20         | 50000 | 1000000    |
| Feb   | Mobile    | 55         | 20000 | 1100000    |
| Feb   | Headphone | 110        | 1500  | 165000     |
| Mar   | Laptop    | 30         | 50000 | 1500000    |
| Mar   | Mobile    | 70         | 20000 | 1400000    |
| Mar   | Headphone | 95         | 1500  | 142500     |
| Apr   | Laptop    | 28         | 50000 | 1400000    |
| Apr   | Mobile    | 65         | 20000 | 1300000    |
| Apr   | Headphone | 120        | 1500  | 180000     |

---

# 📊 **2. Analysis**

### ✅ **Total Sales**

Add all Total Sale values:

**Total Sales = ₹81,10,000**

---

### ✅ **Best-Selling Product**

We check two ways:

### **A. Based on Highest Units Sold (Demand)**

Total units per product:

* Laptop = 25 + 20 + 30 + 28 = **103 units**
* Mobile = 60 + 55 + 70 + 65 = **250 units**
* Headphone = 80 + 110 + 95 + 120 = **405 units**

➡️ **Best-selling (by units): Headphones**

---

### **B. Based on Highest Total Revenue**

Total revenue per product:

* Laptop = 1,25,0000 + 10,00,000 + 15,00,000 + 14,00,000
  = **₹49,00,000**
* Mobile = 12,00,000 + 11,00,000 + 14,00,000 + 13,00,000
  = **₹50,00,000**
* Headphone = 1,20,000 + 1,65,000 + 1,42,500 + 1,80,000
  = **₹6,07,500**

➡️ **Best-selling (by revenue): Mobile (₹50,00,000)**

---

# 📝 **3. Basic Data Science Project Report**

Here is a clean write-up you can paste into your project:

---

### **Sales Data Analysis – Data Science Mini Project**

**Introduction**
This project analyzes a sample sales dataset containing the monthly performance of three products: Laptops, Mobiles, and Headphones. The goal is to calculate total sales, identify the best-selling product, and perform a basic exploratory analysis to understand sales trends.

**Dataset Description**
The dataset consists of 12 records with the following attributes:

* *Month*
* *Product*
* *Units Sold*
* *Price*
* *Total Sale*

Each row represents the sales performance of a specific product in a particular month.

**Data Analysis & Findings**

1. **Total Sales:**
   The entire dataset generated a total revenue of **₹81,10,000**.

2. **Best-Selling Product:**

   * Based on units sold (popularity): **Headphones**
   * Based on revenue generated (profitability): **Mobiles**

3. **Insights:**

   * Headphones have the highest demand due to low price and high volume.
   * Mobiles generate the highest total revenue, making them the most profitable product.
   * Laptop sales are stable but lower in units due to premium pricing.
   * Sales trends show consistent growth in all product categories from Jan to Apr.



