# Tables, Data Types and First Queries

> **Group:** 03 · SQL and MySQL · **Lesson 1 of 8** · **Study time:** about 35 minutes
>
> **You will learn:**
> - what databases, tables, rows and columns are, and how to run SQL on the practice data
> - the main data types, and why `DECIMAL` is exact while `FLOAT` and `DOUBLE` are not
> - the five families of SQL commands (DDL, DML, DQL, DCL, TCL)
> - how to create tables with constraints, and how to insert, update and delete rows
> - how to write `SELECT` queries with filters, sorting, `DISTINCT`, aliases and `CASE WHEN`

## 1. The big picture, in plain words

A **database** is an organized collection of data that a program, the **database management system (DBMS)**, stores and protects. A **relational database** keeps data in **tables**. A table has **columns** (the fields every entry must fill, like `store_id` or `city`) and **rows** (one entry each, like one store). MySQL, BigQuery and PostgreSQL are all relational systems.

**SQL** (Structured Query Language) is the language you use to create tables, change data and ask questions of it. You describe *what* you want, and the database works out *how* to get it.

> 💡 **Analogy:** A database is like a school office cupboard full of registers. Each register is a table: one for students, one for fees. Each line in a register is a row, and each printed heading is a column that every line must fill.

### How to run the queries in this group

You have two options:

- **MySQL:** create the database `retail_db` and the tables in section 4, then load the CSV files as shown in [MySQL essentials](08_MySQL_Essentials.md).
- **DuckDB** (quickest): a small SQL engine inside Python. Run this from the `00_Start_Here` folder, then pass any query to `con.execute(...)`.

```python
import duckdb

con = duckdb.connect()
for name in ["stores", "products", "sales", "inventory", "forecast"]:
    con.execute(f"CREATE TABLE {name} AS SELECT * FROM 'sample_data/{name}.csv'")

print(con.execute("SELECT COUNT(*) AS raw_rows, SUM(amount) AS raw_total FROM sales").fetchall())
```

**Output:**

```text
[(12, 5150.0)]
```

Query outputs in this group are shown the way MySQL prints them, with `amount` stored as `DECIMAL(10,2)`. DuckDB guesses the types from the CSV files, so it may print `5150.0` where MySQL prints `5150.00`. The values are the same.

## 2. Data types

Every column has a **data type** that decides what values it can hold.

| Type | Holds | Example |
|---|---|---|
| `INT` | Whole numbers up to about 2.1 billion | `store_id`, `qty` |
| `BIGINT` | Very large whole numbers | Row counts, IDs in huge tables |
| `DECIMAL(p,s)` | **Exact** numbers: `p` digits in total, `s` after the point | `amount DECIMAL(10,2)` → up to 99,999,999.99 |
| `FLOAT` / `DOUBLE` | **Approximate** numbers stored in binary | Scientific measurements |
| `VARCHAR(n)` | Text of variable length, up to `n` characters | `store_name VARCHAR(50)` |
| `CHAR(n)` | Text of fixed length, padded to `n` | Codes that always have the same length |
| `DATE` | A calendar date | `2025-03-01` |
| `DATETIME` / `TIMESTAMP` | Date and time; MySQL converts `TIMESTAMP` to UTC for storage | `2025-03-01 02:00:00` |
| `BOOLEAN` | True or false; in MySQL it is really `TINYINT(1)` (1 or 0) | `is_active` |

**Exact vs approximate** is the most important line. A `DOUBLE` stores numbers in binary, so most decimal fractions are slightly off:

```sql
SELECT
    CAST(0.1 AS DOUBLE) + CAST(0.2 AS DOUBLE)                 AS double_sum,
    CAST(0.1 AS DECIMAL(10,2)) + CAST(0.2 AS DECIMAL(10,2))   AS decimal_sum;
```

**Output:**

| double_sum | decimal_sum |
|---|---|
| 0.30000000000000004 | 0.30 |

> 📌 **Remember:** Use `DECIMAL` for money and any business value that must be exact. Use `FLOAT`/`DOUBLE` only where tiny errors do not matter. In BigQuery, the exact type is called `NUMERIC`.

## 3. The five families of SQL commands

SQL commands fall into five groups. Interviewers often ask you to name them.

