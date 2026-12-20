# MySQL Essentials

> **Group:** 03 · SQL and MySQL · **Lesson 8 of 8** · **Study time:** about 20 minutes
>
> **You will learn:**
> - how MySQL's client and server work, and the everyday commands in the CLI and Workbench
> - InnoDB vs MyISAM, and how `AUTO_INCREMENT` works
> - how to create users and grant only the privileges they need
> - how transactions, stored procedures, `mysqldump` and `LOAD DATA INFILE` work
> - how MySQL differs from BigQuery (OLTP vs OLAP)

## 1. The big picture, in plain words

**MySQL** is a popular open-source relational database, owned by Oracle. It powers many websites and business applications, like an online ordering system, where small reads and writes happen all day. Everything from the earlier lessons is standard SQL that MySQL understands. This lesson covers the parts that are specific to running and using MySQL.

MySQL works as **client and server**. The **server** (a program called `mysqld`) stores the data and runs queries; by default it listens on port 3306. A **client** connects to the server and sends SQL: the `mysql` command-line tool, MySQL Workbench, or an application through a driver such as JDBC.

> 💡 **Analogy:** The MySQL server is a bank's back office that holds every account. Clients are the counters: the CLI, Workbench and applications all send requests to the same back office and get answers back.

## 2. Everyday commands: CLI and Workbench

**MySQL Workbench** is the graphical tool: you write queries in an editor, see results in a grid, and design tables visually. The **CLI** (command-line interface) is the `mysql` program, which you use on servers and in scripts.

```bash
mysql -u root -p        # connect as user root; it asks for the password
```

```sql
CREATE DATABASE retail_db;
USE retail_db;          -- make retail_db the current database
SHOW DATABASES;
SHOW TABLES;
DESCRIBE stores;        -- columns, types and keys of a table
```

## 3. Storage engines: InnoDB vs MyISAM

A **storage engine** is the part of MySQL that actually stores and reads table data. Each table uses one engine.

| | InnoDB (the default since MySQL 5.5) | MyISAM (older) |
|---|---|---|
| Transactions (COMMIT, ROLLBACK) | Yes | No |
| Locking | Row-level: many users can change different rows at once | Table-level: one writer blocks the whole table |
| Foreign keys | Supported | Not supported |
| Crash recovery | Automatic, using its logs | Tables can be damaged and need repair |
| Use today | Almost everything | Rarely; legacy tables |

> 📌 **Remember:** Use InnoDB. It gives you transactions, row-level locking and foreign keys. If an interviewer asks for one difference, say "InnoDB supports transactions and row-level locks; MyISAM does not."

## 4. AUTO_INCREMENT

**`AUTO_INCREMENT`** makes MySQL fill a whole-number key with the next value automatically. It is the usual way to create a **surrogate key**: an ID with no business meaning, made by the system.

```sql
CREATE TABLE load_audit (
    audit_id  BIGINT       AUTO_INCREMENT PRIMARY KEY,
    job_name  VARCHAR(50)  NOT NULL,
    run_date  DATE         NOT NULL,
    status    VARCHAR(10)  NOT NULL
);

INSERT INTO load_audit (job_name, run_date, status)
VALUES ('daily-sales-job', '2025-03-01', 'SUCCESS');

SELECT LAST_INSERT_ID();   -- the audit_id just created, for example 1
```

You never pass `audit_id`; MySQL assigns 1, 2, 3 and so on. Deleted values are not reused, and a failed insert can leave a gap, so never assume the numbers have no gaps.

## 5. Users and privileges

A **privilege** is a permission, like `SELECT` or `INSERT`, on a database or table. Give every user and application only the privileges it needs: the **principle of least privilege**.

```sql
CREATE USER 'report_user'@'%' IDENTIFIED BY 'change_me';
GRANT SELECT ON retail_db.* TO 'report_user'@'%';
SHOW GRANTS FOR 'report_user'@'%';
REVOKE SELECT ON retail_db.* FROM 'report_user'@'%';
DROP USER 'report_user'@'%';
```

**Example output (yours may look slightly different)** for `SHOW GRANTS`:

