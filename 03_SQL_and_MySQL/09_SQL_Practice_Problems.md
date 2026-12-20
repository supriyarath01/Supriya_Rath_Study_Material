# SQL Practice Problems

> **Group:** 03 · SQL and MySQL · **Practice** · **Study time:** about 65 minutes
>
> **How to use this file:** Write each query yourself first and run it. Open the hint only if you are stuck. Then compare your result with the solution's output. Problems go from easy to hard.

**Setup.** Part A uses the practice tables and the `clean_sales` view (9 clean rows, total 4,490.00) from [Subqueries, CTEs and set operations](04_Subqueries_CTEs_And_Set_Operations.md). Here is the view again, in case you have not created it:

```sql
CREATE VIEW clean_sales AS
SELECT DISTINCT s.sale_id, s.sale_date, s.store_id, s.sku_id, s.qty, s.amount
FROM sales AS s
JOIN stores AS st
    ON st.store_id = s.store_id
WHERE s.qty IS NOT NULL
  AND s.amount IS NOT NULL;
```

Part B uses small tables that you create with the setup code given in the problems. Outputs are shown as MySQL prints them.

## Part A: Problems on the practice dataset

### Problem 1 (easy). Total sales per store

**Task:** Show the clean total amount for each store.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

Group by `store_id` and sum `amount`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT store_id, SUM(amount) AS total_amount
FROM clean_sales
GROUP BY store_id
ORDER BY store_id;
```

**Output:**

| store_id | total_amount |
|---|---|
| 101 | 1520.00 |
| 102 | 1380.00 |
| 103 | 1590.00 |

**Why it works:** `GROUP BY` makes one group per store and `SUM` totals each group. The three totals add up to 4,490.00.

</details>

### Problem 2 (easy). Total sales per date

**Task:** Show the clean total amount for each day.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

Same pattern as Problem 1, grouped by `sale_date`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT sale_date, SUM(amount) AS total_amount
FROM clean_sales
GROUP BY sale_date
ORDER BY sale_date;
```

**Output:**

| sale_date | total_amount |
|---|---|
| 2025-03-01 | 1980.00 |
| 2025-03-02 | 1620.00 |
| 2025-03-03 | 890.00 |

**Why it works:** Each date becomes one group. 2025-03-03 is low because two of its four raw rows were rejected.

</details>

### Problem 3 (easy). Total sales per category

**Task:** Show the clean total amount per product category, largest first.

**Data:** `clean_sales`, `products`

<details>
<summary>Hint</summary>

The category is in `products`. Join on `sku_id`, then group by category.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT p.category, SUM(c.amount) AS total_amount
FROM clean_sales AS c
JOIN products AS p
    ON p.sku_id = c.sku_id
GROUP BY p.category
ORDER BY total_amount DESC;
```

**Output:**

| category | total_amount |
|---|---|
| Dairy | 2700.00 |
| Grocery | 1050.00 |
| Produce | 540.00 |
| Bakery | 200.00 |

**Why it works:** The join adds the category to every sale, and `GROUP BY` totals each category.

</details>

### Problem 4 (easy). Stores above 1,500

**Task:** List the stores whose clean total is above 1,500.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

A condition on a total belongs in `HAVING`, not `WHERE`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT store_id, SUM(amount) AS total_amount
FROM clean_sales
GROUP BY store_id
HAVING SUM(amount) > 1500
ORDER BY store_id;
```

**Output:**

| store_id | total_amount |
|---|---|
| 101 | 1520.00 |
| 103 | 1590.00 |

**Why it works:** `HAVING` filters groups after `GROUP BY` has computed each total.

</details>

### Problem 5 (easy). Find exact duplicate rows

**Task:** In the raw `sales` table, find rows that appear more than once, with the number of copies.

**Data:** `sales`

<details>
<summary>Hint</summary>