```mermaid
flowchart LR
    A["SQL commands"] --> B["DDL<br/>CREATE, ALTER,<br/>DROP, TRUNCATE"]
    A --> C["DML<br/>INSERT, UPDATE,<br/>DELETE"]
    A --> D["DQL<br/>SELECT"]
    A --> E["DCL<br/>GRANT, REVOKE"]
    A --> F["TCL<br/>COMMIT, ROLLBACK,<br/>SAVEPOINT"]
```

| Family | Stands for | What it does |
|---|---|---|
| DDL | Data Definition Language | Creates and changes the *structure* (tables, columns) |
| DML | Data Manipulation Language | Adds, changes and removes *rows* |
| DQL | Data Query Language | Reads data |
| DCL | Data Control Language | Gives and takes away permissions |
| TCL | Transaction Control Language | Saves or undoes a group of changes together |

## 4. Creating tables with constraints

A **constraint** is a rule the database enforces on every row. Bad data is stopped at the door.

| Constraint | Rule |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row; never NULL; one per table (it can span several columns) |
| `FOREIGN KEY` | A value must exist in another table's key (no orphans) |
| `NOT NULL` | The column must have a value |
| `UNIQUE` | No two rows may share the value |
| `CHECK` | The value must pass a test, like `unit_price > 0` (enforced in MySQL 8.0.16 and later) |
| `DEFAULT` | The value used when an insert does not give one |

Here are the practice tables in MySQL. `stores` and `products` are **master data** (reference lists that change rarely).

```sql
CREATE TABLE stores (
    store_id    INT           PRIMARY KEY,
    store_name  VARCHAR(50)   NOT NULL,
    city        VARCHAR(50)   NOT NULL,
    region      VARCHAR(20)   NOT NULL
);

CREATE TABLE products (
    sku_id        VARCHAR(10)    PRIMARY KEY,
    product_name  VARCHAR(100)   NOT NULL UNIQUE,
    category      VARCHAR(30)    NOT NULL,
    unit_price    DECIMAL(10,2)  NOT NULL CHECK (unit_price > 0)
);

CREATE TABLE inventory (
    snapshot_date  DATE          NOT NULL,
    store_id       INT           NOT NULL,
    sku_id         VARCHAR(10)   NOT NULL,
    on_hand_qty    INT           NOT NULL DEFAULT 0 CHECK (on_hand_qty >= 0),
    PRIMARY KEY (snapshot_date, store_id, sku_id),
    FOREIGN KEY (store_id) REFERENCES stores (store_id),
    FOREIGN KEY (sku_id) REFERENCES products (sku_id)
);
```

`inventory` has a **composite primary key**: one row per date, store and SKU. Its foreign keys make sure every row points to a real store and a real product.

The `sales` table is different. It receives the **raw** daily file, which can contain duplicates, missing values and unknown stores. If it had a primary key and foreign keys, the bad rows could not even land, and you could not find and report them. So the raw table is kept loose, and checks happen after loading.

```sql
CREATE TABLE sales (
    sale_id    INT            NOT NULL,
    sale_date  DATE           NOT NULL,
    store_id   INT            NOT NULL,
    sku_id     VARCHAR(10)    NOT NULL,
    qty        INT,
    amount     DECIMAL(10,2)
);
```

The `forecast` table follows the same pattern as `inventory`, with `forecast_qty` and `safety_stock_qty` stored as `DECIMAL(20,12)` to keep their long decimals exact.

Now watch the constraints work. We try to add stock for store 999, which does not exist, and then a negative quantity:

```sql
INSERT INTO inventory (snapshot_date, store_id, sku_id, on_hand_qty)
VALUES ('2025-03-03', 999, 'SKU001', 5);

INSERT INTO inventory (snapshot_date, store_id, sku_id, on_hand_qty)
VALUES ('2025-03-03', 102, 'SKU001', -5);
```

**Example output (yours may look slightly different):**

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`retail_db`.`inventory`, CONSTRAINT `inventory_ibfk_1` FOREIGN KEY (`store_id`) REFERENCES `stores` (`store_id`))
ERROR 3819 (HY000): Check constraint 'inventory_chk_1' is violated.
```

## 5. Changing data: INSERT, UPDATE, DELETE

```sql
INSERT INTO stores (store_id, store_name, city, region)
VALUES (104, 'Hillview', 'Nagpur', 'West');

UPDATE stores
SET city = 'Nashik'
WHERE store_id = 104;

