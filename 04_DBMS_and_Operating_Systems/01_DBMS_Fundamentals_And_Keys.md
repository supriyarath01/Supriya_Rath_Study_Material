# DBMS Fundamentals and Keys

> **Group:** 04 · DBMS and Operating Systems · **Lesson 1 of 4** · **Study time:** about 25 minutes
>
> **You will learn:**
> - the difference between data and information, and why databases replaced plain files
> - what a DBMS and an RDBMS are, and the difference between a schema and an instance
> - the three-level architecture of a database, in brief
> - how to draw an ER model with entities, attributes, relationships and cardinality
> - every kind of key (super, candidate, primary, alternate, foreign, composite, surrogate) and the integrity rules they enforce

## 1. The big picture, in plain words

**Data** is raw facts: `101`, `SKU001`, `25`. **Information** is data with meaning, ready for a decision: "Store 101 has 25 litres of milk, enough for about two days." Turning data into information needs the data to be stored safely, kept correct, and easy to query.

A **database** is an organized collection of related data. A **DBMS** (Database Management System) is the software that stores the data, answers queries, controls who can see what, and protects the data from crashes and conflicting changes. MySQL is a DBMS.

> 💡 **Analogy:** Data is a heap of loose receipts in a drawer. A DBMS is a careful office clerk who files every receipt in the right register, refuses forms with missing fields, lets several people look things up at once, and keeps a backup copy in the safe.

## 2. Why not just use files?

Before databases, programs kept data in their own files. That causes problems that every DBMS was built to solve:

| Problem with plain files | Retail example | How a DBMS solves it |
|---|---|---|
| **Redundancy**: the same fact stored many times | Store 101's city copied into every sales file | Store each fact once and link it by key |
| **Inconsistency**: copies disagree | One file says Pune, another says Mumbai | One copy, so no disagreement |
| **Hard to query** | A new program for every question | SQL answers new questions at once |
| **No integrity rules** | A sale for store 999, which does not exist | Constraints reject bad rows |
| **Unsafe concurrent access** | Two clerks change the same stock count at once | Transactions and locks |
| **No security** | Anyone who opens the file sees everything | Users, roles and privileges |
| **Poor crash recovery** | Power cut in the middle of writing a file | Logs restore a consistent state |

## 3. DBMS vs RDBMS, schema vs instance

An **RDBMS** (Relational DBMS) is a DBMS that stores data in **tables** (also called **relations**) and links them with keys. You query it with SQL. MySQL, PostgreSQL, Oracle and SQL Server are RDBMSs, and BigQuery is a relational data warehouse.

| | DBMS (general) | RDBMS |
|---|---|---|
| Data model | Any: files, hierarchies, documents, key-value | Tables of rows and columns |
| Relationships | Often handled by the application | Enforced with primary and foreign keys |
| Query language | Varies | SQL |
| Examples | Older file-based systems, many NoSQL stores | MySQL, PostgreSQL, Oracle |

The **schema** is the structure of a database: its tables, columns, types and constraints. It changes rarely. An **instance** (or **state**) is the data stored at one moment. It changes with every insert.

> 💡 **Analogy:** The schema is a printed blank form. The instance is the pile of filled-in forms in the drawer today.

## 4. The three-level architecture (in brief)

A DBMS separates how different people see the data. The diagram shows the three levels, from users at the top to disk at the bottom.

```mermaid
flowchart TD
    A["External level<br/>views for each user group"] --> B["Conceptual level<br/>all tables, columns, relationships"]
    B --> C["Internal level<br/>files, pages, indexes on disk"]
```

- **External level:** what one user group sees, for example a view with only store totals for the finance team.
- **Conceptual (logical) level:** the full design: every table, column, key and relationship.
- **Internal (physical) level:** how the data is really stored: files, pages and indexes.

This separation gives **data independence**. You can add an index (internal change) without changing any query, and you can add a column (conceptual change) without breaking views that do not use it.

## 5. The ER model

Before creating tables, designers draw an **ER (Entity-Relationship) model**:

