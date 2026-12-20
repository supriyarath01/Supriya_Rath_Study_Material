# Data Warehousing and Data Modeling

> **Group:** 05 · Data Engineering Concepts · **Lesson 5 of 6** · **Study time:** about 35 minutes
>
> **You will learn:**
> - the difference between OLTP and OLAP systems, and what a data warehouse and a data mart are
> - fact tables, dimension tables, grain, and the three kinds of measures
> - the star schema and the snowflake schema, using the practice dataset
> - surrogate keys, and slowly changing dimensions (SCD types 0, 1, 2 and 3)

## 1. The big picture, in plain words

A company has two very different needs for data. First, it must **run the business**: record every sale at the till, right now, without errors. Second, it must **understand the business**: which stores sell the most milk, how sales changed this month, how much stock to send tomorrow.

One system cannot do both jobs well. So companies keep their day-to-day systems and also build a **data warehouse**: a central database that holds cleaned, combined, historical data, designed for analysis. **Data modeling** is the work of deciding how that data is arranged into tables, so that questions are easy and fast to answer.

> 💡 **Analogy:** A data warehouse is a well-organized library. Every book (table) has a clear place, a catalog tells you where to look, and readers find answers quickly. The shop's till, by contrast, is built to serve the next customer fast, not to answer questions about last year.

## 2. OLTP vs OLAP

The two kinds of systems have names that interviewers love.

| | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
|---|---|---|
| Purpose | Run the business: record each transaction | Analyze the business: reports and trends |
| Typical query | Insert one sale; read one order | Total sales per region for last year |
| Rows touched per query | A few | Millions |
| Design | **Normalized**: many small tables, each fact stored once | **Denormalized**: fewer, wider tables, built for reading |
| Storage | Row-oriented | Columnar |
| Example | MySQL behind the checkout system | BigQuery for reporting |

Normalization is explained in [Normalization, transactions and indexing](../04_DBMS_and_Operating_Systems/02_Normalization_Transactions_And_Indexing.md). Row and columnar storage are in [Storage formats, partitioning, lake and warehouse](04_Storage_Formats_Partitioning_Lake_And_Warehouse.md).

A classic definition says a data warehouse is **subject-oriented** (organized around topics such as sales or stock), **integrated** (data from many sources made consistent), **time-variant** (keeps history), and **non-volatile** (data is added, not changed in place). A **data mart** is a smaller, focused part of the warehouse for one team, for example a replenishment mart for the planning team.

## 3. Facts, dimensions and grain

**Dimensional modeling** arranges warehouse data into two kinds of tables.

- A **fact table** stores the numbers of a business process: sales amount, units sold. Each row also holds keys that point to dimension tables. Fact tables are long: millions of rows.
- A **dimension table** stores the descriptive context of those numbers: *where* (store), *what* (product), *when* (date). Dimension tables are short and wide: many descriptive columns, fewer rows.

> 💡 **Analogy:** The fact table is the till roll: a long list of numbers. The dimension tables are the store directory, the product catalog and the calendar that explain what each number means.

The **grain** of a fact table is what exactly one row represents. Always decide the grain first, before choosing columns.

| Table | Grain (one row = …) |
|---|---|
| Raw `sales.csv` | One sale line, identified by `sale_id` |
| Curated daily sales table | One store × one SKU × one day |
| `inventory.csv` | One store × one SKU × one snapshot day |

Store × SKU × day is the basic grain of retail planning data. A **SKU** (stock keeping unit) is one specific product that a store sells, such as "Milk 1L". Retail terms are explained in [How a retail business runs](../01_Retail_Domain_Basics/01_How_A_Retail_Business_Runs.md).

> ⚠️ **Common mistake:** Mixing grains in one table, for example daily rows and monthly totals together. Every sum then double-counts. One fact table, one grain.

### Measures: additive, semi-additive, non-additive

A **measure** is a number in a fact table. Measures differ in how they can be summed.

| Kind | Can you sum it? | Example |
|---|---|---|
| **Additive** | Yes, across every dimension | Sales amount, units sold |
| **Semi-additive** | Across some dimensions, but **not across time** | On-hand stock |
| **Non-additive** | Never | Unit price, percentages |

On-hand stock is the classic trap. If store 101 has 25 packets of milk on Monday and 25 on Tuesday, it has 25 packets, not 50. You can add stock across stores for one day, but across days you take the last value or an average. For non-additive measures such as an average price, you store the additive parts (amount and quantity) and divide at query time.

## 4. The star schema

A **star schema** puts one fact table in the middle and connects it directly to its dimension tables. Drawn out, it looks like a star. This diagram shows a star schema for the practice dataset.

