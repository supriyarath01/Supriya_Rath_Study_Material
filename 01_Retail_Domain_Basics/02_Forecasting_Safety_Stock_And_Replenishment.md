# Forecasting, Safety Stock and Replenishment

> **Group:** 01 · Retail Domain Basics · **Lesson 2 of 3** · **Study time:** about 25 minutes
>
> **You will learn:**
> - what demand forecasting is, in plain words
> - what lead time, safety stock and the reorder point are, and how to calculate them
> - how a planner decides how much stock to send to a store
> - what the Safety Stock merger step does, and why planners want 2-decimal values

## 1. The big picture: the replenishment question

Every day, a retail chain must answer one question for every store and every SKU: **"How much stock should we send?"** Send too little and the store runs out. Send too much and money and fresh food are wasted.

To answer well, a planner needs four numbers:

1. **Forecast:** how many units the store will probably sell each day.
2. **Current stock:** what the store already has (on-hand, in-transit, on-order).
3. **Lead time:** how many days a delivery takes.
4. **Safety stock:** a small extra buffer in case things go wrong.

**Replenishment** is the process of refilling store stock using these numbers. Your pipelines deliver most of them to the planners every morning.

## 2. Demand forecasting in plain words

**Demand** is how many units customers want to buy. A **demand forecast** is a prediction of future demand, made from past sales.

A forecast looks for patterns in history. Milk sells every day. Sales rise on weekends and before festivals. A promotion lifts sales for a week. A forecasting model learns such patterns and predicts, for example, "store 101 will sell about 11 packets of Milk 1L tomorrow".

Methods range from simple to advanced:

- **Simple average:** the average of the last 7 days.
- **Regression:** a model that learns how sales depend on inputs such as day of week, price and promotions. You will learn it in [Machine learning and regression models](../10_AI_and_Data_Science/02_Machine_Learning_And_Regression_Models.md).
- **Machine learning and time-series models:** advanced models that capture many patterns at once.

In `forecast.csv`, the column `forecast_qty` holds the forecast daily demand per store and SKU for 2025-03-04. Notice the long decimals, such as 11.276543219876. Models produce values like this. We come back to them in section 8.

> 📌 **Remember:** A forecast is a best guess, not a promise. Real sales land above or below it. That is why every replenishment method adds a buffer.

## 3. Lead time

**Lead time** is the time between placing an order and having the stock on the shelf. If the distribution center needs 2 days to deliver to a store, the lead time is 2 days.

Lead time matters because the store keeps selling while it waits. An order placed today must cover the sales of the next 2 days. Longer lead times need bigger orders and bigger buffers.

## 4. Safety stock

**Safety stock** is extra stock kept to protect against surprises: demand higher than the forecast, or a delivery that arrives late.

> 💡 **Analogy:** Safety stock is the extra milk packets a shop keeps in case more customers come than expected.

More safety stock means fewer stock-outs, but more money tied up in stock. Planners choose a balance. Fast-expiring items get less. Important items get more, because a stock-out hurts. In `forecast.csv`, the column `safety_stock_qty` holds these values, for example 4.918273645123 units for store 101 and SKU001.

### Optional: the common safety stock formula

You do not need to memorize this, but it is good to recognize in an interview:

```text
safety stock = Z × σ × √(lead time)
```

- **Z** is the service-level factor. Z = 1.65 aims to avoid a stock-out in about 95 of every 100 delivery cycles.
- **σ** (sigma) is the **standard deviation** of daily demand: how much daily sales jump around the average.
- **√(lead time)** grows slowly with lead time, because good and bad days partly cancel out.

Tiny example: Z = 1.65, σ = 3 units per day, and a lead time of 2 days.

```text
safety stock = 1.65 × 3 × √2 = 1.65 × 3 × 1.414 = 7.0 units
```

So the store keeps about 7 extra units as a buffer.

## 5. The reorder point

The **reorder point (ROP)** is the stock level at which you should place a new order.

```text
reorder point = demand during lead time + safety stock
              = daily forecast × lead time + safety stock
```

