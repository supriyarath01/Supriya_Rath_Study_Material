# Normalization, Transactions and Indexing

> **Group:** 04 · DBMS and Operating Systems · **Lesson 2 of 4** · **Study time:** about 35 minutes
>
> **You will learn:**
> - the insert, update and delete anomalies of a messy table, and how functional dependencies explain them
> - 1NF, 2NF, 3NF and BCNF step by step, and when to denormalize
> - transactions and ACID, with COMMIT, ROLLBACK and SAVEPOINT
> - concurrency problems, isolation levels, locks and database deadlocks
> - how a B-tree index works, clustered vs non-clustered indexes, and SQL vs NoSQL and CAP in brief

## 1. The big picture, in plain words

This lesson answers three questions every DBMS interview asks. How should tables be designed so each fact is stored once (**normalization**)? How does a database keep data correct when many changes happen at once (**transactions**)? And how does it find rows fast (**indexing**)?

## 2. Anomalies: why one big table goes wrong

Imagine all sales data in one wide table:

| sale_id | store_id | store_name | city | region | sku_id | product_name | unit_price | qty |
|---|---|---|---|---|---|---|---|---|
| 1 | 101 | Downtown | Pune | West | SKU001 | Milk 1L | 60.00 | 10 |
| 2 | 101 | Downtown | Pune | West | SKU002 | Bread | 40.00 | 5 |
| 5 | 101 | Downtown | Pune | West | SKU001 | Milk 1L | 60.00 | 12 |

Store and product details repeat on every sale. That causes three **anomalies** (problems when changing data):

- **Insert anomaly:** you cannot add a new store until it makes its first sale, because there is no row to put it in.
- **Update anomaly:** if store 101 moves, you must change its city on every one of its rows. Miss one, and the data disagrees with itself.
- **Delete anomaly:** if you delete the only sale of a product, you also lose the product's name and price.

A **functional dependency** (FD), written `X → Y`, means "if you know X, you know exactly one Y". Here: `sku_id → product_name, unit_price`, `store_id → store_name, city, region`, and `city → region`. The anomalies happen because these facts are stored next to columns they do not depend on.

> 💡 **Analogy:** Normalization is like splitting one messy notebook into separate, neat registers, so each fact is written once: one register for stores, one for products, one for sales.

## 3. Normal forms, step by step

Each **normal form** is a rule. A table in a higher normal form also meets all the lower ones.

**1NF (First Normal Form):** every cell holds one single (atomic) value, and there are no repeating groups.

| order_id | customer | skus |
|---|---|---|
| 1 | Asha | SKU001, SKU002 |

This breaks 1NF: one cell holds a list. You cannot easily count or join SKUs. Fix: one row per SKU (`order_id`, `customer`, `sku_id`).

**2NF:** 1NF, plus no **partial dependency**: no column may depend on only *part* of a composite key. In `order_lines (order_id, sku_id, qty, product_name)` the key is `(order_id, sku_id)`. `qty` needs both columns, but `product_name` depends only on `sku_id`. Fix: move `product_name` to `products (sku_id, product_name)`.

**3NF:** 2NF, plus no **transitive dependency**: a non-key column must not depend on another non-key column. In `stores (store_id, store_name, city, region)`, `store_id → city` and `city → region`, so `region` depends on the key only through `city`. Fix: `stores (store_id, store_name, city)` plus `cities (city, region)`. (The practice dataset keeps `region` in `stores` for simplicity.)

**BCNF (Boyce-Codd Normal Form):** a stricter 3NF: for every dependency `X → Y`, X must be a candidate key. It matters only in rare tables with overlapping candidate keys. Example: `store_shifts (store_id, shift, manager)`, where each store shift has one manager and each manager works at only one store. Then `manager → store_id`, but `manager` is not a candidate key, so the table is in 3NF but not BCNF. Fix: split it into `(manager, store_id)` and `(manager, shift)`.

> 🎯 **Interview tip:** A memorable summary: "Every non-key column must depend on the key (1NF), the whole key (2NF), and nothing but the key (3NF)." BCNF extends "nothing but the key" to every determinant.

### Denormalization

**Denormalization** means adding redundancy on purpose, for faster reads: for example, copying `region` into a daily sales summary so reports need no join. It suits data warehouses and reporting tables, where data is written once by a pipeline and read many times. Transaction systems stay normalized, because they change all day. See [Data warehousing and data modeling](../05_Data_Engineering_Concepts/05_Data_Warehousing_And_Data_Modeling.md).

## 4. Transactions and ACID

A **transaction** is a group of operations that must succeed or fail as one unit. Moving 5 litres of milk from store 101 to store 102 is two updates: subtract from 101 and add to 102. If only the first one happens, 5 litres vanish.

> 💡 **Analogy:** A transaction is a bank transfer: money leaves one account and reaches the other, or nothing happens at all.

Transactions guarantee four properties, known as **ACID**:

