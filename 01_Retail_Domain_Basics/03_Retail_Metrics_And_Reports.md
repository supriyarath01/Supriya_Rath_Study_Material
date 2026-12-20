# Retail Metrics and Reports

> **Group:** 01 · Retail Domain Basics · **Lesson 3 of 3** · **Study time:** about 15 minutes
>
> **You will learn:**
> - the sales and stock metrics every retail team uses, and how to calculate them
> - how to calculate days of cover from the practice data
> - what a daily store-SKU sales report looks like in SQL
> - which teams use which reports

## 1. The big picture, in plain words

A **metric** is a number that measures how the business is doing. The most important ones are called **KPIs** (key performance indicators). Your pipelines produce the clean data behind these numbers, so retail interviewers like to check that you know them.

All numbers below use the clean practice data: 9 valid sales lines, after removing the duplicate line, the line with missing values and the line from unknown store 999.

## 2. Sales metrics

| Metric | Formula | Practice data |
|---|---|---|
| **Total sales** | SUM(amount) | 4,490.00 |
| **Units sold** | SUM(qty) | 54 |
| **Average selling price (ASP)** | total sales ÷ units sold | 4,490.00 ÷ 54 = 83.15 |
| **Sales by store** | total sales per store | 101: 1,520.00 · 102: 1,380.00 · 103: 1,590.00 |

**Like-for-like growth** (also called same-store growth) compares sales only for stores that were open in both periods. New stores are left out, because their sales would make growth look bigger than it really is.

## 3. Stock metrics

| Metric | Formula | Example |
|---|---|---|
| **Sell-through rate** | units sold ÷ (units sold + units still on hand) × 100 | Store 101 sold 22 Milk 1L and has 25 left: 22 ÷ 47 = 46.8% |
| **Stock-out rate** | store-SKUs with zero stock ÷ all store-SKUs × 100 | 1 of 6 = 16.7% (store 102, SKU003) |
| **Inventory turnover** | cost of goods sold ÷ average inventory value, usually per year | A turnover of 12 means the stock sells and is replaced about once a month |
| **Days of cover** | on-hand stock ÷ average daily demand | See below |

### Days of cover

**Days of cover** says how many days the current stock will last at the expected sales rate. Low cover warns of a coming stock-out. High cover warns of overstock.

> 💡 **Analogy:** Days of cover is like asking, "How many days will the food in my fridge last if we keep eating the way we do?"

We use the daily forecast as the average daily demand. This query (standard SQL) joins the inventory snapshot with the forecast:

```sql
SELECT
    i.store_id,
    i.sku_id,
    i.on_hand_qty,
    ROUND(f.forecast_qty, 2) AS daily_forecast,
    ROUND(i.on_hand_qty / f.forecast_qty, 2) AS days_of_cover
FROM inventory i
JOIN forecast f
    ON i.store_id = f.store_id
    AND i.sku_id = f.sku_id
ORDER BY days_of_cover;
```

**Output:**

| store_id | sku_id | on_hand_qty | daily_forecast | days_of_cover |
|---|---|---|---|---|
| 102 | SKU003 | 0 | 4.33 | 0.0 |
| 101 | SKU002 | 4 | 5.0 | 0.8 |
| 103 | SKU005 | 6 | 3.01 | 2.0 |
| 101 | SKU001 | 25 | 11.28 | 2.22 |
| 102 | SKU001 | 30 | 8.66 | 3.46 |
| 103 | SKU004 | 12 | 1.67 | 7.2 |

Read it from the top. Store 102 has no eggs: 0 days, a stock-out now. Store 101's bread lasts less than one day. Store 103's rice lasts more than a week, which may be too much.

> 📌 **Remember:** Days of cover = on-hand ÷ average daily demand. It turns a stock count into time, which is what a planner really cares about.

## 4. A daily store-SKU sales report

The most common retail report shows sales per day, per store and per SKU. It must use clean data, so the query first applies the three cleaning rules, then groups.

```sql
WITH clean_sales AS (
    SELECT DISTINCT s.*
    FROM sales s
    JOIN stores st
        ON s.store_id = st.store_id
    WHERE s.qty IS NOT NULL
        AND s.amount IS NOT NULL
)
SELECT
    sale_date,
    store_id,
    sku_id,
    SUM(qty) AS units_sold,
    SUM(amount) AS sales_amount
FROM clean_sales
GROUP BY sale_date, store_id, sku_id
ORDER BY sale_date, store_id, sku_id;
```