DELETE FROM stores
WHERE store_id = 104;
```

After these three statements, the new store was added, changed, and removed again, so `stores` is back to its 3 rows.

> ⚠️ **Common mistake:** Running `UPDATE` or `DELETE` without a `WHERE` clause. It changes or removes **every** row. Write the `WHERE` first, test it with a `SELECT`, then change `SELECT` into `UPDATE` or `DELETE`. MySQL Workbench's "safe updates" mode blocks updates without a key in `WHERE` for this reason.

## 6. Reading data: SELECT and WHERE

`SELECT` chooses columns, `FROM` names the table, and `WHERE` keeps only the rows that pass a condition. `ORDER BY` sorts the result. Without it, the database may return rows in any order.

```sql
SELECT sale_id, sale_date, store_id, amount
FROM sales
WHERE sale_date = '2025-03-01'
  AND amount >= 500
ORDER BY sale_id;
```

**Output:**

| sale_id | sale_date | store_id | amount |
|---|---|---|---|
| 1 | 2025-03-01 | 101 | 600.00 |
| 4 | 2025-03-01 | 103 | 700.00 |

The main operators in `WHERE`:

| Operator | Meaning | Example |
|---|---|---|
| `=`, `<>` (or `!=`), `>`, `<`, `>=`, `<=` | Compare | `amount >= 500` |
| `AND`, `OR`, `NOT` | Combine conditions | `NOT (category = 'Dairy' OR unit_price > 300)` |
| `IN (...)` | Matches any value in a list | `store_id IN (102, 103)` |
| `BETWEEN a AND b` | In a range, **both ends included** | `sale_date BETWEEN '2025-03-02' AND '2025-03-03'` |
| `LIKE` | Text pattern: `%` = any characters, `_` = one character | `product_name LIKE '%kg'` |
| `IS NULL`, `IS NOT NULL` | Missing or present | `qty IS NULL` |

```sql
SELECT sale_id, sale_date, store_id, sku_id
FROM sales
WHERE store_id IN (102, 103)
  AND sale_date BETWEEN '2025-03-02' AND '2025-03-03'
ORDER BY sale_id;
```

**Output:**

| sale_id | sale_date | store_id | sku_id |
|---|---|---|---|
| 6 | 2025-03-02 | 102 | SKU003 |
| 7 | 2025-03-02 | 103 | SKU005 |
| 7 | 2025-03-02 | 103 | SKU005 |
| 9 | 2025-03-03 | 102 | SKU001 |
| 10 | 2025-03-03 | 103 | SKU004 |

Notice sale_id 7 twice: the raw file contains that row twice. You will remove it later in this group.

### NULL needs IS NULL

**NULL** means "unknown" or "missing". It is not zero and not an empty string. Any comparison with NULL, even `NULL = NULL`, gives *unknown*, which `WHERE` treats as false.

```sql
SELECT sale_id, qty, amount
FROM sales
WHERE qty IS NULL;
```

**Output:**

| sale_id | qty | amount |
|---|---|---|
| 8 | NULL | NULL |

If you write `WHERE qty = NULL` instead, you get **no rows at all**, with no error. Always use `IS NULL` and `IS NOT NULL`.

## 7. Sorting, limiting, DISTINCT and aliases

- `ORDER BY amount DESC` sorts from largest to smallest (`ASC`, the default, is smallest first).
- `LIMIT 3` keeps only the first 3 rows of the result.
- An **alias** gives a column or table a new name with `AS`.
- `DISTINCT` removes repeated rows from the result.

```sql
SELECT sale_id, store_id, amount AS sale_amount
FROM sales
ORDER BY amount DESC
LIMIT 3;
```

**Output:**

| sale_id | store_id | sale_amount |
|---|---|---|
| 5 | 101 | 720.00 |
| 4 | 103 | 700.00 |
| 1 | 101 | 600.00 |

```sql
SELECT DISTINCT store_id
FROM sales
ORDER BY store_id;
```

**Output:**

| store_id |
|---|
| 101 |
| 102 |
| 103 |
| 999 |

Store 999 is not in the store master list. It is an **orphan**: a row that points to something that does not exist. You will find such rows with joins in lesson 3.

> ⚠️ **Common mistake:** Expecting the same NULL position everywhere. MySQL puts NULLs first in an ascending sort and last in a descending sort. Other databases may differ, so write `ORDER BY qty IS NULL, qty` in MySQL when you want NULLs last.

## 8. CASE WHEN: if-then logic inside a query

**`CASE WHEN`** returns a value based on conditions, checked from top to bottom. The first true condition wins.

```sql
SELECT
    sale_id,
    amount,
    CASE
        WHEN amount IS NULL THEN 'unknown'
        WHEN amount >= 600 THEN 'large'
        WHEN amount >= 300 THEN 'medium'
        ELSE 'small'
    END AS sale_size
