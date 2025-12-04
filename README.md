# 🧾 Co-Purchase Analysis Dashboard (Corporate Purchases)
A complete Power BI dashboard project based on the **co-purchase.csv** dataset.  
This dashboard uncovers purchasing patterns across corporate buyers, highlights product relationships, and reveals insights about co-purchased items, spending trends, and buyer behavior.

---

## 📂 Project Overview
This project uses Power BI to analyze **corporate co-purchase behavior**, focusing on:

- Which products are frequently purchased together  
- Which buyer groups generate the highest revenue  
- Spending trends across departments  
- Purchase volume distribution  
- High-value customers & product associations  

The dashboard transforms raw CSV data into clear visual insights for business stakeholders, procurement teams, and finance analysts.

---

## 🎯 Objectives of the Project
- Understand **co-purchase patterns** between products  
- Identify **top-performing buyers, products, and combinations**  
- Visualize **revenue contribution** across categories  
- Detect **spending anomalies and opportunities**  
- Provide an interactive reporting tool for business decision-making  

---

## 📊 Dashboard Features
The Power BI dashboard includes:

### **1. KPI Summary**
- Total Purchases  
- Total Revenue  
- Average Purchase Value  
- Number of Unique Buyers  
- Number of Product Combinations  

### **2. Co-Purchase Network Analysis**
- Heatmap or Matrix showing products often bought together  
- Ranking of top co-purchased product pairs  

### **3. Buyer Insights**
- Purchases by Buyer  
- Revenue per Buyer  
- Buyer segmentation (e.g., Department, Region)

### **4. Product Insights**
- Purchases by Product  
- Revenue by Product Category  
- Top 10 most frequently purchased product combinations  

### **5. Spending Trends**
- Monthly/Quarterly spending line chart  
- Revenue trends over time  

### **6. Distribution Charts**
- Purchase Count Distribution  
- Co-Purchase Frequency Distribution  

### **7. Detailed Table View**
A fully filterable table including:
- Buyer  
- Product  
- Co-purchase group  
- Quantity  
- Revenue  
- Date of purchase  

---

## 🧰 Tools & Technologies Used
- **Power BI Desktop**  
- **Power Query (M Language)** for data cleaning  
- **DAX (Basic Aggregations Only)**  
- **CSV Dataset: co-purchase.csv**  
- **GitHub** for project versioning  

---

## 📁 Dataset Description (co-purchase.csv)
The dataset includes columns such as:

| Column Name | Description |
|-------------|-------------|
| Buyer | Corporate customer making the purchase |
| Product | Item purchased |
| Co_Purchase_Group | Items purchased together in same session/order |
| Quantity | Number of units purchased |
| Revenue | Total value of purchase |
| Date | Purchase date |
| Category | Product category (optional / if included) |

*(Your dataset may include slightly different column names — adjust accordingly.)*

---

## 🔧 Data Cleaning & Transformation Steps
Performed in **Power Query**:

1. Imported `co-purchase.csv`  
2. Verified and corrected data types  
3. Trimmed and cleaned text fields  
4. Removed duplicates  
5. Extracted product combinations  
6. Created additional fields (if needed):
   - Year, Month  
   - Total Purchase Value  
   - Purchase Count  

---

## 🎨 Dashboard Design Approach
- Followed a **16:9 widescreen layout** for professional look  
- Dark theme for contrast and readability  
- KPI section at top for instant overview  
- Middle section: main analytical charts  
- Bottom section: table + detailed insights  
- Color palette consistent across visuals  

---

## 🚀 How to Run the Project
1. Download the `.pbix` file from this repository  
2. Open **Power BI Desktop**  
3. Make sure `co-purchase.csv` is in the same folder as referenced  
4. The dashboard loads automatically  
5. Use slicers to filter:
   - Buyer  
   - Product  
   - Category  
   - Date  

---

## 📌 Use Cases
This dashboard can be used for:

- Corporate Purchase Optimization  
- Recommendation Systems (Product Bundling)  
- Finance & Procurement Insights  
- Inventory Forecasting  
- Customer Segmentation  

---

## 🖼 Screenshots (if you want to add later)