**Output:**

| sale_date | store_id | sku_id | units_sold | sales_amount |
|---|---|---|---|---|
| 2025-03-01 | 101 | SKU001 | 10 | 600.00 |
| 2025-03-01 | 101 | SKU002 | 5 | 200.00 |
| 2025-03-01 | 102 | SKU001 | 8 | 480.00 |
| 2025-03-01 | 103 | SKU004 | 2 | 700.00 |
| 2025-03-02 | 101 | SKU001 | 12 | 720.00 |
| 2025-03-02 | 102 | SKU003 | 4 | 360.00 |
| 2025-03-02 | 103 | SKU005 | 3 | 540.00 |
| 2025-03-03 | 102 | SKU001 | 9 | 540.00 |
| 2025-03-03 | 103 | SKU004 | 1 | 350.00 |

How it works: `SELECT DISTINCT` drops the exact duplicate line. The `WHERE` drops the line with missing qty and amount. The `JOIN` with `stores` drops store 999, which does not exist. The 9 rows add up to 4,490.00. In a real pipeline, the dropped lines go to a quarantine area with a reason, instead of disappearing.

> ⚠️ **Common mistake:** Building a report straight from raw data. Here the raw total is 5,150.00, because it counts the duplicate line and the unknown store. Always report from cleaned data.

## 5. Who uses which report

| Team | Their question | Report they use |
|---|---|---|
| **Replenishment planners** | "How much should each store get tomorrow?" | Store-SKU-day sales, stock, forecast, days of cover |
| **Store managers** | "What sold today, and what is running out?" | Daily store sales, stock-out list |
| **Finance** | "How much did we sell, and where?" | Sales by region and category (West 2,900.00, East 1,590.00; Dairy 2,700.00 is the top category), turnover |

## 6. Where this shows up on your CV

> 🧾 **On your CV:** "Wrote and optimized complex SQL queries and PySpark transformations for aggregation and reporting" and "deliver accurate, timely data for business decisions."

The daily store-SKU report above is the simplest form of "aggregation for reporting". Your real reports did the same kind of grouping over millions of rows. The words "accurate" and "timely" match this lesson: reports must use cleaned data, and planners need them before they start work in the morning.

## Quick recap

- A KPI is a key number that measures how the business is doing.
- Average selling price = total sales ÷ units sold (83.15 in the practice data).
- Sell-through rate shows how much of the available stock was sold.
- Stock-out rate is the share of store-SKUs with zero stock.
- Days of cover = on-hand ÷ average daily demand; it turns stock into time.
- Reports must be built from cleaned data, never from raw files.
- Planners, store managers and finance each need different views of the same data.

## Check yourself

**1. A store sold 40 units of a SKU and still has 60 units. What is its sell-through rate?**

<details>
<summary>Show answer</summary>

40 ÷ (40 + 60) × 100 = 40%.

</details>

**2. Store 101 has 25 packets of milk and expects to sell about 11.28 a day. How many days of cover does it have, and what does that tell the planner?**

<details>
<summary>Show answer</summary>

25 ÷ 11.28 = about 2.22 days. The milk will run out in a little over 2 days, so a delivery must arrive soon.

</details>

**3. Why does the report query use `SELECT DISTINCT` and a `JOIN` with `stores`?**

<details>
<summary>Show answer</summary>

`SELECT DISTINCT` removes the exact duplicate line, so the sale is not counted twice. The `JOIN` keeps only sales from known stores, which drops store 999.

</details>

**4. Why is like-for-like growth better than total growth for judging store performance?**

<details>
<summary>Show answer</summary>

Total growth goes up when new stores open, even if old stores sell less. Like-for-like compares only stores open in both periods, so it shows real growth.

</details>

---
⬅️ Previous: [Forecasting, safety stock and replenishment](02_Forecasting_Safety_Stock_And_Replenishment.md) · 🏠 [Group home](README.md) · ➡️ Next: [Cheat sheet](04_Cheat_Sheet.md)