Group by every column and keep groups with more than one row.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT sale_id, sale_date, store_id, sku_id, qty, amount, COUNT(*) AS copies
FROM sales
GROUP BY sale_id, sale_date, store_id, sku_id, qty, amount
HAVING COUNT(*) > 1;
```

**Output:**

| sale_id | sale_date | store_id | sku_id | qty | amount | copies |
|---|---|---|---|---|---|---|
| 7 | 2025-03-02 | 103 | SKU005 | 3 | 540.00 | 2 |

**Why it works:** Identical rows fall into the same group. To find duplicate **keys** whose other values differ, group by `sale_id` alone.

</details>

### Problem 6 (easy). Rows with missing values

**Task:** Find raw rows where `qty` or `amount` is missing.

**Data:** `sales`

<details>
<summary>Hint</summary>

Use `IS NULL`, never `= NULL`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT sale_id, store_id, sku_id, qty, amount
FROM sales
WHERE qty IS NULL
   OR amount IS NULL;
```

**Output:**

| sale_id | store_id | sku_id | qty | amount |
|---|---|---|---|---|
| 8 | 101 | SKU002 | NULL | NULL |

**Why it works:** `IS NULL` is the only test that is true for a missing value.

</details>

### Problem 7 (easy). Orphan store IDs

**Task:** Find store IDs in `sales` that are missing from `stores`, with their row count and amount.

**Data:** `sales`, `stores`

<details>
<summary>Hint</summary>

Anti join: `LEFT JOIN` and keep rows where the right side is NULL.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT s.store_id, COUNT(*) AS sales_rows, SUM(s.amount) AS amount_at_risk
FROM sales AS s
LEFT JOIN stores AS st
    ON st.store_id = s.store_id
