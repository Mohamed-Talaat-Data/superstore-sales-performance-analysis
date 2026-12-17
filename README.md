# Superstore Sales Performance Analysis

![Sales Performance Dashboard](dashboard.png)

A Power BI report on the Kaggle Superstore extract, built to answer one question: where does the profit come from, and where is it leaking?

The answer is discounting. Lines sold at full price run a 29.5% margin. Lines sold at 51-80% off run a -119% margin. 18.7% of all order lines lose money.

## The question

The Superstore extract looks healthy at the top: $2.30M in sales. But a retail business can grow revenue and still lose money, and a dashboard that only charts revenue will never show it. I wanted a model a manager could walk down from one headline number to the specific discount level, category and state where the profit disappears.

So the report had to answer three things:

1. What is the overall margin?
2. Which parts of the business carry it, and which parts eat it?
3. What do the loss-making lines have in common?

## The data

- Source: the Superstore sales dataset published on Kaggle, a flat CSV of 9,994 order lines.
- Columns kept: Segment, Ship Mode, Country, City, State, Postal Code, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit.
- Left out: order IDs, product names, and order and ship dates. The analysis does not need them, though dropping the dates costs the report any time-series view (see Known issues).

## What I built

A star schema in Power BI, shaped in Power Query.

- **Staging.** One query reads the CSV and holds the cleaned columns. Every other table builds from it, so the cleaning rules live in one place instead of five.
- **Dimensions.** Each dimension takes the distinct values of its natural keys, adds an index column, and renames that index as a surrogate key. That is where `Location_ID`, `Product_ID`, `Segment_ID` and `Ship_ID` come from.
- **Fact table.** Starts from the staging query, left outer merges each dimension on its natural key (Postal Code, Sub-Category, Ship Mode, Segment), and expands only the surrogate key. What is left is a narrow fact table: four measures and four foreign keys.
- **Model.** Four many-to-one relationships, single direction, from the fact table to each dimension.

### Tables

| Table | Grain | Rows | Columns |
| --- | --- | --- | --- |
| `Fact_Sales` | one order line | 10,033 | Sales, Quantity, Discount, Profit, Location_ID, Product_ID, Ship_ID, Segment_ID |
| `Dim_Location` | one city, state, postal code and region | 632 | Country, City, State, Postal Code, Region, Location_ID |
| `Dim_Products` | one sub-category | 17 | Category, Sub-Category, Product_ID |
| `Dim_Customer` | one segment | 3 | Segment, Segment_ID |
| `Dim_Ship` | one ship mode | 4 | Ship Mode, Ship_ID |

Relationships: `Fact_Sales[Location_ID]` to `Dim_Location`, `[Product_ID]` to `Dim_Products`, `[Ship_ID]` to `Dim_Ship`, `[Segment_ID]` to `Dim_Customer`.

`Dim_Products` sits at sub-category grain, so this model has no product-level detail.

### Measures

Ten measures, all in a dedicated `_Measures` table so the fact table stays a pure fact table.

| Measure | DAX |
| --- | --- |
| Total Sales | `SUM(Fact_Sales[Sales])` |
| Total Profit | `SUM(Fact_Sales[Profit])` |
| Total Quantity | `SUM(Fact_Sales[Quantity])` |
| US Sales | `CALCULATE([Total Sales], Dim_Location[Country] = "United States")` |
| Profit Margin | `DIVIDE([Total Profit], [Total Sales])` |
| % of Total Sales | `DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(Fact_Sales)))` |
| Profit_Contribution_% | `DIVIDE([Total Profit], CALCULATE([Total Profit], ALL('Fact_Sales')))` |
| Rank by Sales | `RANKX(ALL(Fact_Sales[Product_ID]), [Total Sales], [Total Sales], DESC, DENSE)` |
| Top 10 Products Sales | `CALCULATE([Total Sales], TOPN(10, ALL(Dim_Products[Product_ID]), [Total Sales], DESC))` |
| Product Rank | `RANKX(ALLSELECTED(Dim_Products[Sub-Category]), CALCULATE([Total Sales]), , DESC)` |

The page itself has four KPI cards (Total Sales, Profit Margin, Profit Contribution, Total Quantity), a Product Performance line chart of sales by sub-category, a Category Rank table, a Market Reach donut of sales by region, and a Rank by Sales chart for the top three sub-categories.

## What the data says

### The margin is thin, and the discount ladder explains it