If available stock is at or below the reorder point, it is time to order. Above it, the store can wait.

> 💡 **Analogy:** The reorder point works like the fuel warning light in a car. When it lights up, you still have enough fuel to reach the next station, plus a little extra. You do not wait for the tank to be empty.

## 6. Replenishment planning: a worked example

The reorder point says *when* to order. **Replenishment planning** also decides *how much*. A common rule fills the store up to a **target stock** (also called the order-up-to level). It must cover the lead time, plus the days until the next order, plus safety stock:

```text
target stock = daily forecast × (lead time + days until next order) + safety stock
order qty    = target stock − available stock   (rounded up to whole units)
```

Let's do store 101 and SKU001 (Milk 1L). We assume a lead time of 2 days, and the store orders every day.

| Input | Value | Source |
|---|---|---|
| Daily forecast | 11.276543219876 units | `forecast.csv` |
| Safety stock | 4.918273645123 units | `forecast.csv` |
| On-hand stock | 25 units | `inventory.csv` |
| On-order and in-transit | 0 units | not in our data |

1. Reorder point = 11.2765 × 2 + 4.9183 = **27.47 units**.
2. The store has 25 units, which is below 27.47, so it must order.
3. Target stock = 11.2765 × (2 + 1) + 4.9183 = 38.75 units.
4. Order quantity = 38.75 − 25 = 13.75, rounded up to **14 units**.

We round up because you cannot send three quarters of a milk packet. Real systems also round to full cases, such as boxes of 12.

Now let's run the same rule for every store and SKU in Python.

```python
import csv
import math

LEAD_TIME_DAYS = 2   # a delivery takes 2 days to reach the store
REVIEW_DAYS = 1      # the store places an order every day

# On-hand stock per (store, SKU) from the inventory snapshot
with open("sample_data/inventory.csv", newline="") as f:
    on_hand = {(r["store_id"], r["sku_id"]): int(r["on_hand_qty"]) for r in csv.DictReader(f)}

with open("sample_data/forecast.csv", newline="") as f:
    for r in csv.DictReader(f):
        key = (r["store_id"], r["sku_id"])
        daily = float(r["forecast_qty"])
        safety = float(r["safety_stock_qty"])
        reorder_point = daily * LEAD_TIME_DAYS + safety
        target_stock = daily * (LEAD_TIME_DAYS + REVIEW_DAYS) + safety
        stock = on_hand[key]
        order_qty = math.ceil(target_stock - stock) if stock <= reorder_point else 0
        print(f"{key[0]} {key[1]}  on_hand={stock:>2}  reorder_point={reorder_point:5.2f}  order_qty={order_qty}")
```

**Output:**

```text
101 SKU001  on_hand=25  reorder_point=27.47  order_qty=14
101 SKU002  on_hand= 4  reorder_point=12.12  order_qty=14
102 SKU001  on_hand=30  reorder_point=20.46  order_qty=0
102 SKU003  on_hand= 0  reorder_point=10.40  order_qty=15
103 SKU004  on_hand=12  reorder_point= 4.04  order_qty=0
103 SKU005  on_hand= 6  reorder_point= 7.14  order_qty=5
```

Read this like a planner. Store 102 has no eggs (SKU003), so it needs 15 units. Store 102's milk and store 103's rice are above their reorder points, so no order today. Now look at store 101's milk. Without safety stock, its reorder point would be 22.55, and 25 units would look like enough. Safety stock makes the store order now, before one busy day empties the shelf.

## 7. The Safety Stock merger

In a real chain, the forecast and the safety stock come from different steps. The forecasting step writes forecast quantities. Safety stock values come from another calculation. Before replenishment planning, the two must be brought together.

The **Safety Stock merger** is the step that joins forecast quantities with safety stock values for each store, SKU and day, so that replenishment gets one complete table. In your Fairway Stores work, it is a Spark step that runs after forecasting. The diagram below shows where it sits.