WHERE st.store_id IS NULL
GROUP BY s.store_id;
```

**Output:**

| store_id | sales_rows | amount_at_risk |
|---|---|---|
| 999 | 1 | 120.00 |

**Why it works:** Unmatched sales rows get NULL store columns, and `WHERE st.store_id IS NULL` keeps only them. Reporting the amount shows how much money the bad rows affect.

</details>

### Problem 8 (medium). Top SKU per store

**Task:** For each store, show the SKU with the highest clean sales amount. Keep ties.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

Total per store and SKU first, then rank inside each store with `RANK()`.

</details>

<details>
<summary>Solution</summary>

```sql
WITH sku_totals AS (
    SELECT store_id, sku_id, SUM(amount) AS sku_amount
    FROM clean_sales
    GROUP BY store_id, sku_id
),
ranked AS (
    SELECT
        store_id,
        sku_id,
        sku_amount,
        RANK() OVER (PARTITION BY store_id ORDER BY sku_amount DESC) AS rnk
    FROM sku_totals
)
SELECT store_id, sku_id, sku_amount
FROM ranked
WHERE rnk = 1
ORDER BY store_id;
```

**Output:**

| store_id | sku_id | sku_amount |
|---|---|---|
| 101 | SKU001 | 1320.00 |
| 102 | SKU001 | 1020.00 |
| 103 | SKU004 | 1050.00 |

**Why it works:** `RANK()` gives tied SKUs the same rank 1, so a tie would show both. `ROW_NUMBER()` would keep exactly one.

</details>

### Problem 9 (medium). Running total per store

**Task:** Show each store's daily total and its running total over the days.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

Build daily totals in a CTE, then `SUM(...) OVER (PARTITION BY store_id ORDER BY sale_date ROWS BETWEEN ...)`.

</details>

<details>
<summary>Solution</summary>

```sql
WITH daily AS (
    SELECT store_id, sale_date, SUM(amount) AS daily_amount
    FROM clean_sales
    GROUP BY store_id, sale_date
)
SELECT
    store_id,
    sale_date,
    daily_amount,
    SUM(daily_amount) OVER (
        PARTITION BY store_id
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM daily
ORDER BY store_id, sale_date;
```

**Output:**

| store_id | sale_date | daily_amount | running_total |
|---|---|---|---|
| 101 | 2025-03-01 | 800.00 | 800.00 |
| 101 | 2025-03-02 | 720.00 | 1520.00 |
| 102 | 2025-03-01 | 480.00 | 480.00 |
| 102 | 2025-03-02 | 360.00 | 840.00 |
| 102 | 2025-03-03 | 540.00 | 1380.00 |
| 103 | 2025-03-01 | 700.00 | 700.00 |
| 103 | 2025-03-02 | 540.00 | 1240.00 |
| 103 | 2025-03-03 | 350.00 | 1590.00 |

**Why it works:** The window restarts for each store and adds every earlier day. The explicit `ROWS` frame avoids the default-frame trap.

</details>

### Problem 10 (medium). Day-over-day change

**Task:** For the whole chain, show each day's total and the change from the previous day.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

`LAG(daily_amount) OVER (ORDER BY sale_date)` gives the previous day's value.

</details>

<details>
<summary>Solution</summary>

```sql
WITH chain_daily AS (
    SELECT sale_date, SUM(amount) AS daily_amount
    FROM clean_sales
    GROUP BY sale_date
)
SELECT
    sale_date,
    daily_amount,
    daily_amount - LAG(daily_amount) OVER (ORDER BY sale_date) AS change_vs_prev
FROM chain_daily
ORDER BY sale_date;
```

**Output:**

| sale_date | daily_amount | change_vs_prev |
|---|---|---|
| 2025-03-01 | 1980.00 | NULL |
| 2025-03-02 | 1620.00 | -360.00 |
| 2025-03-03 | 890.00 | -730.00 |

**Why it works:** `LAG` reads the previous row in date order. The first day has no previous row, so the change is NULL.

</details>

### Problem 11 (medium). Percent of total by category

**Task:** Show each category's clean total and its share of the grand total, in percent with 2 decimals.

**Data:** `clean_sales`, `products`

<details>
<summary>Hint</summary>

`SUM(SUM(amount)) OVER ()` is the grand total across all groups.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    p.category,
    SUM(c.amount) AS category_amount,
    ROUND(100 * SUM(c.amount) / SUM(SUM(c.amount)) OVER (), 2) AS pct_of_total
FROM clean_sales AS c
JOIN products AS p
    ON p.sku_id = c.sku_id
GROUP BY p.category
ORDER BY category_amount DESC;
```

**Output:**

| category | category_amount | pct_of_total |
|---|---|---|
| Dairy | 2700.00 | 60.13 |
| Grocery | 1050.00 | 23.39 |
| Produce | 540.00 | 12.03 |
| Bakery | 200.00 | 4.45 |

**Why it works:** The window function runs after `GROUP BY`, so it can add up the group totals. Multiply by 100 before dividing to keep precision.

</details>

### Problem 12 (medium). Latest sale per store

**Task:** For each store, show its most recent clean sale. If several sales share the latest date, take the highest `sale_id`.

**Data:** `clean_sales`

<details>
<summary>Hint</summary>

`ROW_NUMBER()` ordered by date and then `sale_id`, both descending; keep row 1.

</details>

<details>
<summary>Solution</summary>

```sql
WITH ranked AS (
    SELECT
        store_id,
        sale_id,
        sale_date,
        amount,
        ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY sale_date DESC, sale_id DESC) AS rn
    FROM clean_sales
)
SELECT store_id, sale_id, sale_date, amount
FROM ranked
WHERE rn = 1
ORDER BY store_id;
```

**Output:**

| store_id | sale_id | sale_date | amount |
|---|---|---|---|
| 101 | 5 | 2025-03-02 | 720.00 |
| 102 | 9 | 2025-03-03 | 540.00 |
| 103 | 10 | 2025-03-03 | 350.00 |

**Why it works:** This is the "latest record per key" pattern. Store 101's latest clean sale is on 2025-03-02, because its 2025-03-03 row was rejected.

</details>

### Problem 13 (easy). Stock-outs

**Task:** List the store-SKU pairs with zero stock on 2025-03-03, with the product name.

**Data:** `inventory`, `products`

<details>
<summary>Hint</summary>

A **stock-out** means `on_hand_qty = 0`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT i.store_id, i.sku_id, p.product_name, i.on_hand_qty
FROM inventory AS i
JOIN products AS p
    ON p.sku_id = i.sku_id
WHERE i.snapshot_date = '2025-03-03'
  AND i.on_hand_qty = 0;
```

**Output:**

| store_id | sku_id | product_name | on_hand_qty |
|---|---|---|---|
| 102 | SKU003 | Eggs 12pc | 0 |

**Why it works:** A simple filter plus a join for a readable name. Store 102 cannot sell eggs until stock is replenished.

</details>

### Problem 14 (medium). Days of cover

**Task:** **Days of cover** is how many days the current stock will last: on-hand stock ÷ expected daily demand. Use the forecast for 2025-03-04 as the daily demand. Show it with 2 decimals, lowest first.

**Data:** `inventory`, `forecast` (with `forecast_qty` stored as `DECIMAL(20,12)`, as in lesson 1)

<details>
<summary>Hint</summary>

Join on both `store_id` and `sku_id`. Divide by `NULLIF(forecast_qty, 0)` so a zero forecast cannot break the query.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    i.store_id,
    i.sku_id,
    i.on_hand_qty,
    ROUND(i.on_hand_qty / NULLIF(f.forecast_qty, 0), 2) AS days_of_cover
FROM inventory AS i
JOIN forecast AS f
    ON f.store_id = i.store_id
   AND f.sku_id = i.sku_id
ORDER BY days_of_cover;
```

**Output:**

| store_id | sku_id | on_hand_qty | days_of_cover |
|---|---|---|---|
| 102 | SKU003 | 0 | 0.00 |
| 101 | SKU002 | 4 | 0.80 |
| 103 | SKU005 | 6 | 2.00 |
| 101 | SKU001 | 25 | 2.22 |
| 102 | SKU001 | 30 | 3.46 |
| 103 | SKU004 | 12 | 7.20 |

**Why it works:** The two-column join pairs each stock row with its own forecast. Planners act on the top rows first: store 102 has no eggs, and store 101's bread will not last a day.

</details>

### Problem 15 (hard). Row-count reconciliation

**Task:** Prove that no row was lost: raw rows must equal duplicates removed + rejected rows + clean rows. Show the four counts and PASS or FAIL.

**Data:** `sales`, `stores`, `clean_sales`

<details>
<summary>Hint</summary>

Compute each count in its own scalar subquery, inside a CTE, then compare them with `CASE`.

</details>

<details>
<summary>Solution</summary>

```sql
WITH dedup AS (
    SELECT DISTINCT * FROM sales
),
counts AS (
    SELECT
        (SELECT COUNT(*) FROM sales) AS raw_rows,
        (SELECT COUNT(*) FROM sales) - (SELECT COUNT(*) FROM dedup) AS duplicate_rows,
        (SELECT COUNT(*)
         FROM dedup AS d
         WHERE d.qty IS NULL
            OR d.amount IS NULL
            OR d.store_id NOT IN (SELECT store_id FROM stores)) AS rejected_rows,
        (SELECT COUNT(*) FROM clean_sales) AS clean_rows
)
SELECT
    raw_rows,
    duplicate_rows,
    rejected_rows,
    clean_rows,
    CASE
        WHEN raw_rows = duplicate_rows + rejected_rows + clean_rows THEN 'PASS'
        ELSE 'FAIL'
    END AS check_result
FROM counts;
```

**Output:**

| raw_rows | duplicate_rows | rejected_rows | clean_rows | check_result |
|---|---|---|---|---|
| 12 | 1 | 2 | 9 | PASS |

**Why it works:** Each count is computed independently, so the check fails if any step silently drops or invents rows. `NOT IN` is safe here because `stores.store_id` is a primary key and can never be NULL. This is the first check in a validation script.

</details>

## Part B: Classic interview problems

### Problem 16 (easy). Second highest salary

**Task:** Return the second highest distinct salary.

**Data:** create this table first:

```sql
CREATE TABLE employees (
    emp_id      INT PRIMARY KEY,
    emp_name    VARCHAR(50),
    department  VARCHAR(30),
    salary      INT,
    manager_id  INT
);
INSERT INTO employees VALUES
    (1, 'Asha',   'Engineering', 90000, NULL),
    (2, 'Ravi',   'Engineering', 75000, 1),
    (3, 'Meena',  'Engineering', 95000, 1),
    (4, 'Kiran',  'Analytics',   70000, 1),
    (5, 'Deepak', 'Analytics',   70000, 4),
    (6, 'Neha',   'Analytics',   65000, 4);
```

<details>
<summary>Hint</summary>

The highest salary below the overall maximum.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Output:**

| second_highest |
|---|
| 90000 |

**Why it works:** The subquery finds 95000, and the outer query takes the largest salary below it. If there is no second salary, `MAX` returns NULL instead of an empty result, which interviewers like.

</details>

### Problem 17 (medium). Nth highest salary

**Task:** Return the 4th highest distinct salary.

**Data:** `employees` from Problem 16

<details>
<summary>Hint</summary>

`DENSE_RANK()` numbers distinct values without gaps.

</details>

<details>
<summary>Solution</summary>

```sql
WITH ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT DISTINCT salary
FROM ranked
WHERE rnk = 4;
```

**Output:**

| salary |
|---|
| 70000 |

**Why it works:** Distinct salaries from the top are 95000, 90000, 75000, 70000, so rank 4 is 70000. `DISTINCT` returns it once although two people earn it. Another answer: `SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 3;` (the offset is N − 1).

</details>

### Problem 18 (medium). Employees earning more than their manager

**Task:** List employees whose salary is higher than their manager's.

**Data:** `employees` from Problem 16

<details>
<summary>Hint</summary>

Self join: `employees AS e` to `employees AS m` on `m.emp_id = e.manager_id`.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT e.emp_name, e.salary, m.emp_name AS manager_name, m.salary AS manager_salary
FROM employees AS e
JOIN employees AS m
    ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;
```

**Output:**

| emp_name | salary | manager_name | manager_salary |
|---|---|---|---|
| Meena | 95000 | Asha | 90000 |

**Why it works:** The two aliases let one table play two roles: employee and manager. Asha has no manager, so the inner join leaves her out.

</details>

### Problem 19 (medium). Highest paid employee in each department

**Task:** Show the top earner in each department. Keep ties.

**Data:** `employees` from Problem 16

<details>
<summary>Hint</summary>

`RANK() OVER (PARTITION BY department ORDER BY salary DESC)`, then keep rank 1.

</details>

<details>
<summary>Solution</summary>

```sql
WITH ranked AS (
    SELECT
        department,
        emp_name,
        salary,
        RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT department, emp_name, salary
FROM ranked
WHERE rnk = 1
ORDER BY department, emp_name;
```

**Output:**

| department | emp_name | salary |
|---|---|---|
| Analytics | Deepak | 70000 |
| Analytics | Kiran | 70000 |
| Engineering | Meena | 95000 |

**Why it works:** Deepak and Kiran tie, and `RANK()` keeps both. If only the salary is needed, `SELECT department, MAX(salary) ... GROUP BY department` is enough.

</details>

### Problem 20 (medium). Delete duplicates, keep one

**Task:** Delete duplicate emails, keeping the row with the smallest `signup_id`.

**Data:** create this table first:

```sql
CREATE TABLE signups (
    signup_id  INT PRIMARY KEY,
    email      VARCHAR(100)
);
INSERT INTO signups VALUES
    (1, 'asha@example.com'),
    (2, 'ravi@example.com'),
    (3, 'asha@example.com'),
    (4, 'neha@example.com'),
    (5, 'ravi@example.com');
```

<details>
<summary>Hint</summary>

In MySQL, a `DELETE` can join a table to itself. Delete the row whose ID is larger than another row with the same email.

</details>

<details>
<summary>Solution</summary>

```sql
DELETE s1
FROM signups AS s1
JOIN signups AS s2
    ON s1.email = s2.email
   AND s1.signup_id > s2.signup_id;

SELECT signup_id, email FROM signups ORDER BY signup_id;
```

**Output:**

| signup_id | email |
|---|---|
| 1 | asha@example.com |
| 2 | ravi@example.com |
| 4 | neha@example.com |

**Why it works:** Rows 3 and 5 each have a twin with a smaller ID, so they are deleted. The multi-table `DELETE` is MySQL syntax. A portable version is `DELETE FROM signups WHERE signup_id NOT IN (SELECT keep_id FROM (SELECT MIN(signup_id) AS keep_id FROM signups GROUP BY email) AS keepers);`. The extra derived table is needed because MySQL does not let a `DELETE` read its own table in a plain subquery.

</details>

### Problem 21 (hard). Three or more consecutive days

**Task:** Find users who logged in on 3 or more consecutive days, with the start and end of each streak.

**Data:** create this table first:

```sql
CREATE TABLE user_logins (
    user_id     INT,
    login_date  DATE
);
INSERT INTO user_logins VALUES
    (1, '2025-03-01'), (1, '2025-03-02'), (1, '2025-03-03'),
    (2, '2025-03-01'), (2, '2025-03-03'), (2, '2025-03-04'),
    (3, '2025-03-05'), (3, '2025-03-06'), (3, '2025-03-07'), (3, '2025-03-08');
```

<details>
<summary>Hint</summary>

Number each user's dates with `ROW_NUMBER()`. Within a streak, `login_date` minus that number stays constant.

</details>

<details>
<summary>Solution</summary>

```sql
WITH numbered AS (
    SELECT
        user_id,
        login_date,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS rn
    FROM user_logins
),
grouped AS (
    SELECT
        user_id,
        login_date,
        DATE_SUB(login_date, INTERVAL rn DAY) AS grp
    FROM numbered
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date, COUNT(*) AS days_in_row
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3
ORDER BY user_id;
```

**Output:**

| user_id | start_date | end_date | days_in_row |
|---|---|---|---|
| 1 | 2025-03-01 | 2025-03-03 | 3 |
| 3 | 2025-03-05 | 2025-03-08 | 4 |

**Why it works:** For dates 03-01, 03-02, 03-03 the row numbers are 1, 2, 3, so date minus number is 02-28 every time. A gap changes that value and starts a new group. This is called the **gaps and islands** pattern. User 2's longest streak is only 2 days.

</details>

### Problem 22 (easy). Customers with no orders

**Task:** List customers who have never placed an order.

**Data:** create these tables first:

```sql
CREATE TABLE customers (
    customer_id    INT PRIMARY KEY,
    customer_name  VARCHAR(50)
);
INSERT INTO customers VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Meena'), (4, 'Kiran');

CREATE TABLE orders (
    order_id     INT PRIMARY KEY,
    customer_id  INT,
    order_date   DATE,
    amount       DECIMAL(10,2)
);
INSERT INTO orders VALUES
    (1001, 1, '2025-01-15', 500.00),
    (1002, 1, '2025-02-10', 300.00),
    (1003, 3, '2025-02-20', 450.00),
    (1004, 3, '2025-03-05', 600.00);
```

<details>
<summary>Hint</summary>

Anti join again.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT c.customer_id, c.customer_name
FROM customers AS c
LEFT JOIN orders AS o
    ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL
ORDER BY c.customer_id;
```

**Output:**

| customer_id | customer_name |
|---|---|
| 2 | Ravi |
| 4 | Kiran |

**Why it works:** Customers without orders get NULL order columns after the LEFT JOIN. `NOT EXISTS` gives the same answer.

</details>

### Problem 23 (medium). Month-over-month growth

**Task:** Show each month's revenue and its growth in percent versus the previous month.

**Data:** create this table first:

```sql
CREATE TABLE monthly_revenue (
    sale_month  VARCHAR(7),
    revenue     DECIMAL(12,2)
);
INSERT INTO monthly_revenue VALUES
    ('2025-01', 100000.00),
    ('2025-02', 120000.00),
    ('2025-03', 90000.00),
    ('2025-04', 99000.00);
```

<details>
<summary>Hint</summary>

Growth % = 100 × (this month − last month) ÷ last month. `LAG` gives last month.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    sale_month,
    revenue,
    LAG(revenue) OVER (ORDER BY sale_month) AS prev_revenue,
    ROUND(
        100 * (revenue - LAG(revenue) OVER (ORDER BY sale_month))
            / LAG(revenue) OVER (ORDER BY sale_month),
        2
    ) AS growth_pct
FROM monthly_revenue
ORDER BY sale_month;
```

**Output:**

| sale_month | revenue | prev_revenue | growth_pct |
|---|---|---|---|
| 2025-01 | 100000.00 | NULL | NULL |
| 2025-02 | 120000.00 | 100000.00 | 20.00 |
| 2025-03 | 90000.00 | 120000.00 | -25.00 |
| 2025-04 | 99000.00 | 90000.00 | 10.00 |

**Why it works:** `'YYYY-MM'` text sorts in date order, so `LAG` finds the previous month. In BigQuery, `SAFE_DIVIDE` would protect against a zero month.

</details>

### Problem 24 (medium). Pivot with CASE

**Task:** Show one row per customer with their order amounts in January, February and March as columns.

**Data:** `orders` from Problem 22

<details>
<summary>Hint</summary>

Conditional aggregation: one `SUM(CASE WHEN ... THEN amount ELSE 0 END)` per month.

</details>

<details>
<summary>Solution</summary>

```sql
SELECT
    customer_id,
    SUM(CASE WHEN MONTH(order_date) = 1 THEN amount ELSE 0 END) AS jan,
    SUM(CASE WHEN MONTH(order_date) = 2 THEN amount ELSE 0 END) AS feb,
    SUM(CASE WHEN MONTH(order_date) = 3 THEN amount ELSE 0 END) AS mar
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

**Output:**

| customer_id | jan | feb | mar |
|---|---|---|---|
| 1 | 500.00 | 300.00 | 0.00 |
| 3 | 0.00 | 450.00 | 600.00 |

**Why it works:** Each `CASE` passes the amount only for its month, so each column totals one month. `MONTH()` is MySQL; BigQuery uses `EXTRACT(MONTH FROM order_date)`.

</details>

### Problem 25 (hard). Median with window functions

**Task:** Find the median salary from `employees`.

**Data:** `employees` from Problem 16

<details>
<summary>Hint</summary>

Number the sorted salaries and count them. The median is the middle row, or the average of the two middle rows when the count is even.

</details>

<details>
<summary>Solution</summary>

```sql
WITH ordered AS (
    SELECT
        salary,
        ROW_NUMBER() OVER (ORDER BY salary) AS rn,
        COUNT(*) OVER () AS cnt
    FROM employees
)
SELECT ROUND(AVG(salary), 2) AS median_salary
FROM ordered
WHERE rn IN (FLOOR((cnt + 1) / 2), FLOOR((cnt + 2) / 2));
```

**Output:**

| median_salary |
|---|
| 72500.00 |

**Why it works:** With 6 salaries, the two positions are 3 and 4 (70000 and 75000), and their average is 72,500. With an odd count, both formulas give the same middle position. MySQL has no `MEDIAN` function, so this pattern is a favorite interview question.

</details>

---
⬅️ Previous: [MySQL essentials](08_MySQL_Essentials.md) · 🏠 [Group home](README.md) · ➡️ Next: [SQL cheat sheet](10_Cheat_Sheet.md)