FROM sales
WHERE sale_date = '2025-03-03'
ORDER BY sale_id;
```

**Output:**

| sale_id | amount | sale_size |
|---|---|---|
| 8 | NULL | unknown |
| 9 | 540.00 | medium |
| 10 | 350.00 | medium |
| 11 | 120.00 | small |

The NULL check comes first on purpose. Without it, the NULL amount would fail every test and fall into `'small'`, which is wrong.

## 9. DELETE vs TRUNCATE vs DROP

| | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| Family | DML | DDL | DDL |
| Removes | Rows you choose (`WHERE`), or all rows | All rows | The whole table: rows and structure |
| Table still exists? | Yes | Yes | No |
| Speed on big tables | Slow: row by row | Fast | Fast |
| Can be rolled back (MySQL InnoDB) | Yes, inside a transaction | No: it commits at once | No |
| `AUTO_INCREMENT` counter | Keeps counting | Resets | Gone |

> 🎯 **Interview tip:** A crisp answer: "DELETE removes chosen rows and can be rolled back. TRUNCATE quickly empties the whole table and keeps its structure. DROP removes the table itself."

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Languages: Python, SQL, Java" and "Cloud & Databases: ... BigQuery, MySQL"

Everything in this lesson is the base of the SQL you write daily: in MySQL, and in BigQuery for your validation scripts. Data types matter on your CV too. Your Precision Truncate work kept safety stock values as exact 2-decimal business values, which is why `DECIMAL` vs `DOUBLE` is a question you should answer with confidence.

## Quick recap

- A relational database stores tables of rows and columns; SQL describes *what* you want.
- `DECIMAL` is exact; `FLOAT`/`DOUBLE` are approximate. Money and business values use `DECIMAL`.
- The five command families: DDL (structure), DML (rows), DQL (read), DCL (permissions), TCL (transactions).
- Constraints (PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK, DEFAULT) stop bad data at the door.
- Raw landing tables are often kept loose, so bad rows can land, be found and be reported.
- Use `IS NULL`, never `= NULL`; `BETWEEN` includes both ends; `ORDER BY` is the only way to guarantee order.
- `CASE WHEN` adds if-then logic; check NULL first.
- DELETE removes chosen rows; TRUNCATE empties the table; DROP removes the table.

## Check yourself

**1. Why should an `amount` column be `DECIMAL(10,2)` and not `DOUBLE`?**

<details>
<summary>Show answer</summary>

`DECIMAL` stores exact decimal values, so money adds up correctly. `DOUBLE` is a binary approximation: `0.1 + 0.2` gives `0.30000000000000004`, and such small errors add up in totals and comparisons.

</details>

**2. What does `WHERE qty = NULL` return on the sales table, and why?**

<details>
<summary>Show answer</summary>

No rows. Any comparison with NULL gives "unknown", which `WHERE` treats as false. Use `WHERE qty IS NULL` to find sale_id 8.

</details>

**3. Why does the raw `sales` table have no primary key and no foreign keys?**

<details>
<summary>Show answer</summary>

The raw file contains a duplicate row and an unknown store. With those constraints, the bad rows would be rejected at load time and nobody could see or report them. The raw table is kept loose, and validation happens after loading.

</details>

**4. Write a query that lists products whose name ends in "kg".**

<details>
<summary>Show answer</summary>

```sql
SELECT sku_id, product_name
FROM products
WHERE product_name LIKE '%kg';
```

It returns SKU004 (Rice 5kg) and SKU005 (Apples 1kg).

</details>

**5. What is the difference between DELETE, TRUNCATE and DROP?**

<details>
<summary>Show answer</summary>

DELETE removes chosen rows (or all rows) and can be rolled back inside a transaction. TRUNCATE quickly removes all rows but keeps the table. DROP removes the whole table, structure included.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Aggregations and GROUP BY](02_Aggregations_And_Group_By.md)
