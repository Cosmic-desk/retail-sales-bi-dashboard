# Retail Sales & Performance Dashboard — Power BI

An end-to-end Power BI project built on a multi-table retail dataset (orders, products, customers, stores, and returns spanning **1997–1998**). The project covers the full BI workflow — from raw data engineering to dynamic semantic modeling and a finalized six-page analytical report.

> 📁 **Repository Dataset:** The raw transaction and lookup files used to construct this model are included directly in this repository as `Mavin+Market+CSV+Files+1.zip`.

---

## What this project demonstrates

This wasn't just "connect and chart." The dashboard sits on top of real data preparation work:

- **Data cleaning & transformation in Power Query (M):** Handled inconsistent/missing values, fixed data types, removed duplicates, and standardized fields across multiple source tables before loading.
- **Data modeling:** Built relationships across orders, products, customers, stores, and returns tables into an optimized schema supporting seamless cross-filtering between every visual on every page.
- **Advanced Power Query features:**
  - **Merge Queries** to combine customer, product, and store dimension attributes with the core transactional tables.
  - **Group By** to pre-aggregate transactional data (e.g., quantities/sales rolled up by customer, product, region) where necessary to optimize engine performance.
- **DAX measures and calculated columns** to power every KPI and chart in the report, including:
  - Gross Sales, Net Sales, Sales Returns, Total Profit, Sales % Contribution
  - Churn Rate / Retention Rate, MoM Sales Growth %, Return Rate %
  - Top-N product/customer rankings and high-margin vs. slow-moving product segmentation
- **Report design:** Consistent dark corporate styling, a custom button-based navigation bar (Ctrl+Click page navigation), and six purpose-built pages instead of one cluttered canvas.

---

## 📁 Repository & Dataset Structure

This repository contains both the presentation layers and the underlying data pipelines:
1. `Mavin+market Datacleaning and Dashboard.pbix` — The complete Power BI Desktop file containing the data model, DAX measures, and interactive visuals.
2. `Mavin+Market+CSV+Files+1.zip` — The compressed raw source Maven Market dataset containing multi-table transactional schemas including:
   - **Fact Tables:** Historical transactional tables tracking sales purchases, order fulfillment lines, and customer inventory returns.
   - **Dimension Tables:** Context lookup tables containing granular properties for Customers (demographics), Products (SKUs, categories), Stores (locations, regions), and a dedicated Calendar matrix.

---

## Report Pages

| Page | Purpose |
|---|---|
| **Sales Analysis** | Gross sales & quantity trends by customer, geography (map), and top-selling products |
| **Orders Overview** | Order size trends over time with **forecasting**, sales region performance, and fulfillment status breakdown |
| **Return Analysis** | Return rate by membership tier, returned products, and geographic distribution of returns |
| **Customer Insights** | Churn/retention rate, customer segmentation by education & occupation, high-value customer contribution |
| **Stores Performance** | Store-level return rate, MoM sales growth, revenue by store type and city |
| **Product Analysis** | High-margin vs. slow-moving product quadrant analysis, sales share by product, profit by region |

---

## Key Interactive Features (with screenshots)

### 1. Sales Analysis
Overview of sales and quantity trends, with cross-filtering between a scatter plot, a geographic map, and top-product charts.

<img width="1367" height="772" alt="Sales Analysis overview" src="https://github.com/user-attachments/assets/00855e29-c98f-48ad-9170-36cbc23f4e15" />

**Scatter tooltip** — hovering a customer point surfaces exact Gross Sales and Total Quantity for that customer.
<img width="1351" height="758" alt="sales analysis scatter tooltip" src="https://github.com/user-attachments/assets/3fb9b37d-7448-4732-8f81-f750b376579d" />

**Map tooltip** — hovering a city bubble shows city-level gross sales.

<img width="1352" height="752" alt="sales analysis map tooltip" src="https://github.com/user-attachments/assets/7b433e75-f793-4bff-9321-0db1ab298bc5" />

---

### 2. Orders Overview
Order volume and revenue trends by year/quarter/month, regional order distribution, and fulfillment status.

<img width="1350" height="767" alt="Orders Overview" src="https://github.com/user-attachments/assets/4df3925a-5e3a-40b9-92c3-0f67e11bec26" />

