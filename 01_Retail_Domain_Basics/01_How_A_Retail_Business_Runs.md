# How a Retail Business Runs

> **Group:** 01 · Retail Domain Basics · **Lesson 1 of 3** · **Study time:** about 20 minutes
>
> **You will learn:**
> - who the main players in a retail chain are, and how goods move between them
> - what a SKU is, how a sale is recorded, and what on-hand, on-order and in-transit stock mean
> - why both stock-outs and overstock cost money
> - why "store × SKU × day" is the basic shape of retail data, and how that data reaches planners

## 1. The big picture, in plain words

A **retail business** sells products directly to customers, usually through shops. A **retail chain** runs many shops under one name. Your client, Fairway Stores, is a retail chain.

Every retail chain tries to have the right product, in the right store, at the right time, in the right quantity. Too little stock, and customers leave empty-handed. Too much, and money sits on the shelf while fresh food goes bad. Getting this balance right needs fresh data every day, and your pipelines deliver it.

> 💡 **Analogy:** Think of your neighborhood grocery shop. Every evening the owner looks at the shelves, remembers what sold, and decides what to buy tomorrow. A retail chain does the same for hundreds of shops at once. Nobody can keep that in their head, so the chain relies on data.

## 2. The players: suppliers, distribution centers and stores

Goods pass through three kinds of places before they reach a customer.

| Player | What it is | Example |
|---|---|---|
| **Supplier** | A company that makes or sells products to the retailer | A dairy that supplies milk |
| **Distribution center (DC)** | A large warehouse that receives goods from suppliers and sends them to many stores | A regional warehouse for all stores in one area |
| **Store** | The shop where customers buy | A neighborhood store in a city |

The diagram below shows how goods flow toward the customer, and how orders flow back.

```mermaid
flowchart LR
    A["Supplier"] -->|"delivers goods"| B["Distribution center"]
    B -->|"sends stock"| C["Store"]
    C -->|"sells"| D["Customer"]
    C -->|"asks for stock"| B
    B -->|"orders from"| A
```

Deciding how much stock to send to each store is called **replenishment**. You will learn it in the next lesson.

## 3. Product and SKU

A **product** is a general item, such as milk. A **SKU** (stock keeping unit) is one exact version of a product that the store tracks separately, with its own code. "Milk" may have several SKUs: a 500 ml packet, a 1 liter packet, full cream, low fat. Each SKU has its own price, stock count and sales. In the practice dataset, `SKU001` is "Milk 1L" and `SKU002` is "Bread".

> 💡 **Analogy:** A SKU works like a roll number in a class. Many students share the first name "Rahul", but each one has a unique roll number. Many items are "milk", but each exact version has its own SKU.

When an interviewer says "SKU-level data", they mean one row per exact item.

## 4. Point of sale and the sales line

The **point of sale (POS)** is the checkout system at the counter. It scans items and takes payment. The store's systems collect what the POS records into **sales lines**: rows that say which store sold which SKU, how many units, and for how much. Here is one line from `sales.csv`:

| sale_id | sale_date | store_id | sku_id | qty | amount |
|---|---|---|---|---|---|
| 1 | 2025-03-01 | 101 | SKU001 | 10 | 600.00 |

On 2025-03-01, store 101 sold 10 units of SKU001 (Milk 1L, 60.00 each) for 600.00. Notice the rule **amount = qty × unit price**. Pipelines check this rule to catch bad data.

**Returns** are the opposite of sales: a customer brings an item back for a refund. Stores often send returns as a separate record type or file. So a negative quantity in a sales-only file is suspicious, and a pipeline puts it aside for checking.

## 5. Inventory: on-hand, on-order and in-transit

**Inventory** (also called **stock**) is the goods a business holds to sell. Three terms come up all the time.

| Term | Meaning | Example |
|---|---|---|
| **On-hand** | Units physically in the store now | 25 packets of milk on the shelf and in the back room |
| **On-order** | Units ordered but not yet shipped | 20 packets ordered from the DC this morning |
| **In-transit** | Units shipped and on the way | 10 packets on a truck to the store |

For planning, a store's **available stock** is usually on-hand + in-transit + on-order. The file `inventory.csv` is a **snapshot**: the on-hand stock for each store and SKU at one moment (2025-03-03). Stock systems send such a snapshot every day.

## 6. Stock-out and overstock: both cost money

A **stock-out** happens when on-hand stock is zero, so the store cannot sell that SKU. In the practice data, store 102 has 0 units of SKU003 (Eggs 12pc) on 2025-03-03. **Overstock** means holding much more stock than the store will sell soon.

| Problem | Why it costs money |
|---|---|
| Stock-out | Sales are lost today, and an unhappy customer may shop elsewhere next time |
| Overstock | Cash is locked in unsold goods, storage fills up, fresh items expire, and prices may need cutting to clear stock |

> 📌 **Remember:** Stock-out = lost sales. Overstock = locked cash and waste. Replenishment exists to avoid both, so planners need accurate, on-time data every morning.

