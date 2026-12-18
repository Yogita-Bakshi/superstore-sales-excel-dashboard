# Superstore Sales Dashboard (Excel)

An interactive Excel dashboard analysing four years (2014–2017) of sales for a US office-supplies retailer: **9,994 order lines, $2.3M in sales and $286K in profit**.

![Superstore Sales Dashboard](Sales-Dashboard.png)

## Business questions

1. How have sales and profit changed over time?
2. Which products make money, and which lose money?
3. Do discounts help or hurt profit?
4. Are there seasonal sales patterns?
5. Which regions perform best?

## Key insights

1. **Steady growth:** sales grew every year, from $484K in 2014 to $733K in 2017.
2. **Loss-making products:** Tables and Bookcases lose money. Their average discounts (26% and 21%) are well above the overall average of 15.6%.
3. **Discount threshold:** every discount level above 20% loses money. Capping discounts at 20% would have avoided about $135K in losses.
4. **Seasonality:** sales peak in September, November and December every year, with the highest month in November 2017.
5. **Regional gap:** West is the most profitable region. Central has higher sales than South but keeps the least profit.

## Recommendations

- Cap discounts at 20%, especially on Furniture.
- Review the pricing of Tables and Bookcases, or stop discounting them.
- Increase stock and staffing ahead of September to December.
- Investigate discounting practices in the Central region.

## Tools and skills

| Area | What I used |
|---|---|
| Data cleaning | Power Query: re-imported the CSV with the correct US date format, set data types |
| Data modelling | Excel Tables, structured references |
| Calculated columns | YEAR, TEXT, IFERROR (Order Year, Order Month, Profit Margin, Days to Ship) |
| Analysis | PivotTables, date grouping, sorting, conditional formatting |
| Visualisation | PivotCharts (line, column, bar) |
| Interactivity | Slicers connected to all PivotTables via Report Connections |
| KPI cards | GETPIVOTDATA, custom number formats |

## Data cleaning challenge

The source data uses US dates (month/day/year). When opened on a UK/Indian-format computer, Excel misread them: about 6,000 dates became text and about 4,000 had their day and month swapped. I fixed this by importing the file through Power Query with the **English (United States)** locale, then verified that all 9,994 dates were valid.

## Files

| File | Description |
|---|---|
| `Superstore_Sales_Analysis.xlsx` | Workbook: Raw Data, CleanData, Analysis (PivotTables), Dashboard |
| `Sales-Dashboard.png` | Screenshot of the dashboard |

## Dataset

Sample Superstore dataset, available on Kaggle.

## Author

**Yogita Bakshi**, MSc Computer Science (Ravensbourne University London)
[LinkedIn](https://www.linkedin.com/in/yogita-bakshi-129893232/) · [GitHub](https://github.com/Yogita-Bakshi)
