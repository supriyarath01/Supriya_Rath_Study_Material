# SQL and MySQL: Interview Questions and Answers

> **Group:** 03 · SQL and MySQL · **Study time:** about 30 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is SQL, and what is a relational database?

**Answer:** SQL is the standard language for creating, changing and querying data in relational databases. A relational database stores data in tables of rows and columns, and links tables through keys. I describe what result I want, and the database decides how to get it.

### Q2. What are DDL, DML, DQL, DCL and TCL?

**Answer:** They are the five families of SQL commands. DDL defines structure: CREATE, ALTER, DROP, TRUNCATE. DML changes rows: INSERT, UPDATE, DELETE. DQL reads data with SELECT. DCL manages permissions with GRANT and REVOKE, and TCL controls transactions with COMMIT, ROLLBACK and SAVEPOINT.

### Q3. What is the difference between DELETE, TRUNCATE and DROP?

**Answer:** DELETE removes the rows I choose with WHERE, row by row, and can be rolled back in a transaction. TRUNCATE quickly removes all rows but keeps the table; in MySQL it commits immediately and resets AUTO_INCREMENT. DROP removes the whole table, structure included.

### Q4. What is the difference between a primary key and a foreign key?

**Answer:** A primary key uniquely identifies each row of a table and can never be NULL. A foreign key is a column that must match a primary key value in another table, which prevents orphan rows. For example, `inventory.store_id` should reference `stores.store_id`.

### Q5. What is the difference between a primary key and a unique key?

**Answer:** Both stop duplicate values. A table has only one primary key, and it can never be NULL. A table can have many unique keys, and a unique column can hold NULLs. In MySQL InnoDB, the primary key also decides how the table is physically stored.

### Q6. What is NULL, and how do you check for it?

**Answer:** NULL means the value is unknown or missing; it is not zero or an empty string. Any comparison with NULL, even `NULL = NULL`, gives unknown, so I always use `IS NULL` or `IS NOT NULL`. To replace NULLs, I use `COALESCE`.

### Q7. Would you store money as DECIMAL or FLOAT?

**Answer:** DECIMAL. It stores exact decimal values, while FLOAT and DOUBLE are binary approximations: `0.1 + 0.2` gives `0.30000000000000004`. Small errors add up in totals and break comparisons. In BigQuery the exact type is NUMERIC.

### Q8. What is the difference between CHAR and VARCHAR?

**Answer:** CHAR(n) has a fixed length and pads shorter values with spaces, so it suits codes that always have the same length. VARCHAR(n) stores only the characters used, up to n, so it suits names and descriptions.

### Q9. What is the difference between WHERE and HAVING?

**Answer:** WHERE filters rows before grouping, so it cannot use aggregates. HAVING filters groups after GROUP BY, so it can, for example `HAVING SUM(amount) > 1500`. I filter as much as possible in WHERE, because fewer rows make grouping faster.

### Q10. What is the logical order of execution of a query?

**Answer:** FROM, JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT. That is why a SELECT alias cannot be used in WHERE but can be used in ORDER BY. The optimizer may physically work differently, but the result is always as if it followed this order.

### Q11. What is the difference between COUNT(*), COUNT(col) and COUNT(DISTINCT col)?

**Answer:** `COUNT(*)` counts all rows. `COUNT(col)` counts rows where the column is not NULL. `COUNT(DISTINCT col)` counts different non-NULL values. On our practice sales table they give 12, 11 for qty, and 4 distinct stores.

### Q12. What types of joins are there?

**Answer:** INNER JOIN keeps only matching rows. LEFT JOIN keeps all rows of the left table, with NULLs where there is no match; RIGHT JOIN is the mirror. FULL OUTER JOIN keeps all rows from both. CROSS JOIN returns every combination, and a self join joins a table to itself.

### Q13. What is the difference between UNION and UNION ALL?

**Answer:** UNION combines two results and removes duplicate rows. UNION ALL keeps every row, so it is faster because it skips the duplicate check. I use UNION ALL unless I really need duplicates removed.

### Q14. What is a view?

