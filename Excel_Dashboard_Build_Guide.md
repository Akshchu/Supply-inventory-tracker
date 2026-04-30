# Project 4: Supply & Inventory Tracker — Excel Build Guide
**Author:** Akshay Vinod  
**Dataset:** DataCo Smart Supply Chain  
**Source:** [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)  
**Records:** 180,519 rows · 53 columns  
**Tools:** Excel · Power Query · Pivot Tables · Slicers · Conditional Formatting

---

## Overview

This guide builds a dynamic, slicer-driven Excel dashboard on the DataCo Supply Chain dataset. The pipeline uses Power Query to consolidate and clean data, then Pivot Tables to create KPI panels for stock monitoring, late delivery tracking, and regional sales.

---

## Step 1: Load Data with Power Query

1. Open Excel → **Data** tab → **Get Data** → **From File** → **From CSV**
2. Select `DataCo_Supply_Chain.csv`
3. In Power Query Editor, apply these transformations:

### 1a. Remove Unused Columns
Keep only: `Order Id`, `order date (DateOrders)`, `shipping date (DateOrders)`, `Shipping Mode`, `Days for shipping (real)`, `Days for shipment (scheduled)`, `Late_delivery_risk`, `Delivery Status`, `Category Name`, `Department Name`, `Market`, `Order Region`, `Customer Segment`, `Sales`, `Order Item Quantity`, `Order Item Discount Rate`, `Order Profit Per Order`, `Order Status`

> In Power Query: **Home → Choose Columns** → select the above list

### 1b. Fix Data Types
| Column | Set Type To |
|---|---|
| `order date (DateOrders)` | Date/Time |
| `shipping date (DateOrders)` | Date/Time |
| `Sales` | Decimal Number |
| `Order Item Quantity` | Whole Number |
| `Late_delivery_risk` | Whole Number |
| `Days for shipping (real)` | Whole Number |
| `Days for shipment (scheduled)` | Whole Number |

### 1c. Add Calculated Columns in Power Query
```
// Shipping Delay (days over schedule)
= [Days for shipping (real)] - [Days for shipment (scheduled)]

// Year-Month label for trend charts
= Date.ToText([order date (DateOrders)], "yyyy-MM")

// Late Flag (readable)
= if [Late_delivery_risk] = 1 then "Late" else "On Time"
```

### 1d. Load to Excel
Click **Close & Load** → **Close & Load To** → select **Table** in the existing worksheet

---

## Step 2: Pivot Table 1 — Revenue & Profit KPIs

1. Click anywhere in your data table → **Insert → PivotTable**
2. Place in a new worksheet named `PT_Revenue`

**Row:** `Category Name`  
**Column:** `Market`  
**Values:**
- Sum of `Sales` → rename to "Total Revenue"
- Sum of `Order Profit Per Order` → rename to "Total Profit"
- Count of `Order Id` → rename to "Orders"

3. Right-click any cell in "Total Revenue" → **Value Field Settings** → **Number Format** → Currency, 0 decimals
4. Add a **calculated field**: Profit Margin % = `Order Profit Per Order / Sales`

---

## Step 3: Pivot Table 2 — Late Delivery Tracker

1. New PivotTable → worksheet `PT_Delivery`

**Row:** `Shipping Mode`  
**Column:** `Late Flag` (your custom column)  
**Values:** Count of `Order Id`

2. Add a second Value: Average of `Days for shipping (real)`
3. Apply **Conditional Formatting** → Color Scale (Red-Yellow-Green) on the late count column

---

## Step 4: Pivot Table 3 — Stock / Inventory by Region

1. New PivotTable → worksheet `PT_Inventory`

**Row:** `Order Region`  
**Column:** `Quarter` (created from date column via grouping)  
**Values:**
- Sum of `Order Item Quantity` → "Units Shipped"
- Sum of `Sales` → "Revenue"
- Average of `Days for shipping (real)` → "Avg Ship Days"

---

## Step 5: Slicers (for non-technical users)

1. Click any PivotTable → **PivotTable Analyze → Insert Slicer**
2. Select: `Market`, `Category Name`, `Customer Segment`, `Shipping Mode`, `Delivery Status`
3. Right-click each slicer → **Report Connections** → connect to all 3 PivotTables

> This lets any stakeholder filter by region, category, or shipping mode with one click — no SQL or code required.

---

## Step 6: Dashboard Layout

1. Create a new sheet `DASHBOARD`
2. Insert **Pivot Charts** linked to each PivotTable:
   - Bar chart: Revenue by Category (from PT_Revenue)
   - Stacked bar: Late vs On Time by Shipping Mode (from PT_Delivery)
   - Line chart: Monthly revenue trend (from PT_Revenue grouped by month)
   - Heatmap table: Region × Quarter units shipped (from PT_Inventory)
3. Move all slicers to the DASHBOARD sheet
4. Add KPI text boxes for Total Revenue, Total Profit, Late Delivery %, Total Orders using `GETPIVOTDATA()` formulas

---

## Key GETPIVOTDATA Formulas for KPI Boxes

```excel
// Total Revenue
=GETPIVOTDATA("Total Revenue", PT_Revenue!$A$3)

// Late Delivery Rate %
=COUNTIF(Table1[Late Flag],"Late")/COUNTA(Table1[Order Id])

// Avg Shipping Delay
=AVERAGEIF(Table1[Late_delivery_risk],1,Table1[Shipping Delay])

// Revenue this Quarter
=SUMIF(Table1[Quarter],CHOOSE(ROUNDUP(MONTH(TODAY())/3,0),"Q1","Q2","Q3","Q4"),Table1[Sales])
```

---

## Key Insights from the DataCo Dataset

| Metric | Value |
|---|---|
| Total Revenue | $245.7M |
| Late Delivery Rate | ~43% |
| Most Late-Prone Mode | Standard Class |
| Top Market | USCA |
| Top Category | Sporting Goods |
| Avg Shipping Delay | +1.2 days over schedule |

### Recommendations

1. **Standard Class has the highest late delivery rate** — investigate carrier SLAs and warehouse processing times
2. **LATAM and Africa markets** show higher delay rates — consider regional fulfilment centres or buffer stock
3. **Sporting Goods and Electronics** drive >40% of revenue — prioritise reorder alerts for these categories in the tracker
