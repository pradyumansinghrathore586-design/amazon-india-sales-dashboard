# Amazon India Sales Dashboard

**Student:** Pradyuman | **Tool used:** Excel

## 1. Project overview
Manoj needs a simple management dashboard to give to his manager Ravi, who comes from a non-technical background. The dashboard turns 10,000 Amazon India orders into one place where Ravi can see sales and profit performance, which categories and products drive the business, how many orders are lost to returns and cancellations, and which payment methods, fulfilment methods and states generate business. The workbook has one dashboard page with all four sections, plus a separate sheet for each objective of the brief (Objective 1 to Objective 4).

## 2. Dataset
The dataset has 10,000 rows and 13 columns (one row = one order) and covers orders from 01-Jan-2024 to 30-Aug-2026. It contains 5 categories, 25 products, 5 payment methods, 3 fulfilment methods, 10 states and 4 order statuses (Delivered, Shipped, Returned, Cancelled). The brief asked for four sections:
1. Overall Sales & Profit Performance: Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, Profit Margin % and Monthly Sales & Profit Trend.
2. Category & Product Performance: Category-wise Sales, Profit and Units Sold, and Top 10 Products by Sales.
3. Order Status & Revenue Loss: Delivered, Shipped, Returned and Cancelled Orders, Return Rate %, Cancellation Rate % and Category-wise Returns & Cancellations.
4. Payment, Fulfilment & Geographic Performance: Sales and Profit by Payment Method, Sales and Profit by Fulfilment Method, and State-wise Sales, Profit and Orders.

## 3. Data preparation
- Checks done: no missing values (0 blank cells out of 130,000), no duplicate Order_IDs (all 10,000 are unique), numeric columns have the correct data type, and Total_Sales_INR = Quantity x Unit_Price_INR x (1 - Discount_Pct) holds on every row (largest difference Rs 0.005, which is rounding). Order_Date is stored as text in the source and I kept it exactly as received, then compared the first and last dates with the original (01-Jan-2024 and 30-Aug-2026). The same checks are repeated with formulas in the `Data_Checks` sheet and all show OK.
- Fields I created: Month_Year (first 7 characters of the date, for example 2024-04, used for the monthly trend) and Year (used for the Year filter), both added as helper columns in the `Data` sheet. On the `Calc` sheet I also created Revenue Lost, Net Sales, Revenue Loss % and Margin on Net Sales.
- How I treated cancelled and returned orders: I kept them in the data, because the brief asks to measure the revenue they cause us to lose. Headline Total Sales, Orders and Units are gross (all orders), so Rs 15.58 Cr is the value of every order placed. Revenue Lost (sales value of Returned + Cancelled orders) and Net Sales (Total Sales - Revenue Lost) are shown separately so their impact is visible. In the source data these orders already have Rs 0 profit, so Total Profit needed no adjustment.

## 4. KPI definitions
- Total Sales = `SUMIFS(Total_Sales_INR, Year and Category filters)` = sum of Total_Sales_INR over all orders (gross)
- Total Profit = sum of Profit_INR
- Total Orders = `COUNTIFS(...)` = number of order rows
- Total Units Sold = sum of Quantity
- Average Order Value = Total Sales / Total Orders
- Profit Margin % = Total Profit / Total Sales
- Return Rate % = Returned Orders / Total Orders
- Cancellation Rate % = Cancelled Orders / Total Orders
- Revenue Lost = sales value of Returned orders + sales value of Cancelled orders
- Net Sales = Total Sales - Revenue Lost
- Revenue Loss % = Revenue Lost / Total Sales
- Margin on Net Sales = Total Profit / Net Sales

