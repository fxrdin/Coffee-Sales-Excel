# Coffee sales dashboard

**Microsoft Excel** · January 2019–August 2022

[View the dashboard PDF](CoffeeOrdersDashboard.pdf) · [Download the Excel workbook](CoffeeOrdersDashboard.xlsx?raw=true)

The United States accounted for **79.0% of recorded sales** across three countries. I built this dashboard to explore whether the sales mix changes by month, coffee type, pack size, roast or loyalty card status.

[![Excel dashboard with monthly coffee sales, country totals, top customers and interactive filters](https://raw.githubusercontent.com/fardiiin/fardiiin.github.io/main/assets/0.jpg)](CoffeeOrdersDashboard.pdf)

## Where sales came from

| Country | Sales | Share |
| --- | ---: | ---: |
| United States | $35,638.89 | 79.0% |
| Ireland | $6,696.87 | 14.8% |
| United Kingdom | $2,798.51 | 6.2% |

The workbook contains **1,000 sales rows and 957 distinct order IDs**. I calculated each country’s share from unrounded line sales. The dashboard displays currency to two decimal places.

Across all three countries, **Excelsa** led sales at about $12,306, followed by **Liberica** at about $12,054. The timeline ends in August 2022, so a year-over-year comparison should use matching months.

## Try the dashboard

Open the workbook in a version of Excel that supports `XLOOKUP` and select **Dashboard**. Choose a period on the **Order Date** timeline, then select a size, roast or loyalty card status. Compare the monthly lines with the country and customer rankings. Clear the filters to return to the full period.

## How the workbook works

| Worksheet | Role |
| --- | --- |
| `customers` and `products` | Supply customer details, loyalty status, product attributes and unit prices. |
| `orders` | Uses `XLOOKUP` for customer details and `INDEX` with `MATCH` for product data. Formulas expand coffee and roast codes and calculate sales as quantity × unit price. |
| `Pivot Tables` | Summarizes monthly sales by coffee type, sales by country and the top five customers. |
| `Dashboard` | Connects the charts to the timeline and slicers. |

The loyalty filter compares recorded sales across groups. Measuring the effect of joining the program would also require enrollment dates and a suitable comparison group.

This project used the dataset and tutorial guidance from [Mo Chen, Data with Mo](https://www.youtube.com/@datawithmo).

---

[Fardin Islam Mahin](https://fardiiin.github.io/) · [More projects](https://fardiiin.github.io/#work)