| Grants for report_user@% |
|---|
| GRANT USAGE ON \*.\* TO \`report_user\`@\`%\` |
| GRANT SELECT ON \`retail_db\`.\* TO \`report_user\`@\`%\` |

`'%'` means "from any host", and `retail_db.*` means every table in `retail_db`. `USAGE` means "can log in, nothing more". A reporting user gets `SELECT` only; a loading job may also get `INSERT` and `DELETE` on its own tables.

## 6. Transactions in MySQL

A **transaction** is a group of statements that succeed or fail together. By default MySQL runs in **autocommit** mode: each statement is saved at once. To group statements, start a transaction:

```sql
START TRANSACTION;

UPDATE inventory
SET on_hand_qty = on_hand_qty - 2
WHERE snapshot_date = '2025-03-03'
  AND store_id = 101
  AND sku_id = 'SKU001';

INSERT INTO sales (sale_id, sale_date, store_id, sku_id, qty, amount)
VALUES (12, '2025-03-03', 101, 'SKU001', 2, 120.00);

COMMIT;     -- save both changes; ROLLBACK instead would undo both
```

Inside the transaction, stock drops from 25 to 23 and the new sale is added. If anything fails before `COMMIT`, `ROLLBACK` puts stock back to 25 and removes the sale, so the data never shows a sale without its stock change. The theory (ACID, isolation levels and locks) is in [Normalization, transactions and indexing](../04_DBMS_and_Operating_Systems/02_Normalization_Transactions_And_Indexing.md).

## 7. Stored procedures, functions and triggers

A **stored procedure** is a named block of SQL saved inside the database and run with `CALL`.

```sql
DELIMITER $$

CREATE PROCEDURE store_totals_for_day(IN p_date DATE)
BEGIN
    SELECT store_id, SUM(amount) AS total_amount
    FROM clean_sales
    WHERE sale_date = p_date
    GROUP BY store_id
    ORDER BY store_id;
END $$

DELIMITER ;

CALL store_totals_for_day('2025-03-02');
```

**Output:**

| store_id | total_amount |
|---|---|
| 101 | 720.00 |
| 102 | 360.00 |
| 103 | 540.00 |

`DELIMITER $$` tells the client to end statements with `$$` for a moment, so the `;` inside the body does not end the `CREATE` too early. A **stored function** returns one value and can be used inside a query. A **trigger** runs automatically before or after an `INSERT`, `UPDATE` or `DELETE`, for example to write an audit row. Logic stored in the database is harder to test and version than code in Git, so data pipelines usually keep business rules in the pipeline code.

## 8. Backup and bulk loading

### mysqldump

**`mysqldump`** writes a database out as a file of SQL statements, which you can replay to restore it.

```bash
mysqldump -u root -p --single-transaction retail_db > retail_db_backup.sql   # backup
mysql -u root -p retail_db < retail_db_backup.sql                            # restore
```

`--single-transaction` takes a consistent snapshot of InnoDB tables without locking them during the backup.

### LOAD DATA INFILE

**`LOAD DATA INFILE`** loads a CSV file into a table, far faster than many `INSERT` statements. This is how you load the practice files into MySQL:

```sql
LOAD DATA LOCAL INFILE 'sample_data/sales.csv'
INTO TABLE sales
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(sale_id, sale_date, store_id, sku_id, @qty, @amount)
SET qty = NULLIF(@qty, ''),
    amount = NULLIF(@amount, '');