**Answer:** A view is a saved query with a name. It stores no data and runs its query each time it is used. Views give every report the same logic, like one definition of "clean sales", and let me grant access without exposing raw tables. A materialized view stores the result physically; MySQL does not have them, BigQuery does.

## Level 2: Working knowledge

### Q15. Explain INNER JOIN vs LEFT JOIN with an example.

**Answer:** If I join sales to stores with an INNER JOIN, a sale from store 999, which is not in the store list, disappears. With a LEFT JOIN from sales, that sale stays and its store columns are NULL. So an inner join can hide bad data, while a left join shows it.

### Q16. How do you find records in one table that are not in another?

**Answer:** With an anti join. Either `LEFT JOIN` and keep rows where the right key `IS NULL`, or `WHERE NOT EXISTS (SELECT 1 ...)`. In our data, both find the sale from unknown store 999. I avoid `NOT IN` when the subquery can contain NULLs.

**If they dig deeper:**

```sql
SELECT s.sale_id, s.store_id
FROM sales AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM stores AS st
    WHERE st.store_id = s.store_id
);
```

### Q17. Why can a NOT IN query return no rows at all?

**Answer:** If the subquery returns even one NULL, `x NOT IN (a, b, NULL)` includes the test `x <> NULL`, which is unknown. The whole condition can then never be true, so no rows come back, with no error. `NOT EXISTS` does not have this problem.

### Q18. What is a CTE, and when do you prefer it over a subquery?

**Answer:** A CTE is a named temporary result defined with `WITH`, used inside one query. Performance is usually the same as a subquery, but CTEs read top to bottom as named steps, can be referenced more than once, and can be recursive. For multi-step logic like dedup, validate and aggregate, I always use CTEs.

### Q19. What is a correlated subquery?

**Answer:** A subquery that uses a column from the outer query, so it runs once per outer row. For example, finding each store's largest sale with `WHERE s.amount = (SELECT MAX(s2.amount) FROM sales s2 WHERE s2.store_id = s.store_id)`. It is easy to read but can be slow on big tables; a window function often does it faster.

### Q20. What is the difference between IN and EXISTS?

**Answer:** IN checks whether a value is in a list or subquery result. EXISTS checks whether at least one matching row exists and stops at the first match. Modern optimizers often run them the same way, but EXISTS is safer for the "not" version because of NULLs.

### Q21. What is a window function, and how is it different from GROUP BY?

**Answer:** A window function calculates across related rows but keeps every row, while GROUP BY collapses rows into one per group. With `SUM(amount) OVER (PARTITION BY store_id)`, each sale keeps its own row and also shows its store's total. Window functions are used for rankings, running totals and comparisons with previous rows.

**If they dig deeper:** `PARTITION BY` sets the groups, `ORDER BY` sets the order inside each group, and a frame like `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` limits which rows are used. Window functions run after GROUP BY, so `SUM(SUM(amount)) OVER ()` gives the grand total for a percent-of-total column.

### Q22. What is the difference between ROW_NUMBER, RANK and DENSE_RANK?

**Answer:** They differ on ties. For values 100, 100, 90, ROW_NUMBER gives 1, 2, 3; RANK gives 1, 1, 3; DENSE_RANK gives 1, 1, 2. I use ROW_NUMBER to pick exactly one row per group, and DENSE_RANK for "Nth highest value".

### Q23. How do you find the second highest salary?

**Answer:** The simplest way is `SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)`. It returns NULL if there is no second salary. The general way is DENSE_RANK over salary descending, then keep rank 2.

### Q24. How do you find the Nth highest salary?

**Answer:** Use `DENSE_RANK() OVER (ORDER BY salary DESC)` in a CTE and keep `rnk = N`, with DISTINCT so ties return one value. In MySQL, another way is `SELECT DISTINCT salary ... ORDER BY salary DESC LIMIT 1 OFFSET N-1`.

### Q25. How do you remove duplicate rows?

