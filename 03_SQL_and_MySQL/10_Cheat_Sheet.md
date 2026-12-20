# SQL and MySQL: Cheat Sheet

> **Group:** 03 · SQL and MySQL · **Study time:** about 10 minutes · Use this for revision, not first-time learning.

## Query skeleton and logical order

```sql
SELECT    col, AGG(col) AS alias
FROM      table AS t
JOIN      other AS o ON o.key = t.key
WHERE     row_filter
GROUP BY  col
HAVING    group_filter
ORDER BY  alias DESC
LIMIT     10;
```

Runs as: **FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.**
So: no `SELECT` alias in `WHERE`; aggregates only in `HAVING`; `ORDER BY` can use aliases.

## Types, commands, constraints

| Topic | Remember |
|---|---|
| Exact vs approximate | `DECIMAL(p,s)` exact (money); `FLOAT`/`DOUBLE` binary approximations |
| Text | `VARCHAR(n)` variable; `CHAR(n)` fixed |
| Dates | `DATE`, `DATETIME`, `TIMESTAMP` (stored as UTC in MySQL) |
| Families | DDL (CREATE, ALTER, DROP, TRUNCATE) · DML (INSERT, UPDATE, DELETE) · DQL (SELECT) · DCL (GRANT, REVOKE) · TCL (COMMIT, ROLLBACK, SAVEPOINT) |
| Constraints | PRIMARY KEY · FOREIGN KEY · NOT NULL · UNIQUE · CHECK (MySQL 8.0.16+) · DEFAULT |
| DELETE / TRUNCATE / DROP | Chosen rows, can roll back · all rows, fast, keeps table · removes the table |

## NULL rules

- `= NULL` is never true: use `IS NULL` / `IS NOT NULL`.
- Aggregates skip NULLs, except `COUNT(*)`. `AVG` divides by non-NULL count.
- `NOT IN (subquery with a NULL)` returns nothing: use `NOT EXISTS`.
- `COALESCE(a, b)` first non-NULL · `IFNULL(a, b)` · `NULLIF(a, b)` (safe division: `x / NULLIF(y, 0)`).
- MySQL sorts NULLs first in `ASC`.

## Joins

| Join | Keeps |
|---|---|
| `INNER JOIN` | Matches only (unmatched rows silently vanish) |
| `LEFT JOIN` | All left rows; right columns NULL when no match |
| `FULL OUTER JOIN` | All rows from both (not in MySQL) |
| `CROSS JOIN` | Every combination (grids: store × date) |
| Self join | Same table, two aliases (employee vs manager) |

```sql
-- Anti join (orphans)
SELECT s.* FROM sales AS s
LEFT JOIN stores AS st ON st.store_id = s.store_id
WHERE st.store_id IS NULL;

-- Semi join (each match once)
SELECT st.* FROM stores AS st
WHERE EXISTS (SELECT 1 FROM sales AS s WHERE s.store_id = st.store_id);

-- FULL OUTER JOIN in MySQL
SELECT ... FROM a LEFT JOIN b ON ...
UNION ALL
SELECT ... FROM a RIGHT JOIN b ON ... WHERE a.key IS NULL;
```

Traps: duplicate keys multiply rows · LEFT JOIN + filter on the right table in `WHERE` = INNER JOIN (put it in `ON`).

## Subqueries, CTEs, set operations

| Tool | Use |
|---|---|
| Scalar subquery | One value: `WHERE price > (SELECT AVG(price) FROM products)` |
| Derived table | Subquery in `FROM`, needs an alias |
| Correlated subquery | Uses the outer row; runs per row (can be slow) |
| CTE `WITH x AS (...)` | Named, readable steps |
| `WITH RECURSIVE` | Series: anchor `UNION ALL` step `WHERE` stop |
| `UNION` / `UNION ALL` | Dedupe / keep all (faster) |
| `INTERSECT` / `EXCEPT` | In both / in first only (MySQL 8.0.31+; BigQuery `EXCEPT DISTINCT`) |
| View / temp table | Saved query / session-only stored rows |

## Window functions

`func() OVER (PARTITION BY ... ORDER BY ... ROWS BETWEEN ... AND ...)`

| Values 100, 100, 90 | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|
| Result | 1, 2, 3 | 1, 1, 3 | 1, 1, 2 |