| Property | Meaning | In the stock transfer |
|---|---|---|
| **Atomicity** | All operations happen, or none do | Both updates are saved, or neither |
| **Consistency** | The database moves from one valid state to another; all rules hold | Total stock stays the same; no negative stock |
| **Isolation** | Running transactions do not see each other's half-done work | A report never sees milk "in the air" |
| **Durability** | Once committed, the change survives a crash | After COMMIT, a power cut cannot undo the transfer |

**COMMIT** saves the transaction's changes. **ROLLBACK** undoes them. A **SAVEPOINT** is a marker inside a transaction that lets you undo only the part after it:

```sql
START TRANSACTION;

UPDATE inventory SET on_hand_qty = on_hand_qty - 5
WHERE store_id = 101 AND sku_id = 'SKU001';
UPDATE inventory SET on_hand_qty = on_hand_qty + 5
WHERE store_id = 102 AND sku_id = 'SKU001';

SAVEPOINT transfer_done;

UPDATE inventory SET on_hand_qty = 0
WHERE store_id = 103;                        -- a mistake

ROLLBACK TO SAVEPOINT transfer_done;         -- undo only the mistake
COMMIT;                                      -- keep the transfer
```

After this runs, store 101's milk is 20 and store 102's milk is 35, while store 103's stock is unchanged (12 and 6). Databases achieve atomicity and durability with logs: they write each change to a log before applying it, so after a crash they can redo committed work and undo the rest.

## 5. Concurrency problems

When transactions run at the same time, four classic problems can occur:

| Problem | What happens | Retail example |
|---|---|---|
| **Dirty read** | T2 reads T1's change before T1 commits, then T1 rolls back | A report reads milk stock as 20 during a transfer that is then cancelled |
| **Non-repeatable read** | T1 reads the same row twice and gets different values, because T2 committed a change in between | A replenishment job reads store 101's milk as 25, later as 20, in one run |
| **Phantom read** | T1 runs the same query twice and new rows appear, inserted by T2 | A count of sales for 2025-03-03 returns 4, then 5 after a late sale arrives |
| **Lost update** | Two transactions read the same value and both write, so one change is overwritten | Two clerks read stock 25; one sells 2 (writes 23), the other receives 10 (writes 35); the sale is lost |

Avoid lost updates with atomic updates (`SET on_hand_qty = on_hand_qty - 2`) or by locking the row while you work on it (`SELECT ... FOR UPDATE`).

## 6. Isolation levels

An **isolation level** sets how much one transaction can see of others. Higher levels prevent more problems but allow less parallel work.

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ (**MySQL InnoDB default**) | Prevented | Prevented | Possible by the SQL standard; InnoDB prevents most cases |
| SERIALIZABLE | Prevented | Prevented | Prevented |

InnoDB gives each transaction a consistent snapshot of the data for ordinary reads (this is called **MVCC**, multi-version concurrency control), and it locks gaps between rows for locking reads. That is why its REPEATABLE READ also blocks most phantoms. You can change the level with `SET TRANSACTION ISOLATION LEVEL READ COMMITTED;`.

> 📌 **Remember:** MySQL InnoDB's default isolation level is REPEATABLE READ. Many other databases, such as PostgreSQL and SQL Server, default to READ COMMITTED.

## 7. Locks and database deadlocks

A **lock** stops other transactions from using data in a conflicting way.

| | Another holds a shared lock | Another holds an exclusive lock |
|---|---|---|
| You request a **shared (S) lock**, for reading | Granted: many readers can share | Wait |
| You request an **exclusive (X) lock**, for writing | Wait | Wait |

**Row-level locks** (InnoDB) lock only the rows being changed, so many transactions can work on different rows at once. **Table-level locks** (MyISAM) lock the whole table, which is simpler but blocks everyone.

A **deadlock** happens when two transactions each hold a lock the other needs. The sequence diagram shows two transfers that lock the same rows in opposite order.

```mermaid
sequenceDiagram
    participant T1 as Transaction 1
    participant DB as Database
    participant T2 as Transaction 2
    T1->>DB: Lock store 101 row
    T2->>DB: Lock store 102 row
    T1->>DB: Request store 102 row, wait
    T2->>DB: Request store 101 row, wait
    DB-->>T2: Deadlock found, roll back T2
    DB-->>T1: Lock granted, continue
```

> 💡 **Analogy:** A deadlock is two cars on a narrow bridge, each waiting for the other to reverse.

InnoDB detects deadlocks automatically and rolls back one transaction with error 1213 ("Deadlock found when trying to get lock; try restarting transaction"). To reduce deadlocks, always lock rows in the same order (for example, lower store_id first), keep transactions short, and retry the rolled-back transaction.

## 8. Indexes: the B-tree idea

An **index** is a separate structure that lets the database find rows without reading the whole table, like the index at the back of a book. Most databases use a **B-tree**: a balanced tree of sorted pages. The diagram shows a tiny one built on `sale_id`.

