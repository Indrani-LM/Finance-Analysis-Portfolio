# ABC Corporation: From Forecast Model to Reporting Dashboard

**Author:** Indrani Lingappen-Moodley

**Focus:** Finance reporting, financial modelling, Power Query and Power BI

This portfolio follows one fictional company, **ABC Corporation**, through three stages of work. A quarterly three-statement forecast is reshaped with Power Query into a reporting dataset, then turned into an interactive Power BI dashboard on sales, margin, costs and stock.

> **Note:** All data is fictional practice data from my Financial Budgeting & Forecasting, Power Query and Power BI coursework. It is not real company data.

![Dashboard overview](03-Power-BI/ABC_Corporation_Report_View_Dashboard.png)

*[Download the dashboard as a PDF](03-Power-BI/ABC_Corporation_Power_BI_Portfolio.pdf)*

---

## The flow at a glance

```mermaid
flowchart LR
    A["Stage 1<br/>Three-statement model<br/>(Excel, formulas)"] --> B["Stage 2<br/>Power Query reshaping<br/>(pseudo trial balance)"]
    B --> C["Stage 2b<br/>PivotTables and SUMIFS statements<br/>(with cash control check)"]
    B --> D["Stage 3<br/>Power BI star-schema model<br/>(measures and dashboard)"]
    C -.-> E["Reconciles to Stage 1 totals"]
    D -.-> E
```

| Stage | What I built | Folder |
|---|---|---|
| 1 | Integrated three-statement model (P&L, Balance Sheet, Cash Flow, Inventory) driven from one assumptions tab | `01-Financial-Budgeting-and-Forecasting/` |
| 2 | Power Query reshaping into a pseudo trial balance (`dbTB`), PivotTable statements, and formula-driven statements with a cash reconciliation | `02-Power-Query/` |
| 3 | Power BI model and dashboard reporting on sales, margin, operating profit and inventory | `03-Power-BI/` |

---

## Stage 1: Three-statement financial model

An integrated model over 12 quarters (3 years). Every statement is linked to a single assumptions tab, so changing an input flows through the P&L, Balance Sheet and Cash Flow.

**The story the model tells:** an early-stage product company that deliberately burns cash in Years 1 and 2 (front-loaded staff, equipment and launch costs) and turns profitable as revenue compounds. It is funded by three equity tranches (R500k, R250k and R100k) with no debt.

**Key assumptions**
- Quarterly volume growth: Product A 10%, Product B 12%, Product C 14%
- Fixed selling prices: A R8,500, B R6,000, C R4,000
- COGS per unit falls each year (for example Product C: R500 to R250 to R100), lifting gross margin from about 85% to 90% to 94%
- Minimum stock buffers: A 40 units, B 50 units, C 55 units
- Salary and G&A escalation of 5% in Year 2 and 6% in Year 3

**Controls:** a Balance Sheet tie-out row confirms Assets = Liabilities + Equity.

---

## Stage 2: Power Query reporting

I treated the finished forecast as a source system and rebuilt it the way a finance team would report from a ledger.

**Power Query steps**
1. Kept the GL code, account name and statement category for every line
2. Unpivoted the quarterly columns (Mar 2023 to Dec 2025) into Date, Year and Value rows
3. Appended the P&L and Balance Sheet queries into one table, `dbTB`, tagged by statement type
4. Merged account-period data to calculate quarter-on-quarter movement
5. Added a year-end balance field so Balance Sheet figures are point-in-time, not summed across quarters

**Two ways of reporting from `dbTB`**
- **PivotTables:** annual P&L and year-end Balance Sheet, with calculated items for Gross Profit, Net Income and Total Assets
- **Formula-driven statements:** `SUMIFS` pulls annual P&L and exact 31 December balances. The cash flow is built from balance-sheet movements using named ranges and `OFFSET`

**Validation**
- Pivot totals agree to the source (for example 2025 revenue R2,907,176.60)
- Total Assets equals Total Liabilities and Equity in every year
- A live control checks that cash-flow closing cash equals Balance Sheet cash, showing OK or REVIEW after every refresh

---

## Stage 3: Power BI dashboard

The same ABC Corporation story, rebuilt as an interactive report on sales performance.

**Data model (star schema)**
- Fact tables: sales, inventory movements, operating expenses
- Dimension tables: date, product, territory (continent and country)