**Answer:** To read without duplicates, I use `ROW_NUMBER() OVER (PARTITION BY key ORDER BY loaded_at DESC)` and keep row 1, which also works when copies differ. For exact copies, `SELECT DISTINCT` is enough. To delete duplicates in MySQL, I join the table to itself and delete the row with the larger ID.

**If they dig deeper:**

```sql
DELETE s1
FROM signups AS s1
JOIN signups AS s2
    ON s1.email = s2.email
   AND s1.signup_id > s2.signup_id;
```

### Q26. What do LAG and LEAD do?

**Answer:** LAG returns a value from the previous row in the window, and LEAD from the next row, based on the ORDER BY. A common use is day-over-day change: `daily_amount - LAG(daily_amount) OVER (PARTITION BY store_id ORDER BY sale_date)`. The first row gets NULL unless I pass a default.

### Q27. How do you calculate a running total?

**Answer:** `SUM(x) OVER (PARTITION BY store_id ORDER BY sale_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`. I write the ROWS frame explicitly, because the default RANGE frame gives rows with the same date the same value.

### Q28. What is an index, and what are its pros and cons?

**Answer:** An index is a sorted structure, usually a B-tree, that lets the database find rows without scanning the whole table, like the index at the back of a book. It speeds up filters, joins and sorts. The costs are slower inserts and updates, because every index must be updated, and extra storage.

**If they dig deeper:** In InnoDB, the table itself is stored in primary key order: the clustered index. A secondary index stores the indexed columns plus the primary key, and uses that key to find the full row. So a short primary key keeps every index smaller.

### Q29. What is a composite index, and what is the leftmost-prefix rule?

**Answer:** A composite index covers several columns in a fixed order, like `(store_id, sale_date)`. It helps queries that filter on the leftmost columns: `store_id`, or `store_id` and `sale_date`, but usually not `sale_date` alone. So I put the most common equality filter first.

### Q30. What does EXPLAIN show you?

**Answer:** The execution plan the optimizer chose. I check `type` (ALL means a full table scan), `key` (the index used, or NULL), and `rows` (the estimated rows examined). `EXPLAIN ANALYZE` in MySQL 8.0.18 and later actually runs the query and shows real times.

### Q31. What does "sargable" mean?

**Answer:** A filter is sargable when the database can use an index for it, which means the column stays alone in the comparison. `WHERE YEAR(sale_date) = 2025` is not sargable, because the function runs on every row. `WHERE sale_date >= '2025-01-01' AND sale_date < '2026-01-01'` gives the same result and can use the index.

### Q32. What is the difference between ROUND and TRUNCATE?

**Answer:** ROUND rounds to the nearest value, so 4.999 becomes 5.00. TRUNCATE in MySQL, or TRUNC in BigQuery, cuts the extra digits, so 4.999 becomes 4.99 and never goes up. On DOUBLE columns, truncation can hit the float trap, so I truncate DECIMAL values.

### Q33. What is the difference between InnoDB and MyISAM?

**Answer:** InnoDB, the default engine, supports transactions, row-level locking, foreign keys and automatic crash recovery. MyISAM has none of these and locks the whole table on writes. I use InnoDB for everything.

## Level 3: Advanced and scenario questions

### Q34. A report query that took 2 seconds now takes 2 minutes. How do you investigate?

**Answer:** First I check what changed: data volume, the query text, or indexes. Then I run EXPLAIN and look for a full scan or a missing index, and for non-sargable filters like a function on a date column. I also check if a join started multiplying rows. I fix the cause, then compare EXPLAIN and timings before and after.

**If they dig deeper:** Outdated table statistics can also make the optimizer choose a bad plan; `ANALYZE TABLE sales` refreshes them in MySQL. `EXPLAIN ANALYZE` shows where the time is really spent, step by step.

### Q35. After joining sales to inventory, your stock total doubled. What happened?

**Answer:** Row explosion. The join returns one row per matching pair, so if a key appears more than once on one side, rows multiply. In our data, a duplicated sale row matched the same inventory row twice. I check key uniqueness before joining, remove duplicates first, or aggregate each side to the join grain before joining.

### Q36. Your LEFT JOIN report should show every store, but stores with no big sales are missing. Why?