Every card and chart is a formula (SUMIFS / COUNTIFS on the `Data` sheet), not a typed value. Rs Cr = 1,00,00,000 and Rs Lakh = 1,00,000.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **Sales are growing slowly and the margin is stable.** Average monthly sales rose 5.8% (Rs 47.5 lakh in the first 12 months to Rs 50.3 lakh in the last 12). January-August 2026 sales (Rs 4.14 Cr) are 7.5% above January-August 2025 (Rs 3.85 Cr). Total profit is Rs 3.32 Cr on Rs 15.58 Cr sales, a margin of 21.3% in every year, so profit grows only when sales grow. The best month was July 2026 (Rs 64.4 lakh) and the weakest was April 2025 (Rs 38.9 lakh).
2. **Electronics & Mobiles drives the business.** It gives 79% of sales (Rs 12.36 Cr) and 79% of profit (Rs 2.63 Cr) from only 30% of orders, because its average order is Rs 40,581 against Rs 1,546 for Pantry & Groceries. The top 5 products (Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds, Smartwatch) are all electronics and give 79% of sales. Pantry & Groceries (1.0% of sales) and Beauty & Personal Care (1.9%) need attention.
3. **Returns and cancellations cost Rs 1.56 Cr, or 10.0% of sales.** There are 485 returned orders (4.9%) and 500 cancelled orders (5.0%), and only 81.5% of orders are Delivered. Electronics causes 79% of the lost value and has the highest return rate (5.4%), while Apparel & Fashion has the highest cancellation rate (5.7%). A further 868 orders (Rs 1.42 Cr) are still only Shipped.
4. **Payment and fulfilment are concentrated.** UPI gives 50% of sales, cards 20% and Cash on Delivery 15%. Amazon FBA fulfils 69% of sales, Seller Flex 20% and Merchant (FBM) 11%. Seller Flex has the highest cancellation rate (6.3% against 4.6% for FBA), and Net Banking has the highest return rate (6.1%).
5. **Three states give half of the sales.** Maharashtra (Rs 2.96 Cr), Karnataka (Rs 2.44 Cr) and Delhi (Rs 2.24 Cr) together give 49% of sales. Rajasthan and Kerala are the smallest markets (Rs 0.66 Cr each), but margins are almost the same in every state (20.8% to 21.6%).

## 7. Recommendations
1. **Protect Electronics and build a second engine (findings 1 and 2).** 79% of sales and profit come from one category and five products, so a stock-out or price war there would hit the whole business. Keep the top five electronics always in stock and test promotions in Home & Kitchen (Rs 1.80 Cr, the second largest category).
2. **Reduce returns and cancellations, starting with Electronics (finding 3).** Electronics is 79% of the Rs 1.56 Cr lost, so even a 1 percentage-point fall in its return and cancellation rates saves more than any change in the small categories. Check descriptions, packaging and delivery quality for the top five electronics, and follow up the 868 Shipped orders so they become deliveries.
3. **Fix Seller Flex and COD cancellations and grow weaker states carefully (findings 4 and 5).** Seller Flex cancels 6.3% of orders against 4.6% for FBA and COD cancels 5.4%, so confirm orders and addresses earlier for these. Rajasthan and Kerala have the same margin as other states but only 456 and 483 orders, so test small local campaigns there before spending heavily.

## 8. How to use the dashboard
Open `dashboard/Amazon_India_Dashboard.xlsx`. The `Dashboard` sheet shows all four sections on one page, and the sheets `Objective 1` to `Objective 4` show one section of the brief each, with its business question, required items, charts and expected insight. On the `Dashboard` sheet there are two yellow drop-down filters: **Year** (All, 2024, 2025, 2026) and **Category** (All or any one of the 5 categories). They recalculate every KPI card, chart and insight box on all sheets, except that the monthly trend always shows all 32 months for the selected category. The Objective sheets show which filters are active. The other sheets are `Calc` (formulas behind the charts), `Data` (dataset plus the 2 helper columns), `Data_Checks` (reconciliation checks) and `KPI_Definitions`. I used drop-down filters linked to formulas instead of slicers; the cards change when they are used.

## 9. Limitations
The dashboard covers only 10,000 orders from 01-Jan-2024 to 30-Aug-2026, so August 2026 may be incomplete. Shipped orders are not yet delivered and could still be returned, so the return rate may rise. Total Sales, Orders and Units include returned and cancelled orders (gross), with Net Sales shown separately. Profit is taken as given in the dataset and there is no cost breakdown, so I cannot explain why the margin is about 21%. The data has no customer, delivery-time or marketing information, so it cannot explain why orders are returned or cancelled. Chart order is fixed by overall sales (except the Top 10 products, which re-rank with the filters), and with a Category filter on, the category charts show only that category.