**Built-in forecasting with confidence interval** — Power BI's forecast feature projects future order volume with upper/lower bounds, plus drill-up/drill-down support.

<img width="1357" height="751" alt="order analysis forecast" src="https://github.com/user-attachments/assets/dcd164c4-52af-4ea6-a805-bfad91ff78ef" />

**Interactive Zoom Sliders** — Users can modify focus elements along chart axes dynamically to evaluate specific date ranges or transactional clusters.
<img width="1351" height="761" alt="orders zoom slicers" src="https://github.com/user-attachments/assets/923e1d4c-6bac-4e0e-9e0d-0d760ace1a57" />

---

### 3. Return Analysis
Return rate by membership tier, returned product breakdown, and geographic spread of returns.

<img width="1355" height="762" alt="Return Analysis Overview" src="https://github.com/user-attachments/assets/2131826c-da3f-437e-bcee-6476578dfe91" />

**Scatter tooltip** — drilling into an individual customer's returned sales volume and quantity details.

<img width="1352" height="766" alt="Return Analysis Scatter tooltip" src="https://github.com/user-attachments/assets/5001831c-5d72-4166-8117-1d535b882670" />

---

### 4. Customer Insights
Churn rate, retention rate, and customer segmentation, with a **hierarchical slicer** (education → occupation).

<img width="1360" height="757" alt="Customers Insights Overview" src="https://github.com/user-attachments/assets/f5547e33-7b61-4c48-b4a4-81ca3b1eef8c" />

**Filtered view & Hierarchical Slicer** — selecting a specific parent-child education level and occupation subset instantly re-calculates every KPI and chart on the page (churn rate, top customers, regional churn, etc.).

<img width="1356" height="751" alt="Customers Insights Filtered" src="https://github.com/user-attachments/assets/5f3a0c94-0df0-432d-a05a-922ddde77f68" />

---

### 5. Stores Performance
Store-level return rates, month-over-month sales growth, and revenue by store type/city.

<img width="1355" height="765" alt="Stores Analysis" src="https://github.com/user-attachments/assets/51051d68-dce9-4078-93b6-fd33b04d7ca3" />

---

### 6. Product Analysis
Top products by sales share, high-margin vs. slow-moving product comparison, and a profit-vs-volume quadrant analysis.

<img width="1348" height="756" alt="Product Analysis Overview" src="https://github.com/user-attachments/assets/6f9ff781-1efd-40a7-9e7e-baa7360f9bc0" />

**Quadrant tooltip** — hovering a product in the High Margin / High Volume quadrant reveals its exact quantity and profit.

<img width="1356" height="760" alt="Quadrant Tooltip" src="https://github.com/user-attachments/assets/dd8ce863-3370-4c4e-98c6-cd8fc1c0ece9" />

**Dynamic SKU Slicers** — filtering down to a single product name (e.g., "Atomic Mints") isolates its exact location on performance charts.

<img width="1367" height="776" alt="Product Filters" src="https://github.com/user-attachments/assets/0445cb7a-9864-4dbb-81a8-e3c4e92e1584" />

**Temporal Context Selection** — selecting specific calendar periods dynamically recalculates inventory totals and quadrant splits.

<img width="1348" height="760" alt="Product Slicer Matrix" src="https://github.com/user-attachments/assets/d1f17833-457b-40e8-9e3a-16b9a91c4401" />

---

## Tools & Techniques Used

- **Power BI Desktop** — report build and visualization
- **Power Query Editor (M)** — data cleaning, transformation, Merge Queries, Group By
- **Data Modeling** — relationships across fact/dimension tables, multi-relationship configurations (Many-to-Many / Many-to-One)
- **DAX** — measures, calculated columns, time intelligence, ratio/percentage KPIs
- **Power BI native visuals** — scatter plots, quadrant matrices, maps, treemaps, donut charts, forecasting, navigation buttons

---

## How to Use

1. Clone or download this repository to your local machine.
2. Open the `Mavin+market Datacleaning and Dashboard.pbix` file in Power BI Desktop.
3. *Optional:* If you wish to inspect or re-route the data load, the raw data files are fully provided within the repository directory.
4. Use the navigation bar at the top of each page (Ctrl + Click on a page name) to move between report pages.

---

## Author

Avani Sharma
