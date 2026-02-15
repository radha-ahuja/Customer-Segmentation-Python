# 📊 Customer Segmentation using RFM Analysis (Python)

---

## 📌 Project Overview

This project focuses on segmenting customers based on their purchasing behavior using **RFM (Recency, Frequency, Monetary) analysis**.

The objective is to identify high-value, regular, at-risk, and low-value customers to support data-driven marketing and retention strategies.

The analysis was conducted using Python for data cleaning, feature engineering, behavioral segmentation, and visualization.

---

## 🛠 Tools & Technologies Used

- 🐍 Python  
- 📦 Pandas  
- 📊 Matplotlib  
- 🎨 Seaborn  

---

## 📂 Dataset

The dataset used is the **Online Retail transactional dataset**, containing customer-level purchase data including:

- InvoiceNo  
- InvoiceDate  
- Quantity  
- UnitPrice  
- CustomerID  
- Country  

The dataset includes over 168,000 cleaned transactions across 2,900+ unique customers.

---

## 🧹 Data Cleaning & Preparation

The following preprocessing steps were performed:

- Removed missing Customer IDs  
- Removed return transactions (negative Quantity)  
- Removed zero-priced products  
- Converted InvoiceDate to datetime format  
- Created `TotalAmount = Quantity × UnitPrice`  
- Defined a snapshot date for Recency calculation  

---

## 🧮 RFM Feature Engineering

RFM metrics were calculated as:

- **Recency** → Days since last purchase  
- **Frequency** → Number of unique invoices  
- **Monetary** → Total spending per customer  

A snapshot date was created using the maximum transaction date to ensure consistent recency calculation.

---

## 🔎 Segmentation Logic

Customers were segmented using percentile-based thresholds:

- 🟢 **High Value**  
  - Recent buyers  
  - Frequent purchasers  
  - High spending  

- 🟡 **Regular**  
  - Moderate recency  
  - Repeat buyers  
  - Medium spending  

- 🔴 **At Risk**  
  - Long inactive  
  - Previously active customers  

- ⚪ **Low Value**  
  - One-time or low spenders  

---

## 📊 Segmentation Results

Customer distribution:

- 🟡 Regular: 1158 customers  
- ⚪ Low Value: 773 customers  
- 🔴 At Risk: 724 customers  
- 🟢 High Value: 276 customers  

The majority of customers fall into the Regular segment, while a significant number are classified as At Risk, highlighting retention opportunities.

---

## 📈 Visualizations

### 🔹 Customer Segment Distribution
Bar chart showing count of customers per segment.

### 🔹 RFM Heatmap
Heatmap comparing average Recency, Frequency, and Monetary values across segments.

Key observation:
High Value customers show low recency, high frequency, and significantly higher monetary contribution.

---

## 💡 Business Insights

- High Value customers contribute disproportionately to total revenue and should be prioritized through loyalty programs.
- At Risk customers present strong re-engagement opportunities.
- Regular customers can be targeted with upsell and cross-sell campaigns.
- Low Value customers require nurturing strategies to increase engagement.

---

## 🚀 Conclusion

This project demonstrates the ability to:

✔ Perform structured data cleaning  
✔ Engineer behavioral features  
✔ Apply customer segmentation logic  
✔ Generate business insights  
✔ Visualize customer behavior effectively  

The analysis provides actionable recommendations for improving customer retention and maximizing revenue.

---

✨ This project highlights strong foundational skills in data analysis, feature engineering, and business-driven analytical thinking.
