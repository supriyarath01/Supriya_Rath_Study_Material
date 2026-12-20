# Retail Domain Basics: Cheat Sheet

> **Group:** 01 · Retail Domain Basics · **Study time:** about 5 minutes · Use this for revision, not first-time learning.

## Key terms

| Term | Meaning in one line |
|---|---|
| **Retail chain** | A company that runs many shops under one name (Fairway Stores is one) |
| **Supplier → DC → store** | Goods flow from the maker, through a distribution center (warehouse), to the shop |
| **SKU** | Stock keeping unit: the code for one exact version of a product ("Milk 1L") |
| **POS** | Point of sale: the checkout system that records each sale |
| **Sales line** | One sale record: date, store, SKU, qty, amount |
| **Return** | A customer brings an item back; often sent as a separate record type |
| **On-hand** | Units in the store now |
| **On-order** | Units ordered, not yet shipped |
| **In-transit** | Units shipped, on the way |
| **Snapshot** | Stock levels captured at one moment (daily) |
| **Stock-out** | Zero on-hand stock: lost sales |
| **Overstock** | Far more stock than needed: locked cash, waste |
| **Grain** | What one row of a table represents |
| **Replenishment** | Deciding how much stock to send to each store, and when |
| **Demand forecast** | Predicted future sales from past patterns |
| **Lead time** | Days between placing an order and stock on the shelf |
| **Safety stock** | Extra buffer for demand surprises and late deliveries |
| **Reorder point** | Stock level at which you place an order |
| **Target stock** | The level an order fills the store up to (order-up-to level) |
| **Safety Stock merger** | The Spark step that joins forecast and safety stock per store, SKU and day |
| **Truncate** | Cut extra decimals, never round up (4.918 → 4.91) |
| **Round** | Go to the nearest value (4.918 → 4.92) |
| **KPI** | Key performance indicator: an important business metric |

## Formulas

```text
amount             = qty × unit price
available stock    = on-hand + in-transit + on-order
reorder point      = daily forecast × lead time + safety stock
target stock       = daily forecast × (lead time + days until next order) + safety stock
order qty          = target stock − available stock        (round up to whole units)
safety stock       ≈ Z × σ × √(lead time)                  (Z = 1.65 ≈ 95% service level)
ASP                = total sales ÷ units sold
sell-through %     = units sold ÷ (units sold + units on hand) × 100
stock-out rate %   = store-SKUs with 0 stock ÷ all store-SKUs × 100
inventory turnover = cost of goods sold ÷ average inventory value   (usually per year)
days of cover      = on-hand ÷ average daily demand
```

## The data flow

```text
POS and stock systems → nightly files → raw bucket (GCS) → PySpark on Dataproc
→ curated store × SKU × day data → BigQuery → planners and reports
```

## Practice dataset numbers to know

| Fact | Value |
|---|---|
| Stores | 101 Downtown (Pune, West) · 102 Lakeside (Mumbai, West) · 103 Riverside (Bhubaneswar, East) |
| SKUs | SKU001 Milk 1L · SKU002 Bread · SKU003 Eggs 12pc · SKU004 Rice 5kg · SKU005 Apples 1kg |
| Sales lines | 12 raw → 9 clean (1 duplicate, 1 missing qty, 1 unknown store 999) |
| Clean totals | 4,490.00 sales · 54 units · ASP 83.15 |
| By store | 101: 1,520.00 · 102: 1,380.00 · 103: 1,590.00 |
| Raw total (wrong to report) | 5,150.00 |
| Stock-out | Store 102, SKU003, on 2025-03-03 |
| Store 101, SKU001 | Reorder point 27.47 (2-day lead time); on-hand 25 → order 14 units |
| Days of cover | 102/SKU003: 0.0 · 101/SKU002: 0.8 · 101/SKU001: 2.22 · 103/SKU004: 7.2 |

## Truncate vs round (2 decimals)

| Value | Truncate | Round |
|---|---|---|
| 4.918273645123 | 4.91 | 4.92 |
| 11.276543219876 | 11.27 | 11.28 |
| 0.707106781186 | 0.70 | 0.71 |
| 2.123456789012 | 2.12 | 2.12 |

## Who uses what

| Team | Report |
|---|---|
| Replenishment planners | Store-SKU-day sales, stock, forecast, days of cover |
| Store managers | Daily store sales, stock-out list |
| Finance | Sales by region, category and store; turnover |

## Must remember

- Retail data is tracked per SKU, at the grain store × SKU × day.
- Stock-outs lose sales; overstock locks cash and wastes fresh goods.
- A forecast is a best guess, so safety stock is always added.
- Reorder point says *when* to order; target stock says *how much*.
- The Safety Stock merger runs *after* forecasting; the forecast models belonged to the forecasting side.
- Planners use 2-decimal values, kept by truncating (the client's rule), not rounding.
- Always report from cleaned data, never from raw files.

---
⬅️ Previous: [Retail metrics and reports](03_Retail_Metrics_And_Reports.md) · 🏠 [Group home](README.md) · ➡️ Next: [Interview questions and answers](05_Interview_QA.md)