```sql
-- Top N per group / latest record per key (dedup)
WITH r AS (
    SELECT t.*, ROW_NUMBER() OVER (PARTITION BY key ORDER BY loaded_at DESC) AS rn
    FROM t
)
SELECT * FROM r WHERE rn = 1;

-- Running total
SUM(x) OVER (PARTITION BY store_id ORDER BY sale_date
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
-- 3-day moving average
AVG(x) OVER (ORDER BY sale_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
-- Previous value / percent of total
LAG(x) OVER (PARTITION BY store_id ORDER BY sale_date)
100 * SUM(x) / SUM(SUM(x)) OVER ()
```

- Default frame with `ORDER BY` = `RANGE ... CURRENT ROW`: peers share a value; `LAST_VALUE` returns the current row. Write `ROWS` frames explicitly.
- Cannot filter a window function in `WHERE`: use a CTE, or `QUALIFY` (BigQuery, Databricks, DuckDB).

## Functions: MySQL vs BigQuery

| Task | MySQL | BigQuery |
|---|---|---|
| Days between | `DATEDIFF(end, start)` | `DATE_DIFF(end, start, DAY)` |
| Format date | `DATE_FORMAT(d, '%Y-%m')` | `FORMAT_DATE('%Y-%m', d)` |
| Add days | `DATE_ADD(d, INTERVAL 7 DAY)` | same |
| Cut decimals | `TRUNCATE(x, 2)` | `TRUNC(x, 2)` |
| To integer | `CAST(x AS SIGNED)` | `CAST(x AS INT64)`, `SAFE_CAST` |
| Safe divide | `x / NULLIF(y, 0)` | `SAFE_DIVIDE(x, y)` |
| Join text | `CONCAT(a, b)` (`\|\|` is OR!) | `CONCAT(a, b)` or `a \|\| b` |

`ROUND(4.999, 2)` = 5.00 · `TRUNCATE(4.999, 2)` = 4.99 · truncate `DECIMAL`, not `DOUBLE` (float trap).

## Performance

- `EXPLAIN`: `type` (`ALL` = full scan), `key` (index used), `rows` (estimate). `EXPLAIN ANALYZE` runs it.
- Sargable: keep the column alone. `sale_date >= '2025-03-01' AND sale_date < '2025-04-01'`, not `YEAR(...)`/`DATE_FORMAT(...)`.
- Composite index `(a, b)`: helps `a`, `a + b`; not `b` alone (leftmost prefix). Covering index → `Using index`.
- No `SELECT *` · filter early · aggregate before joining · `UNION ALL` · keyset pagination (`WHERE id > last_id LIMIT n`) · summary tables.
- BigQuery: no B-tree indexes → partition, cluster, select fewer columns; `LIMIT` does not cut bytes scanned.

## MySQL essentials

| Topic | Remember |
|---|---|
| Server / client | `mysqld` on port 3306; CLI `mysql -u root -p`; Workbench; JDBC |
| InnoDB vs MyISAM | Transactions, row locks, foreign keys, crash recovery vs none of these |
| Keys | `AUTO_INCREMENT` surrogate keys; gaps are normal |
| Security | `CREATE USER`, `GRANT SELECT ON retail_db.* TO ...`, `REVOKE`; least privilege |
| Transactions | autocommit on; `START TRANSACTION ... COMMIT / ROLLBACK` |
| Backup / load | `mysqldump --single-transaction`; `LOAD DATA LOCAL INFILE` + `NULLIF(@col, '')` |
| MySQL vs BigQuery | OLTP (small, many writes) vs OLAP (big scans, reports) |

## Must remember

- Reference numbers: 12 raw rows → 1 duplicate + 2 rejected + 9 clean → 4,490.00 (101: 1,520 · 102: 1,380 · 103: 1,590).
- Raw tables stay loose so bad rows can land and be reported; clean tables get constraints.
- Remove duplicates before joins and aggregates.
- `NOT EXISTS` over `NOT IN`; `IS NULL` over `= NULL`.
- Dedup pattern: `ROW_NUMBER() OVER (PARTITION BY key ORDER BY newest DESC) = 1`.

---
⬅️ Previous: [SQL practice problems](09_SQL_Practice_Problems.md) · 🏠 [Group home](README.md) · ➡️ Next: [SQL interview questions and answers](11_Interview_QA.md)
