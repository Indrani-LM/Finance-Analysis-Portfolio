# ABC Corporation Power BI: Measures and Calculated Columns

This file documents the DAX behind the dashboard in plain text, so it can be read without opening Power BI Desktop. It reflects the final version of the model.

**Model:** a star schema with three fact tables (`Fact_Sales`, `Fact_Inventory_Mvmnt`, `Fact_Expenses`) and three dimension tables (`Date_Tbl`, `Product_Dim`, `Territory_Dim`). All measures live in one `Measures Table`.

---

## 1. Sales and profitability

| Measure | DAX | What it does |
|---|---|---|
| Total Sales Quantity | `SUM ( Fact_Sales[Qtty Sold] )` | Units sold in the current selection |
| Total Revenue | `SUMX ( Fact_Sales, Fact_Sales[Qtty Sold] * RELATED ( Product_Dim[Retail Price] ) )` | Units sold multiplied by that year's retail price |
| Total COGS | `SUMX ( Fact_Sales, Fact_Sales[Qtty Sold] * RELATED ( Product_Dim[Unit Cost] ) )` | Units sold multiplied by that year's unit cost |
| Gross Profit | `[Total Revenue] - [Total COGS]` | Revenue less cost of goods sold |
| Gross Profit Margin | `DIVIDE ( [Gross Profit], [Total Revenue] )` | Gross profit as a share of revenue (blank if revenue is zero) |

Price and cost come from `Product_Dim` through the `PriceKey` (product and year), so each sale uses the correct year's price and unit cost.

## 2. Costs and operating profit

| Measure | DAX | What it does |
|---|---|---|
| Total Expenses | `SUM ( Fact_Expenses[Value] )` | Operating expenses, including depreciation |
| Total Costs | `[Total COGS] + [Total Expenses]` | Cost of goods sold plus operating expenses |
| Operating Profit (EBIT) | `[Gross Profit] - [Total Expenses]` | Gross profit less operating expenses |

Expenses are not allocated to products or regions, so these cards are company-wide and are set to ignore the product and region slicers.

## 3. Time comparison

| Measure | DAX | What it does |
|---|---|---|
| Prior Quarter Gross Profit Margin | `CALCULATE ( [Gross Profit Margin], DATEADD ( Date_Tbl[Date], -1, QUARTER ) )` | Margin one quarter earlier. Blank for the first quarter, so no false comparison appears |

## 4. Inventory

Inventory balances are points in time, not flows, so they are not added up across quarters.

| Measure | DAX | What it does |
|---|---|---|
| Closing Stock | `CALCULATE ( SUM ( Fact_Inventory_Mvmnt[Closing Stock Balance] ), LASTDATE ( Date_Tbl[Date] ) )` | Stock at the end of the last period selected |
| Minimum Stock Required | `CALCULATE ( SUM ( Fact_Inventory_Mvmnt[Minimum Stock Balance Required] ), LASTDATE ( Date_Tbl[Date] ) )` | Minimum stock buffer at the end of the last period selected |
| Opening Stock | `CALCULATE ( SUM ( Fact_Inventory_Mvmnt[Opening Balance] ), FIRSTDATE ( Fact_Inventory_Mvmnt[Date] ) )` | Stock at the start of the first period selected |
| Purchases | `SUM ( Fact_Inventory_Mvmnt[Restock] )` | Units purchased in the period (a flow, so it is summed) |
| Sales Target Measure | `[Purchases] + [Opening Stock]` | Stock available to sell: opening stock plus purchases |

## 5. Gauge helpers

Each gauge's maximum is set from its own values so the needle never sits permanently half-way.

| Measure | DAX | Used by |
|---|---|---|
| Closing Stock Gauge Max | `MAX ( [Closing Stock], [Minimum Stock Required] ) * 1.5` | Closing vs Minimum Stock |
| Purchases Gauge Max | `MAX ( [Purchases], [Total Sales Quantity] ) * 1.5` | Purchases vs Units Sold |
| Sell-Through Gauge Max | `MAX ( [Total Sales Quantity], [Sales Target Measure] ) * 1.15` | Sell-Through |

**How the three gauges are set up**

| Gauge | Value | Target | Maximum |
|---|---|---|---|
| Closing vs Minimum Stock | Closing Stock | Minimum Stock Required | Closing Stock Gauge Max |
| Purchases vs Units Sold | Purchases | Total Sales Quantity | Purchases Gauge Max |
| Sell-Through | Total Sales Quantity | Sales Target Measure | Sell-Through Gauge Max |

The Purchases gauge asks one question: did I buy more than I sold?

## 6. User message

| Measure | DAX | What it does |
|---|---|---|
| No Sales Message | `IF ( ISBLANK ( [Total Sales Quantity] ), "⚠  No sales for this selection", "" )` | Shows a warning only when the chosen region, quarter and product combination has no sales |

---

## Calculated columns

| Table | Column | DAX | Purpose |
|---|---|---|---|
| Fact_Sales | PriceKey | `Fact_Sales[Product] & "\|" & YEAR ( Fact_Sales[Sales Date] )` | Key linking each sale to that year's price and cost |
| Fact_Inventory_Mvmnt | Opening Balance | `IF ( [Measure] = "Opening Balance", [Qtty], 0 )` | Isolates opening stock rows |
| Fact_Inventory_Mvmnt | Restock | `IF ( [Measure] = "Add: Purchases", [Qtty], 0 )` | Isolates purchase rows |
| Fact_Inventory_Mvmnt | Closing Stock Balance | `IF ( [Measure] = "Closing Balance", [Qtty], 0 )` | Isolates closing stock rows |
| Fact_Inventory_Mvmnt | Minimum Stock Balance Required | `IF ( [Measure] = "Min Balance", [Qtty], 0 )` | Isolates minimum-stock rows |
| Fact_Inventory_Mvmnt | Sales Target | `[Restock] + [Opening Balance]` | Stock available to sell, per row |

The inventory source stores every movement (opening, purchases, sales, closing, minimum) as rows in one column. These columns split them apart so each can be summed and compared on its own.

---

## Power Query steps (summary)

| Table | What was done |
|---|---|
| Date_Tbl | Imported a date column covering 2023 to 2025, then used Power Query's date tools to add end of quarter, start of quarter, month, year and quarter. A Q prefix gave Q1 to Q4. Merging year and quarter produced `Year_Q` (202301, numeric), and a custom column combining year and Q1 to Q4 produced `YQ` (2023Q1, shown on the slicer) |
| Fact_Sales, Fact_Expenses, Fact_Inventory_Mvmnt | Quarterly columns unpivoted into Date and Value rows. Inventory labels were split to extract the product, and a `PriceKey` was built from the product and year |
| Product_Dim, Territory_Dim | Loaded from the working-papers workbook, with price, cost and territory details as dimension tables |

## Relationships (all built manually)

- `Date_Tbl[Date]` to the date columns of the sales, inventory and expenses tables
- `Product_Dim[PriceKey]` to the sales and inventory tables
- `Territory_Dim[Territory ID]` to `Fact_Sales[Territory ID]`