```

- `LOCAL` reads the file from your machine (the client). It must be allowed on both sides: start the client with `mysql --local-infile=1 -u root -p`, and the server needs `local_infile` switched on. Without `LOCAL`, the file must be on the server, in the folder allowed by the `secure_file_priv` setting.
- `IGNORE 1 LINES` skips the header row.
- `@qty` and `@amount` read the raw text into variables first, and `NULLIF(@qty, '')` turns an empty field into NULL.

> ⚠️ **Common mistake:** Loading empty CSV fields straight into number columns. MySQL then stores **0**, with only a warning, so sale_id 8 would silently get qty 0 and amount 0.00. Use the `NULLIF` pattern so missing values stay NULL. The other four files have no empty fields, so the simple form without the column list works for them.

## 9. MySQL vs BigQuery

MySQL is built for **OLTP** (online transaction processing): many small, fast reads and writes of single rows, like placing an order. BigQuery is built for **OLAP** (online analytical processing): big queries that scan and aggregate millions of rows, like a monthly sales report. The full comparison is in [Data warehousing and data modeling](../05_Data_Engineering_Concepts/05_Data_Warehousing_And_Data_Modeling.md).

| | MySQL | BigQuery |
|---|---|---|
| Main job | OLTP: run an application | OLAP: analytics and reporting |
| Storage | Row-based (InnoDB) | Columnar |
| Speed-up tools | Indexes | Partitioning, clustering, columnar reads |
| Scale | One server (plus replicas) | Serverless; scales automatically |
| Transactions | Full ACID on rows | Supported, but not for heavy row-by-row writes |
| Cost model | You run and pay for the server | Pay per bytes scanned, or reserved capacity |
| In your CV | Java project database; SQL practice | Validation scripts, reporting, the AI agent |

> 🎯 **Interview tip:** If asked "MySQL or BigQuery for X?", decide by the workload: "Many small reads and writes for an application: MySQL. Big scans and aggregations for reports: BigQuery."

## 10. Where this shows up on your CV

> 🧾 **On your CV:** "Cloud & Databases: Google Cloud (GCP), Dataproc, Cloud Storage (GCS), BigQuery, MySQL" and "academic project: Online Food Ordering System in Java"

MySQL was the database of your MCA project: customers, menu items, orders and order items, accessed from Java through JDBC, with each order saved in one transaction. See [Project: Online Food Ordering System](../11_Java/04_Your_Project_Online_Food_Ordering_System.md). In your data engineering work, the same SQL skills carry over to BigQuery, and knowing when to use which system is a common interview question.

## Quick recap

- MySQL is a client-server relational database; the server listens on port 3306; clients include the CLI, Workbench and JDBC applications.
- InnoDB (the default) has transactions, row-level locks, foreign keys and crash recovery; MyISAM does not.
- `AUTO_INCREMENT` creates surrogate keys; gaps are normal.
- Create users with least privilege: `GRANT SELECT` for readers; `REVOKE` to take rights away.
- Autocommit saves each statement; `START TRANSACTION ... COMMIT/ROLLBACK` groups statements.
- Stored procedures, functions and triggers live in the database; pipelines usually keep logic in code.
- `mysqldump` backs up; `LOAD DATA INFILE` bulk-loads CSV files; use `NULLIF(@col, '')` to keep empty fields NULL.
- MySQL is for OLTP; BigQuery is for OLAP.

## Check yourself

**1. Name two differences between InnoDB and MyISAM.**

<details>
<summary>Show answer</summary>

InnoDB supports transactions and foreign keys; MyISAM does not. InnoDB locks single rows, while MyISAM locks the whole table for writes. InnoDB also recovers automatically after a crash.

</details>

**2. You load `sales.csv` with a plain `LOAD DATA` and sale_id 8 shows qty 0. Why, and how do you fix it?**

<details>
<summary>Show answer</summary>

MySQL loads an empty field into a number column as 0, with only a warning. Read the field into a variable and set the column with `NULLIF(@qty, '')`, so the empty value becomes NULL.

</details>

**3. A reporting tool needs to read `retail_db`. What privileges do you grant?**

<details>
<summary>Show answer</summary>

Only `SELECT`: `GRANT SELECT ON retail_db.* TO 'report_user'@'%';`. This follows the principle of least privilege: the tool can read but never change data.

</details>

**4. What is autocommit, and how do you group two changes so they succeed or fail together?**

<details>
<summary>Show answer</summary>

Autocommit means MySQL saves each statement as soon as it runs. To group changes, run `START TRANSACTION`, then the statements, then `COMMIT` (or `ROLLBACK` to undo all of them).

</details>

---
⬅️ Previous: [Query performance and optimization](07_Query_Performance_And_Optimization.md) · 🏠 [Group home](README.md) · ➡️ Next: [SQL practice problems](09_SQL_Practice_Problems.md)