```mermaid
flowchart LR
    A["Forecasting step"] -->|"forecast qty"| C["Safety Stock merger<br/>join on store, SKU, day"]
    B["Safety stock values"] -->|"safety stock qty"| C
    C -->|"one merged table"| D["Replenishment planning"]
```

The practice file `forecast.csv` looks like the merger's output: one row per store, SKU and day, with `forecast_qty` and `safety_stock_qty` side by side.

## 8. Why planners want 2-decimal values

Look at the values again: 11.276543219876 units, 4.918273645123 units. Nobody can send 0.000000000001 of a milk packet. The business works with 2 decimal places. Long decimals cause three problems:

- **Bigger files.** Long, random-looking digits compress badly, so storage grows.
- **Noisy comparisons.** One system shows 4.918273645123, another 4.918273645124, and a check flags a false mismatch.
- **Harder reading.** Reports full of long numbers are hard to check.

So the business agreed on a rule: keep 2 decimals by **truncating**, which means cutting off the extra digits without rounding up. 4.918273645123 becomes 4.91. Rounding would give 4.92.

> 💡 **Analogy:** Precision truncate is like writing 4.91 instead of 4.918273645123 on a price tag: the shop only needs 2 decimal places.

> ⚠️ **Common mistake:** Saying "truncate" when you mean "round". Truncate always cuts toward zero (4.918 → 4.91). Round goes to the nearest value (4.918 → 4.92). Interviewers check that you know the difference.

The full story, including a tricky floating-point trap, is in [Project: Precision Truncate in the Safety Stock merger](../13_Your_Projects_Explained/04_Project_Precision_Truncate_Safety_Stock.md).

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Implemented Precision Truncate in the Safety Stock merger after forecasting, standardizing long decimals to 2-decimal business values across daily SKU-level flows."

You can now explain every phrase. "Forecasting" predicts daily demand per store and SKU. "Safety Stock merger" joins the forecast with safety stock values. "Daily SKU-level flows" are store × SKU × day tables. "2-decimal business values" are the precision planners use. Note the word "after": the forecasting models belonged to the forecasting side, and your work started after them. Say this clearly if an interviewer asks who built the forecasts.

## Quick recap

- Replenishment decides how much stock each store gets, using forecast, current stock, lead time and safety stock.
- A demand forecast predicts future sales from past patterns; it is never exact.
- Lead time is the delay between ordering and having stock on the shelf.
- Safety stock is a buffer against demand surprises and late deliveries.
- Reorder point = daily forecast × lead time + safety stock.
- Order quantity = target stock − available stock, rounded up.
- The Safety Stock merger joins forecast and safety stock per store, SKU and day.
- Planners use 2-decimal values, kept by truncating (cutting), not rounding.

## Check yourself

**1. Why does lead time affect how much a store must order?**

<details>
<summary>Show answer</summary>

The store keeps selling while it waits for the delivery. So the order must cover the sales during the lead time. A longer lead time needs a bigger order and a bigger buffer.

</details>

**2. Daily forecast is 10 units, lead time is 3 days, and safety stock is 5 units. What is the reorder point?**

<details>
<summary>Show answer</summary>

10 × 3 + 5 = 35 units. When available stock falls to 35 or below, the store should order.

</details>

**3. What would happen if a chain kept no safety stock at all?**

<details>
<summary>Show answer</summary>

Every time demand beat the forecast or a truck came late, the store would run out. Since forecasts are never exact, stock-outs would happen often.

</details>

**4. What does the Safety Stock merger do?**

<details>
<summary>Show answer</summary>

It joins forecast quantities with safety stock values for each store, SKU and day, so that replenishment planning receives one complete table.

</details>

**5. Truncate and round 4.918273645123 to 2 decimals.**

<details>
<summary>Show answer</summary>

Truncated: 4.91 (extra digits are cut off). Rounded: 4.92 (the next digit, 8, rounds up).

</details>

---
⬅️ Previous: [How a retail business runs](01_How_A_Retail_Business_Runs.md) · 🏠 [Group home](README.md) · ➡️ Next: [Retail metrics and reports](03_Retail_Metrics_And_Reports.md)