```mermaid
erDiagram
    DIM_STORE ||--o{ FACT_DAILY_SALES : "describes"
    DIM_PRODUCT ||--o{ FACT_DAILY_SALES : "describes"
    DIM_DATE ||--o{ FACT_DAILY_SALES : "describes"
    FACT_DAILY_SALES {
        int date_key FK
        int store_key FK
        int product_key FK
        int total_qty
        decimal total_amount
    }
    DIM_STORE {
        int store_key PK
        int store_id
        string store_name
        string city
        string region
    }
    DIM_PRODUCT {
        int product_key PK
        string sku_id
        string product_name
        string category
    }
    DIM_DATE {
        int date_key PK
        date full_date
        string day_name
        int month
        int year
    }
```

The **date dimension** has one row per calendar day, with ready-made columns such as the day name and month. Reports can then group by "weekday vs weekend" without date functions in every query.

Our practice tables already form a small star: `sales` is the fact table, `stores` and `products` are dimensions. A typical star query joins the fact to its dimensions and groups by dimension columns (standard SQL):

```sql
SELECT st.region, p.category, SUM(s.amount) AS total_amount
FROM (SELECT DISTINCT * FROM sales) AS s
JOIN stores AS st
    ON s.store_id = st.store_id
JOIN products AS p
    ON s.sku_id = p.sku_id
WHERE s.amount IS NOT NULL
GROUP BY st.region, p.category
ORDER BY st.region DESC, total_amount DESC;
```

**Output:**

| region | category | total_amount |
|---|---|---|
| West | Dairy | 2700.00 |
| West | Bakery | 200.00 |
| East | Grocery | 1050.00 |
| East | Produce | 540.00 |

The inner joins also drop the sale from unknown store 999, and `DISTINCT` removes the duplicate, so these numbers match the clean data: West 2,900.00 and East 1,590.00.

## 5. Surrogate keys and the snowflake schema

A **natural key** (or business key) is the ID that comes from the source system, such as `store_id = 101`. A **surrogate key** is a new integer the warehouse creates, such as `store_key = 1`. It has no business meaning.

Why add a surrogate key when you already have `store_id`?

- It lets one store have **several versions** over time (you will need this for SCD type 2 below).
- It protects the warehouse if the source system reuses or changes its IDs.
- Joins on small integers are fast.

A **snowflake schema** is a star schema whose dimensions are normalized into sub-tables. For example, `DIM_PRODUCT` would point to a separate `DIM_CATEGORY` table instead of holding the category name itself.

| | Star schema | Snowflake schema |
|---|---|---|
| Dimensions | One flat table each | Split into sub-tables |
| Joins per query | Fewer | More |
| Storage | Some repeated text | Less repetition |
| Ease for analysts | Easier | Harder |

For analytics, the star schema is usually preferred: storage is cheap, and fewer joins make queries simpler and faster.

## 6. Slowly changing dimensions (SCD)

Dimension values change now and then. A product's price changes; a store moves to a new region. A **slowly changing dimension (SCD)** is a dimension whose values change occasionally, and the **SCD type** is the rule for handling the change.

Example: the business reorganizes its regions, and from 2025-03-03 store 103 moves from **East** to a new region, **Central**.

| Type | What happens | Store 103 after the change | History kept? |
|---|---|---|---|
| **Type 0** | Never change the value | Stays East forever | Original only |
| **Type 1** | Overwrite the old value | Central; East is gone | No |
| **Type 2** | Add a new row with a new surrogate key and validity dates | Two rows: East (until 2025-03-02) and Central (from 2025-03-03) | Full history |
| **Type 3** | Add a column for the previous value | `region = Central`, `previous_region = East` | Only one step back |

Type 0 fits values that must never change, such as a store's opening date. Type 1 fits corrections, such as a spelling fix. Type 2 is the most common for values that matter in reports, such as region.

Let's build the type 2 version and report sales by the region that was valid on each sale date (standard SQL):

```sql
CREATE TABLE dim_store_scd2 (
    store_key  INT,
    store_id   INT,
    region     VARCHAR,
    valid_from DATE,
    valid_to   DATE,
    is_current BOOLEAN
);
INSERT INTO dim_store_scd2 VALUES
    (1, 101, 'West',    DATE '2025-01-01', DATE '9999-12-31', TRUE),
    (2, 102, 'West',    DATE '2025-01-01', DATE '9999-12-31', TRUE),
    (3, 103, 'East',    DATE '2025-01-01', DATE '2025-03-02', FALSE),
    (4, 103, 'Central', DATE '2025-03-03', DATE '9999-12-31', TRUE);

-- Each sale picks the store version that was valid on the sale date
SELECT d.region, SUM(s.amount) AS total_amount
FROM (SELECT DISTINCT * FROM sales) AS s
JOIN dim_store_scd2 AS d
    ON s.store_id = d.store_id
    AND s.sale_date BETWEEN d.valid_from AND d.valid_to
WHERE s.amount IS NOT NULL
GROUP BY d.region
ORDER BY total_amount DESC;
```