**How I built it**
- **Data creation:** I created the sales transactions by hand from the forecast quantities and tagged each one to a territory, so the model could report by continent and country. The source data is held in a working-papers workbook.
- **Power Query:** I imported a three-year date column and used Power Query's date tools to add the start and end of each quarter, month, year and quarter. I then merged year and quarter into a numeric key (202301) and used a custom column to build the 2023Q1 label shown on the slicer. The quarterly source columns were unpivoted into rows, and the inventory labels were split to extract the product.
- **Star schema from scratch:** I created the keys myself, including a Product|Year `PriceKey` that links each sale to that year's price and cost, and territory keys that link sales to the territory table. I built every relationship by hand.
- **DAX calculated columns:** these split the inventory movements into opening balance, purchases, closing balance and minimum stock, so each can be summed and compared separately.
- **DAX measures:** revenue, COGS, gross margin and prior-quarter margin, operating profit, and stock measures that use the first or last date of the selection.
- **Slicer interactions:** I set these deliberately so company-wide figures aren't filtered where that would mislead.

**The full DAX, with a plain-English note on each measure, is in [`Measures.md`](03-Power-BI/Measures.md).**

**Model view:**

![Model view](03-Power-BI/ABC_Corporation_Model_View_Relationships.png)

**Power Query steps for the date table:**

![Date table in Power Query](03-Power-BI/Power_Query_Date_Table_Applied_Steps.png)

**What the dashboard answers**
- Revenue, total costs and operating profit (EBIT) for the selected quarter
- Gross profit margin against the prior quarter
- Quantity sold over time and by country
- Product revenue by region
- Top product by revenue
- Stock position: closing vs minimum stock, purchases vs units sold, and sell-through

**Slicers:** quarter, region (continent and country) and product, with a message that appears when a selection has no sales.

**Headline results from the model**

| | 2023 | 2024 | 2025 |
|---|---|---|---|
| Revenue | R1.20M | R1.86M | R2.91M |
| Gross margin | about 85% | about 90% | about 94% |
| Operating result | loss of about R590k | loss of about R138k | profit of about R816k |

**Design choices worth knowing**
- Closing stock is a point-in-time balance, so it uses the last date in the selection. Opening stock uses the first, so selecting several quarters never adds balances together.
- The headline cards for revenue, costs and operating profit are company-wide and ignore the product and region slicers. Expenses are not allocated by product or region, so filtering them would give a misleading profit.
- "Total Costs" includes cost of goods sold, and operating profit is gross profit less operating expenses including depreciation.
- The Purchases gauge compares units bought with units sold, to show whether I over-bought.

**Checks I ran**
- Revenue and COGS calculated in Power BI match the source figures for every product and quarter
- Inventory rolls forward correctly (opening plus purchases less sales equals closing) and its sales agree with the sales data
- I tested the slicers in combination, including selections with no sales

---

## Known differences and limitations

- **Rounding:** the Excel model uses fractional units (for example 13.2 units), while the sales transactions I created for Power BI are in whole units. Totals therefore differ slightly. For 2025, revenue is R2,907,177 in Excel and R2,907,500 in Power BI, a difference of about R323 (0.01%). Operating profit differs by about R578 (0.07%).
- Expenses are not split by product or region.
- The working-papers workbook also holds a Revenue table, kept for completeness. The model does not load it, because revenue is calculated from units sold and prices.
- The data covers 2023 to 2025 only and is illustrative.

---

## Repository contents

```
01-Financial-Budgeting-and-Forecasting/
    Indrani_LM_Financial_Analyst_Portfolio_3Statement_Model.xlsx
02-Power-Query/
    Power Query - ABC Corporation PT.xlsx
    Power Query - ABC Corporation Formulaes.xlsx
03-Power-BI/
    ABC_Corporation_Power_BI_Portfolio.pbix
    Company_ABC_Power_BI_WP.xlsx        (source data)
    Measures.md                         (all DAX, explained)
    ABC_Corporation_Report_View_Dashboard.png
    ABC_Corporation_Model_View_Relationships.png
    Power_Query_Date_Table_Applied_Steps.png
    ABC_Corporation_Power_BI_Portfolio.pdf
    ABC_Corporation_Logo.png
```

**Opening the Power BI file:** it needs Power BI Desktop (free, Windows). To refresh the data, repoint the data source to the included working-papers workbook, `Company_ABC_Power_BI_WP.xlsx` (Home → Transform data → Data source settings → Change Source). All six tables read from that one workbook, so a single change updates them all.

*Each workbook also has its own Model Notes tab with the detail behind these summaries.*

© 2027 Indrani Lingappen-Moodley. All rights reserved. Fictional practice data.