- An **entity** is a thing you store data about: a store, a product, a sale.
- An **attribute** is a property of an entity: `city`, `unit_price`. Attributes can be **simple** (`city`), **composite** (an address made of street, city and PIN code), **derived** (computed from others, like `amount = qty × unit_price`) or **multi-valued** (several phone numbers for one store).
- A **relationship** connects entities: a store *records* sales.
- **Cardinality** says how many of one entity relate to another:

| Cardinality | Meaning | Example |
|---|---|---|
| 1:1 (one-to-one) | One A has at most one B | One store has one store manager account |
| 1:N (one-to-many) | One A has many B; each B has one A | One store has many sales; each sale belongs to one store |
| M:N (many-to-many) | Many A relate to many B | Stores sell many products; each product sells in many stores |

The diagram shows the practice dataset as an ER model. `||--o{` means "exactly one on this side, zero or many on the other".

```mermaid
erDiagram
    STORES ||--o{ SALES : "records"
    PRODUCTS ||--o{ SALES : "sold as"
    STORES ||--o{ INVENTORY : "holds"
    PRODUCTS ||--o{ INVENTORY : "counted as"
    STORES {
        int store_id PK
        string store_name
        string city
        string region
    }
    PRODUCTS {
        string sku_id PK
        string product_name
        string category
        decimal unit_price
    }
    SALES {
        int sale_id
        date sale_date
        int store_id FK
        string sku_id FK
        int qty
        decimal amount
    }
    INVENTORY {
        date snapshot_date PK
        int store_id PK
        string sku_id PK
        int on_hand_qty
    }
```

Stores and products have an **M:N** relationship. A relational database cannot store M:N directly, so it uses a table in the middle, called a **junction table** (or associative table). Here `SALES` and `INVENTORY` play that role: each row links one store to one product. `FORECAST` follows the same pattern as `INVENTORY`.

## 6. Keys

A **key** is a set of one or more columns that identifies rows. Interviewers love this list, so learn it with the dataset:

| Key | Definition | Example in the dataset |
|---|---|---|
| **Super key** | Any set of columns that uniquely identifies a row | `{store_id}`, and also `{store_id, city}` |
| **Candidate key** | A *minimal* super key: remove any column and it stops being unique | `{store_id}`; in `products`, both `{sku_id}` and `{product_name}` |
| **Primary key** | The one candidate key chosen to identify rows; never NULL | `products.sku_id` |
| **Alternate key** | A candidate key that was not chosen as primary | `products.product_name` (kept unique) |
| **Foreign key** | Columns that must match a key in another table | `inventory.store_id` → `stores.store_id` |
| **Composite key** | A key made of two or more columns | `inventory (snapshot_date, store_id, sku_id)` |
| **Natural key** | A key with business meaning, from the real world | `sku_id`, `sale_id` from the store system |
| **Surrogate key** | A meaningless ID made by the system | An `AUTO_INCREMENT` column like `sale_key` |

The diagram shows how the first four relate: every candidate key is a super key, and one candidate key becomes the primary key.

```mermaid
flowchart LR
    A["Super keys<br/>any unique column set"] -->|"keep the minimal ones"| B["Candidate keys"]
    B -->|"choose one"| C["Primary key"]
    B -->|"the others"| D["Alternate keys"]
```

Is a column really a key? Test it with SQL. Here we check whether `sale_id` is unique in the raw sales data:

```sql
SELECT sale_id, COUNT(*) AS copies
FROM sales
GROUP BY sale_id
HAVING COUNT(*) > 1;
```

**Output:**

| sale_id | copies |
|---|---|
| 7 | 2 |

So `sale_id` is meant to be a key, but the raw data breaks it: the same sale arrived twice. That is why the raw table has no primary key and the pipeline removes duplicates before loading clean tables.

**Natural vs surrogate keys.** Natural keys are easy to understand, but they come from outside systems and can change or repeat across sources. Surrogate keys never change and are small and fast to join, but they mean nothing to business users. Data warehouses usually add surrogate keys to dimension tables; see [Data warehousing and data modeling](../05_Data_Engineering_Concepts/05_Data_Warehousing_And_Data_Modeling.md).

