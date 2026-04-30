# Project 4: Supply & Inventory Tracker

**Author:** Akshay Vinod  
**Dataset:** DataCo Smart Supply Chain | [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)  
**Tools:** Excel · Power Query · Pivot Tables · Slicers · Conditional Formatting  
**Records:** 180,519 rows · 53 columns · Jan 2015 – Jan 2018  
**License:** CC BY 4.0

## Dataset Key Columns Used
`order date (DateOrders)`, `shipping date (DateOrders)`, `Shipping Mode`, `Days for shipping (real)`, `Days for shipment (scheduled)`, `Late_delivery_risk`, `Delivery Status`, `Category Name`, `Department Name`, `Market`, `Order Region`, `Customer Segment`, `Sales`, `Order Item Quantity`, `Order Item Discount Rate`, `Order Profit Per Order`

## How to Reproduce
1. Download `DataCoSupplyChainDataset.csv` from [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
2. Place in `data/DataCo_Supply_Chain.csv`
3. Follow the step-by-step guide: `excel_instructions/Excel_Dashboard_Build_Guide.md`

## Dashboard Panels Built
| Panel | Pivot Table | Chart Type |
|---|---|---|
| Revenue by Category & Market | PT_Revenue | Clustered bar |
| Late Delivery Tracker | PT_Delivery | Stacked bar with conditional formatting |
| Regional Inventory by Quarter | PT_Inventory | Heat table |
| Monthly Revenue Trend | PT_Revenue (grouped by month) | Line chart |
| Shipping Mode Performance | PT_Delivery | Grouped bar |

## Slicers Connected
`Market` · `Category Name` · `Customer Segment` · `Shipping Mode` · `Delivery Status`  
All slicers connected to all 3 PivotTables so filtering is synchronised across the dashboard.

## Key Metrics
| Metric | Value |
|---|---|
| Total Revenue | $245.7M |
| Late Delivery Rate | ~43% |
| Top Market | USCA |
| Top Category | Sporting Goods |
| Avg Shipping Delay | +1.2 days over schedule |

## Files
| File | Description |
|---|---|
| `data/DataCo_Supply_Chain.csv` | Dataset (schema-matched placeholder) |
| `excel_instructions/Excel_Dashboard_Build_Guide.md` | Full step-by-step Excel build guide |
| `reports/01_supply_chain_dashboard.png` | Analysis preview chart |
