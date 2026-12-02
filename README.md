# Supermart Grocery Sales Dashboard

**Student:** Vijval | **Tool used:** Excel

## 1. Project overview
Supermart is a grocery business in Tamil Nadu, and its management team wants to see sales, profit, products, discounts and locations in one place without scrolling through 9,994 rows. I built an Excel dashboard for them that answers the four business questions in the SapphireIQ brief: how the business is doing overall, which products drive sales and profit, how discount relates to profit, and which locations matter most.

## 2. Dataset
- 9,994 rows and 11 columns (Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit, State).
- Orders from 3 Jan 2015 to 30 Dec 2018 (48 months), all in Tamil Nadu.
- 7 categories, 23 sub-categories, 24 cities, 5 regions.
- The brief has 4 objectives, and the dashboard has one section for each:
  1. Overall sales performance: total sales and profit, category share, monthly trend, regions
  2. Product performance: category and sub-category sales, sub-categories with high sales but low profit
  3. Profit and discount: profit by category and region, discount vs profit
  4. Geographic performance: state and city sales, cities with high sales but low profit

## 3. Data preparation
- **Checks done:** no missing values, no duplicate rows, Order ID is unique, Sales is ₹500 to ₹2,500, Discount is 10% to 35%, and Profit is positive in every row.
- **Dates:** the Order Date column had two text formats (5,952 rows like `4/15/2018` and 4,042 rows like `11-08-2017`). I converted both to real Excel dates. The dash format is ambiguous because both numbers are 12 or less. I treated it as month-day-year because its first number follows the same busy months (Sep, Nov, Dec) as the clear slash-format rows, while its second number is spread evenly like a day.
- **Fields I created:** Year, Month Start, Profit Margin % (Profit ÷ Sales) and Discount Band (10-15%, 15-20% and so on).
- **Cancelled and returned orders:** this dataset has no order status column, so there is nothing to remove. Every row is counted as a completed sale.
- The original CSV is untouched in `data/`. The cleaned copy is `data/cleaned_data.csv`.

## 4. KPI definitions
- Total Sales = `SUMIFS(Sales, filters)`, shown in ₹ Cr
- Total Profit = `SUMIFS(Profit, filters)`, shown in ₹ L
- Profit Margin % = Total Profit ÷ Total Sales
- Orders = `COUNTIFS(filters)`
- Average Order Value = Total Sales ÷ Orders
- Average Discount % = `AVERAGEIFS(Discount, filters)`
- Discount vs Profit correlation = `CORREL(Discount, Profit Margin %)`
- Return Rate % is not used because the data has no returns.

₹ Cr means crore (10,000,000) and ₹ L means lakh (100,000). All cards are formulas linked to the Data sheet, so they change when a filter changes. I checked the totals against a plain sum of the source columns.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Total sales are ₹1.50 Cr and total profit is ₹37.47 L, a profit margin of 25.1%. Sales grew every year, from ₹29.8 L in 2015 to ₹49.8 L in 2018 (+67%), and the margin stayed between 24.6% and 25.5%.
2. September, November and December together bring 42% of all sales, so most of the year's money is made in three months.
3. The 7 categories each hold 13.6% to 15.2% of sales, so no category dominates. Health Drinks (7.0%) and Soft Drinks (6.9%) are the two biggest sub-categories, even though Beverages has only two sub-categories.
4. Among the top 10 sub-categories by sales, Spices (23.8%), Masalas (24.2%) and Cakes (24.6%) earn a margin below the 25.1% average. Oil & Masala is also the weakest category, with the lowest sales share (13.6%) and the lowest margin (24.4%).
5. Margin is between 24.8% and 25.6% at every discount level, and the correlation between discount and margin is 0.01. Discount also has no link with order value (correlation -0.01), even though the average discount is 22.7%.
6. Kanyakumari is the top city (₹7.07 L, 4.7% of sales) but its margin is only 24.4%. Tenkasi (24.3%) and Salem (24.5%) also sell a lot at a below-average margin. West (32%) and East (28%) are the biggest regions.

## 7. Recommendations
1. Get stock, staff and offers ready before September, November and December, because they bring 42% of sales (finding 2).
2. Run a small test with lower discounts in a few cities. Discounts average 22.7% on every order but do not raise order value or change margin (finding 5). Before the test, confirm with the data owner whether Profit already has the discount taken out.
3. Review the buying price and selling price of Spices and Masalas, and the cost of serving Kanyakumari, Tenkasi and Salem. These sell well but earn below-average margin (findings 4 and 6). The gaps are small (about 1 percentage point), so this is a fine-tune, not an emergency.

## 8. How to use the dashboard
- The three yellow boxes at the top right (Year, Category, Region) are dropdowns. Pick a value and every card, chart and table below updates. Choose "All" to reset.
- The "Key Insights" boxes are written text about the full dataset, so they do not change with the dropdowns.
- The Analysis sheet holds the tables behind each chart. The Data sheet is the cleaned data. The Notes sheet lists the checks and assumptions.

## 9. Limitations
- All orders are from one state, so a state ranking is not possible. I used the 24 cities instead.
- The Region column does not match geography (each city appears under 4 or 5 regions) and North has only one order. I used it as given but treat region results with care.
- The data has no product name, so sub-category is the lowest product level.
- The dataset has no costs, order status or customer segment, so returns, cancellations and cost drivers cannot be analysed.
- The dropdowns work through formulas. I did not use pivot tables or slicers.
- Findings come from four years of data and show association, not cause.