## 7. Store × SKU × day: the shape of retail data

The **grain** of a table is what one row represents. Most retail planning data has the grain **store × SKU × day**: one row for each store, each SKU and each day.

Why? Because replenishment decisions are made at exactly this level: "How many packets of Milk 1L should store 101 get for tomorrow?" A store total hides which items are running out. A chain total hides which stores need stock.

This grain makes tables large: hundreds of stores times thousands of SKUs gives millions of rows a day. That is why retail pipelines use tools such as PySpark.

> ⚠️ **Common mistake:** Mixing grains in one table, for example store-day totals next to store-SKU-day rows. Sums then count the same sales twice. Always state the grain before you build or query a table.

## 8. How retail data reaches planners and reports

Every night, store systems send the day's data to a central data platform. A pipeline cleans it and makes it ready for planners and reports. The diagram below shows this daily flow, as in your Fairway Stores project.

```mermaid
flowchart LR
    A["POS and stock systems<br/>in every store"] -->|"nightly files"| B["Raw zone<br/>GCS bucket"]
    B -->|"read"| C["Daily pipeline<br/>PySpark on Dataproc"]
    C -->|"write"| D["Curated data<br/>store x SKU x day"]
    D -->|"query"| E["BigQuery"]
    E --> F["Replenishment planners"]
    E --> G["Reports and dashboards"]
```

Each step must finish on time, because planners decide early in the morning. You will learn the tools later: PySpark in [group 06](../06_Apache_Spark_and_PySpark/README.md) and Google Cloud in [group 07](../07_Google_Cloud_GCS_Dataproc_BigQuery/README.md). The full story is in [Project: Fairway Stores batch pipeline](../13_Your_Projects_Explained/02_Project_Fairway_Stores_Batch_Pipeline.md).

## 9. The practice dataset: a tiny three-store chain

The files in `sample_data/` describe a tiny retail chain, small enough to check by hand. [The practice dataset](../00_Start_Here/04_The_Practice_Dataset.md) shows every file in full.

| store_id | store_name | city | region |
|---|---|---|---|
| 101 | Downtown | Pune | West |
| 102 | Lakeside | Mumbai | West |
| 103 | Riverside | Bhubaneswar | East |

The chain sells 5 SKUs (Milk 1L, Bread, Eggs 12pc, Rice 5kg, Apples 1kg). `sales.csv` holds 12 sales lines over 3 days, with a few planted problems. `inventory.csv` holds on-hand stock on 2025-03-03. `forecast.csv` holds forecast demand and safety stock for 2025-03-04.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Data Engineer with 2+ years of experience building data pipelines and analytics solutions for the retail domain." Your first job bullet adds: "reads daily store sales and inventory data … for downstream replenishment planning and reporting."

"Daily store sales" are the sales lines from every POS. "Inventory data" is the daily on-hand snapshot per store and SKU. "Replenishment planning" is deciding how much stock each store gets. Using these words in an interview shows that you understand the business, not only the code.

## Quick recap

- A retail chain moves goods from suppliers to distribution centers to stores to customers.
- A SKU is one exact version of a product, with its own code, price, stock and sales.
- Sales lines record the store, SKU, quantity and amount of each sale.
- On-hand stock is in the store, on-order stock is ordered, and in-transit stock is on the way.
- Stock-outs lose sales; overstock locks up cash and wastes fresh goods.
- Retail planning data has the grain store × SKU × day.
- Data flows from store systems to daily files, through a pipeline, to planners and reports.

## Check yourself

**1. What is the difference between a product and a SKU? Give an example.**

<details>
<summary>Show answer</summary>

A product is a general item, like milk. A SKU is one exact version that the store tracks separately, like "Milk 1L", with its own code, price, stock and sales.

</details>

**2. A store has 30 units on the shelf, 20 on a truck to the store, and 15 ordered this morning. What are its on-hand, in-transit and on-order numbers?**

<details>
<summary>Show answer</summary>

On-hand 30, in-transit 20, on-order 15. Its available stock for planning is 30 + 20 + 15 = 65 units.

</details>

**3. Why does overstock cost money, even though nothing is missing from the shelf?**

<details>
<summary>Show answer</summary>

The money spent on extra stock is locked up. The stock takes storage space, fresh items expire, and the store may have to cut prices to clear it.

</details>

**4. Why do planners need data at the grain store × SKU × day?**

<details>
<summary>Show answer</summary>

Because they decide how much of each SKU to send to each store for each day. Store or chain totals would hide which item is running out where.

</details>

**5. Write a SQL query that finds the stock-outs in the `inventory` table. What does it return?**

<details>
<summary>Show answer</summary>

```sql
SELECT
    store_id,
    sku_id,
    on_hand_qty
FROM inventory
WHERE on_hand_qty = 0;
```

It returns one row: store 102, SKU003 (Eggs 12pc), with 0 units on hand.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Forecasting, safety stock and replenishment](02_Forecasting_Safety_Stock_And_Replenishment.md)