**Answer:** The filter on the right table, like `s.amount > 600`, was in WHERE. WHERE runs after the join, and NULL fails the test, so the unmatched stores were removed; the LEFT JOIN became an INNER JOIN. Moving the condition into the ON clause keeps every store.

**If they dig deeper:**

```sql
SELECT st.store_id, s.sale_id, s.amount
FROM stores AS st
LEFT JOIN sales AS s
    ON s.store_id = st.store_id
   AND s.amount > 600;
```

### Q37. A store resent its file, so some sale_ids now have two versions. How do you keep the latest?

**Answer:** I number the rows per sale_id with `ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY loaded_at DESC)` and keep row 1. In BigQuery I can write it with QUALIFY. DISTINCT is not enough, because the two versions are not identical.

### Q38. How do you check that every store sent data for a business date?

**Answer:** I build the expected grid with a CROSS JOIN of the store list and the dates, for example from a recursive CTE or BigQuery's `GENERATE_DATE_ARRAY`. Then I LEFT JOIN the actual data and keep rows where the data side is NULL. On our practice data, this shows store 101 has no valid sales on 2025-03-03.

**If they dig deeper:** This is the "every expected store has data for the date" check. In a daily job I run it for one business date only, so the grid is simply the store list, and I compare it with the stores present in that day's partition.

### Q39. How do you get the top 3 products per store, and what about ties?

**Answer:** Aggregate per store and product in a CTE, rank with `ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY total DESC)`, then keep `rn <= 3`. If tied products should all appear, I use RANK or DENSE_RANK instead. I confirm the tie rule with the business, because it changes the output.

### Q40. Your running total shows the same value on every row of the same day. Why?

**Answer:** The window had ORDER BY but no frame, so the default RANGE frame treated all rows of the same date as peers and summed them together. I write `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` and add a tie-breaker like sale_id to the ORDER BY.

### Q41. Would you run heavy daily sales reports on MySQL or BigQuery?

**Answer:** BigQuery. Reports scan and aggregate millions of rows, which is OLAP work, and BigQuery is a columnar, serverless warehouse built for that. MySQL is built for OLTP: many small reads and writes, like placing orders in an application.

## Questions about your CV

### Q42. Tell me about the SQL validation scripts you wrote.

**Answer:** For every PySpark ETL job, I wrote a dedicated SQL script, like `validate_daily_sales.sql`, that runs in BigQuery on the job's curated output. It reconciles row counts (raw equals curated input plus quarantined plus duplicates removed), checks for duplicate business keys and null keys, and checks rules like qty above 0 and amount equal to qty times unit price within 0.01. It also reconciles total amounts, confirms every expected store has data for the date, and checks that the date partition exists. If a check fails, the data is not used downstream until the team checks it.

**If they dig deeper:** Once the validation showed one store's sales doubled for a day. The store system had resent its file, and that led to our rule of keeping the latest record per sale_id.

### Q43. What kind of complex SQL did you write for aggregation and reporting?

**Answer:** Mostly aggregation queries at the levels the business uses, like daily totals per store and SKU, with CTEs to keep each step readable. I use window functions for rankings, running totals and comparisons with the previous day, and joins to master data for region and category. For reports that are read often, we keep pre-aggregated tables in BigQuery.

### Q44. How did you optimize SQL in your project?

**Answer:** In BigQuery, we made reporting tables partitioned by date and clustered on the common filter columns, removed SELECT *, always filtered on the partition column, and used pre-aggregated tables. As a result, report queries scan much less data. Together with the PySpark tuning, the daily load went from about 50 minutes to about 30 minutes, with fewer failed runs and re-runs.

### Q45. Where have you used MySQL?

**Answer:** In my MCA project, an Online Food Ordering System in Java. MySQL held the customers, menu items, orders and order items, and the Java code accessed it through JDBC. Placing an order was one database transaction: the order and its items were saved together or rolled back together.

---
⬅️ Previous: [SQL cheat sheet](10_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: DBMS and Operating Systems](../04_DBMS_and_Operating_Systems/README.md)