**Output:**

| region | total_amount |
|---|---|
| West | 2900.00 |
| East | 1240.00 |
| Central | 350.00 |

Store 103's sales on 2025-03-01 and 2025-03-02 (700.00 + 540.00) stay in East, where they happened. Only the 350.00 sale on 2025-03-03 counts for Central. With type 1, all 1,590.00 would jump to Central, and last week's East report would silently change. The far-future date `9999-12-31` marks the current row; so does `is_current = TRUE`.

> 🎯 **Interview tip:** When asked about SCD type 2, name the extra columns: a surrogate key, `valid_from`, `valid_to` and an `is_current` flag. Then explain the join: "the fact row joins to the dimension version whose date range contains the sale date."

## 7. Kimball vs Inmon, and BigQuery as a warehouse

There are two classic ways to build a warehouse. **Ralph Kimball's** approach is bottom-up: build star schemas for each business process (sales, stock) and connect them through shared dimensions, such as one store dimension used by both. **Bill Inmon's** approach is top-down: first build one fully normalized enterprise warehouse, then create data marts from it. Most modern teams lean toward Kimball-style star schemas.

**BigQuery** is Google Cloud's data warehouse. It is **serverless** (Google runs the machines for you) and stores tables in columnar form. Star schemas work well in it. BigQuery also handles wide, denormalized tables very well, and supports nested fields to avoid some joins. Its partitioning and clustering features cut the data each query scans. See [BigQuery fundamentals](../07_Google_Cloud_GCS_Dataproc_BigQuery/04_BigQuery_Fundamentals.md).

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "Data Warehousing" is in your skills list, and your pipeline delivers data "for downstream replenishment planning and reporting" through BigQuery.

- **Grain:** your curated output is aggregated to the daily store-SKU level: one row per store, per SKU, per day.
- **Facts and dimensions:** daily sales are the facts; store and product master data are the dimensions you join in, to add region and category.
- **Semi-additive measures:** inventory is a daily snapshot of on-hand stock, so it must never be summed across days.
- **Reporting tables:** in BigQuery, reporting tables are partitioned and clustered, and pre-aggregated tables save repeated work (see [Project: SQL and PySpark optimization](../13_Your_Projects_Explained/06_Project_SQL_And_PySpark_Optimization.md)).

## Quick recap

- OLTP systems run the business with small, fast transactions; OLAP systems analyze it with large queries.
- A data warehouse holds cleaned, integrated, historical data for analysis; a data mart serves one team.
- Fact tables hold measures; dimension tables hold the who, what, where and when.
- The grain is what one fact row means; decide it first, and never mix grains.
- Additive measures sum everywhere; semi-additive ones (like on-hand stock) never sum across time.
- A star schema links one fact table directly to flat dimensions; a snowflake schema normalizes the dimensions.
- Surrogate keys allow several versions of a row; SCD type 2 keeps full history with validity dates.

## Check yourself

**1. Give one OLTP and one OLAP example from retail, and say how their queries differ.**

<details>
<summary>Show answer</summary>

OLTP: the checkout system inserting one sale into MySQL; each query touches a few rows. OLAP: a BigQuery report of total sales per region for last year; each query scans millions of rows.

</details>

**2. What is the grain of a daily store-SKU sales table, and why must you decide it first?**

<details>
<summary>Show answer</summary>

One row per store, per SKU, per day. The grain decides which keys and measures belong in the table. If you mix grains, sums double-count and reports become wrong.

</details>

**3. Store 101 had 25 packets of milk on Monday and 25 on Tuesday. A report shows 50. What went wrong?**

<details>
<summary>Show answer</summary>

On-hand stock is semi-additive: it can be summed across stores for one day, but not across days. The report summed two snapshots of the same stock. It should show the latest value (25) or the average over the period.

</details>

**4. Why does SCD type 2 need a surrogate key?**

<details>
<summary>Show answer</summary>

Type 2 keeps several rows for the same store, one per version, so `store_id` is no longer unique. The surrogate key gives each version its own unique ID that fact rows can point to.

</details>

**5. Store 103 moved from East to Central on 2025-03-03. Under SCD type 1, what happens to last week's East sales report?**

<details>
<summary>Show answer</summary>

Type 1 overwrites the region, so all of store 103's past sales now appear under Central. Last week's East total silently drops, and history is lost. Type 2 avoids this by keeping the old version with its date range.

</details>

---
⬅️ Previous: [Storage formats, partitioning, lake and warehouse](04_Storage_Formats_Partitioning_Lake_And_Warehouse.md) · 🏠 [Group home](README.md) · ➡️ Next: [Data validation and data quality](06_Data_Validation_And_Data_Quality.md)