```mermaid
flowchart TD
    R["Root page<br/>split points 1000 and 2000"] --> A["Leaf page<br/>keys 1 to 999"]
    R --> B["Leaf page<br/>keys 1000 to 1999"]
    R --> C["Leaf page<br/>keys 2000 and above"]
```

To find sale 1500, the database reads the root, sees that 1500 lies between 1000 and 2000, and goes straight to the middle leaf. Real B-trees have hundreds of keys per page, so even millions of rows need only 3 or 4 page reads. Because the keys are sorted, B-trees also handle ranges (`BETWEEN`) and `ORDER BY` well.

| | Clustered index | Non-clustered (secondary) index |
|---|---|---|
| What it is | The table itself, stored in index order | A separate structure that points to rows |
| How many per table | One | Many |
| In MySQL InnoDB | The primary key | Stores the indexed columns plus the primary key value |

| Pros of indexes | Cons of indexes |
|---|---|
| Fast lookups, joins, ranges and sorts | Every INSERT, UPDATE and DELETE must also update each index |
| Can make a query read only the index (covering index) | Extra disk space and memory |

How to use indexes well (EXPLAIN, composite indexes, sargable filters) is in [Query performance and optimization](../03_SQL_and_MySQL/07_Query_Performance_And_Optimization.md).

## 9. SQL vs NoSQL, and the CAP theorem (in brief)

| | SQL (relational) | NoSQL |
|---|---|---|
| Data model | Tables with a fixed schema | Documents, key-value pairs, wide columns or graphs |
| Schema | Defined before writing | Flexible, often per record |
| Scaling | Mostly a bigger server, plus read replicas | Built to spread across many servers |
| Transactions | Full ACID | Often weaker, tuned for speed and scale |
| Examples | MySQL, PostgreSQL | MongoDB, Cassandra, Redis |

The **CAP theorem** says a distributed database cannot fully guarantee all three at once: **Consistency** (every read sees the latest write), **Availability** (every request gets an answer) and **Partition tolerance** (it keeps working when the network between servers breaks). Network breaks cannot be avoided, so during one a system must choose: stay consistent and refuse some requests, or stay available and risk returning old data. A bank balance needs consistency; a product-recommendations list can live with slightly old data.

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "CS Fundamentals: Operating Systems, Database Management Systems (DBMS)"

These ideas appear in your work every day. Your MCA project saved each order and its order items in one transaction, so an order was never half-saved. Your validation scripts check that business keys are unique, which normalized designs depend on. And the pre-aggregated reporting tables in your BigQuery work are a form of denormalization: built for fast reads, not for frequent updates.

## Quick recap

- One wide table causes insert, update and delete anomalies; functional dependencies (`X → Y`) show why.
- 1NF: atomic values. 2NF: no partial dependency. 3NF: no transitive dependency. BCNF: every determinant is a candidate key.
- Denormalize on purpose for read-heavy reporting tables.
- A transaction is all-or-nothing; ACID = atomicity, consistency, isolation, durability; SAVEPOINT allows partial rollback.
- Concurrency problems: dirty read, non-repeatable read, phantom read, lost update.
- Isolation levels trade safety for parallel work; InnoDB defaults to REPEATABLE READ.
- Shared locks allow many readers; exclusive locks allow one writer; InnoDB detects deadlocks and rolls one back.
- A B-tree index finds rows in a few page reads; InnoDB's clustered index is the primary key.

## Check yourself

**1. A table has key `(order_id, sku_id)` and a column `product_name`. Which normal form does it break, and how do you fix it?**

<details>
<summary>Show answer</summary>

2NF. `product_name` depends only on `sku_id`, which is part of the key (a partial dependency). Move it to a `products` table keyed by `sku_id`.

</details>

**2. Explain ACID with the example of moving stock between two stores.**

<details>
<summary>Show answer</summary>

Atomicity: both updates happen or neither. Consistency: total stock stays the same and no rule is broken. Isolation: no one sees the stock half moved. Durability: after COMMIT, the transfer survives a crash.

</details>

**3. What is the difference between a non-repeatable read and a phantom read?**

<details>
<summary>Show answer</summary>

A non-repeatable read is when the same row returns a different value the second time you read it. A phantom read is when the same query returns new rows the second time, because another transaction inserted them.

</details>

**4. Two transactions lock store 101 and store 102 in opposite order and get stuck. What is this, and how do you prevent it?**

<details>
<summary>Show answer</summary>

A deadlock. InnoDB detects it and rolls one transaction back. Prevent it by locking rows in the same order in every transaction, keeping transactions short, and retrying when a deadlock error occurs.

</details>

**5. What is the difference between a clustered and a non-clustered index?**

<details>
<summary>Show answer</summary>

A clustered index stores the table rows themselves in index order, so a table has only one (in InnoDB, the primary key). A non-clustered index is a separate structure that points to the rows; a table can have many.

</details>

---
⬅️ Previous: [DBMS fundamentals and keys](01_DBMS_Fundamentals_And_Keys.md) · 🏠 [Group home](README.md) · ➡️ Next: [Operating system essentials](03_Operating_System_Essentials.md)