> 🎯 **Interview tip:** A crisp chain to say: "A super key is any unique set of columns. A candidate key is a minimal super key. The primary key is the candidate key we pick; the rest are alternate keys. A foreign key points to a key in another table."

## 7. Integrity constraints

**Integrity constraints** are rules that keep data correct. A DBMS enforces them on every change.

| Constraint type | Rule | SQL tool |
|---|---|---|
| **Domain integrity** | Each value has the right type and range | Data types, `CHECK (unit_price > 0)`, `NOT NULL` |
| **Entity integrity** | Every row is identifiable: the primary key is unique and never NULL | `PRIMARY KEY` |
| **Referential integrity** | A foreign key value must exist in the referenced table | `FOREIGN KEY ... REFERENCES` |
| **Key constraint** | Candidate keys stay unique | `UNIQUE` |

The sale from store 999 breaks referential integrity. A clean table with a foreign key would reject it; the pipeline instead puts it in quarantine with a reason. How to write these constraints in SQL is in [Tables, data types and first queries](../03_SQL_and_MySQL/01_Tables_Data_Types_And_First_Queries.md).

> 📌 **Remember:** Entity integrity = primary key unique and not NULL. Referential integrity = every foreign key value exists in the parent table.

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "CS Fundamentals: Operating Systems, Database Management Systems (DBMS)"

DBMS is a core MCA subject, so interviewers expect clear definitions. It also connects to your daily work. Your BigQuery validation scripts check entity integrity (no duplicate business keys, no NULL keys) and referential integrity (every store in the output exists in the store master list). Your Java project's database (customers, menu items, orders, order items) is a small ER model with 1:N relationships and a junction table, as you will see in [Project: Online Food Ordering System](../11_Java/04_Your_Project_Online_Food_Ordering_System.md).

## Quick recap

- Data is raw facts; information is data with meaning for a decision.
- A DBMS fixes the problems of plain files: redundancy, inconsistency, weak security, no integrity rules, unsafe sharing, poor recovery.
- An RDBMS stores tables linked by keys and is queried with SQL.
- The schema is the structure; an instance is the data at one moment.
- Three levels (external, conceptual, internal) give data independence.
- ER models show entities, attributes, relationships and cardinality (1:1, 1:N, M:N); M:N needs a junction table.
- Candidate keys are minimal super keys; one becomes the primary key, the rest are alternate keys. Foreign keys link tables, composite keys use several columns, and surrogate keys are system IDs.
- Integrity constraints: domain, entity, referential and key.

## Check yourself

**1. What is the difference between a candidate key and a super key?**

<details>
<summary>Show answer</summary>

Both uniquely identify rows. A candidate key is minimal: if you remove any column, it is no longer unique. A super key may contain extra columns, like `{store_id, city}`.

</details>

**2. Stores sell many products and products sell in many stores. How do you store this relationship?**

<details>
<summary>Show answer</summary>

With a junction table that has a foreign key to each side, such as `inventory (snapshot_date, store_id, sku_id, on_hand_qty)`. Each row links one store to one product.

</details>

**3. What is the difference between a schema and an instance?**

<details>
<summary>Show answer</summary>

The schema is the structure (tables, columns, types, constraints) and rarely changes. An instance is the actual data at one moment and changes with every insert, update or delete.

</details>

**4. A sale has store_id 999, which is not in `stores`. Which integrity rule does it break?**

<details>
<summary>Show answer</summary>

Referential integrity: a foreign key value must exist in the referenced (parent) table.

</details>

**5. Give one advantage and one disadvantage of a surrogate key.**

<details>
<summary>Show answer</summary>

Advantage: it never changes and is small and fast to join. Disadvantage: it has no business meaning, so you still need the natural key to find a row by its real-world ID.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [Normalization, transactions and indexing](02_Normalization_Transactions_And_Indexing.md)