| Discount | Lines | Sales | Profit | Margin |
| --- | --- | --- | --- | --- |
| none | 4,818 | $1,089,688 | $321,580 | 29.5% |
| 1-10% | 94 | $54,369 | $9,029 | 16.6% |
| 11-20% | 3,728 | $798,019 | $92,625 | 11.6% |
| 21-30% | 227 | $103,227 | -$10,369 | -10.0% |
| 31-40% | 233 | $130,911 | -$25,448 | -19.4% |
| 41-50% | 77 | $64,404 | -$22,999 | -35.7% |
| 51-80% | 856 | $64,229 | -$76,559 | -119.2% |

Overall: $2,304,847 of sales, $287,858 of profit, a 12.5% margin across 38,011 units.

Every step down the discount ladder costs 5 to 10 points of margin, and past 20% the line turns negative. The 51-80% band is the worst of it: 856 lines, only $64,229 of sales, and -$76,559 of profit. Those lines lose more than they sell.

Discounting is not automatically wrong. The 11-20% band is where most of the business lives (3,728 lines, 35% of sales) and it still earns 11.6%. It is the 1,393 lines at 21% and above that destroy value.

### 18.7% of order lines lose money

1,874 of the 10,033 lines carry negative profit. That is not a rounding problem, it is a fifth of the order book.

### Technology carries the profit, Furniture does not

| Category | Share of revenue | Share of profit |
| --- | --- | --- |
| Technology | 36.4% | 50.8% |
| Office Supplies | 31.3% | 42.7% |
| Furniture | 32.3% | 6.5% |

Technology is 36% of revenue and 51% of profit. Furniture is nearly the same size in revenue, 32%, and almost nothing in profit, 6.5%. At sub-category level, Tables loses $17,726 on $207,939 of sales and Bookcases loses $3,485.

### The losses concentrate in a few states

| State | Sales | Profit |
| --- | --- | --- |
| Texas | $170,188 | -$25,729 |
| Ohio | $78,258 | -$16,971 |
| Pennsylvania | $116,512 | -$15,560 |
| Illinois | $80,166 | -$12,608 |

Four states, $445,124 of sales, -$70,868 of profit. Region totals are close to flat (West 31.8% of sales, East 29.5%, Central 21.7%, South 17.0%), so the state losses are hidden inside otherwise ordinary regional numbers.

### One quiet winner

Copiers: 69 order lines, $150,728 of sales, $56,053 of profit. That is 6.5% of sales and 19.5% of profit, from the fewest lines of any sub-category.

### What I would do with it

Cap discretionary discounts at 20% and review every line above it, starting with the 856 lines in the 51-80% band. Then look at why Tables and Bookcases sell at a loss, and why Texas and Ohio price the way they do.

## How to open it

1. Install Power BI Desktop (free, Windows).
2. Download `Superstore-Sales-Dashboard.pbix` from this repo and open it.
3. The report opens on its single page. The model and all ten measures are editable in the Power BI fields pane, under `_Measures`.
4. To refresh the data: the source query points at a local folder on my machine, so repoint it at your copy of the Superstore CSV first.

## Known issues

Four things I would fix before calling this finished.

1. **Duplicate postal code.** Postal code 92024 maps to both San Diego and Encinitas in the source, so the fact query's merge on Postal Code fans out and the fact table ends at 10,033 rows instead of 9,994. That inflates sales by $7,646 and profit by $1,461. The fix is to key `Dim_Location` on postal code and city together. I checked the discount findings with the duplicate removed: every band margin is unchanged, because all 39 duplicated lines are full-price San Diego lines.
2. **`Product Rank` relies on an omitted argument.** Its `RANKX` call has a blank where the value to rank should be, so it falls back to the current row context. It still produces the right 1, 2, 3 in the Rank by Sales chart, but passing the value explicitly is clearer and safer: `RANKX(ALLSELECTED(Dim_Products[Sub-Category]), CALCULATE([Total Sales]), [Total Sales], DESC)`.
3. **The Category Rank table does not rank.** It is titled Category Rank but holds only Category and Total Sales, so it reads as a plain three-row table. Either add a rank measure at category grain or rename the visual.
4. **The Profit Contribution card reads 1.00.** The measure returns a fraction and has no percentage format string, so the card shows 1.00 where it means 100%. One format string on the measure fixes it.
5. **No date dimension.** The model does not carry order dates, although the source file has them. Adding a date table would allow the trend analysis that is the obvious next question after "which discounts lose money".

## Repo contents

```
README.md
Superstore-Sales-Dashboard.pbix
dashboard.png          (screenshot of the report page)
```
