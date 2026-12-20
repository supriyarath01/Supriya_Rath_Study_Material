# Retail Domain Basics: Interview Questions and Answers

> **Group:** 01 · Retail Domain Basics · **Study time:** about 10 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is a SKU?

**Answer:** A SKU, or stock keeping unit, is the code for one exact version of a product. "Milk" is a product, but "Milk 1L" and "Milk 500 ml" are two different SKUs. Each SKU has its own price, stock and sales, so retail data is tracked per SKU.

### Q2. What data does a point of sale system produce?

**Answer:** The POS is the checkout system, and it records every sale. The store's systems turn these records into sales lines: date, store, SKU, quantity and amount. Every night, these lines go to the central data platform as daily sales files.

### Q3. What is the difference between on-hand, on-order and in-transit stock?

**Answer:** On-hand is what is physically in the store now. On-order is ordered but not yet shipped. In-transit is shipped and on the way. Planners add all three to get the available stock.

### Q4. What is a stock-out, and why is overstock also bad?

**Answer:** A stock-out means the store has zero units of a SKU, so it loses sales. Overstock is the opposite: too much stock. It locks up cash, fills storage, and fresh items expire. Good replenishment avoids both.

### Q5. What is replenishment?

**Answer:** Replenishment is refilling store stock: deciding how much of each SKU to send to each store, and when. It uses the forecast, current stock, lead time and safety stock. In my project, the curated data fed the replenishment planning team every morning.

### Q6. What is lead time?

**Answer:** Lead time is the time between placing an order and having the stock on the shelf. If the warehouse needs 2 days to deliver, the lead time is 2 days. The store keeps selling while it waits, so the order must cover those days.

### Q7. What is safety stock?

**Answer:** Safety stock is extra stock kept as a buffer against surprises, such as demand above the forecast or a late delivery. More safety stock means fewer stock-outs but more money tied up.

**If they dig deeper:** A common formula is Z × σ × √(lead time), where Z sets the service level and σ is the standard deviation of daily demand.

## Level 2: Working knowledge

### Q8. How do you calculate a reorder point? Give an example.

**Answer:** Reorder point = daily forecast × lead time + safety stock. For store 101 and Milk 1L in my practice data, the forecast is about 11.28 a day, the lead time is 2 days, and safety stock is about 4.92. That gives about 27.47 units. The store has 25, so it should order now.

### Q9. How does a planner decide how much to order?

**Answer:** A common rule fills the store up to a target stock. Target stock covers the lead time plus the days until the next order, plus safety stock. The order quantity is target stock minus available stock, rounded up to whole units or full cases.

### Q10. What is days of cover?

**Answer:** Days of cover is on-hand stock divided by average daily demand. It tells you how many days the stock will last. For example, 25 units with demand of 11.28 a day gives about 2.2 days. Low cover warns of a stock-out; high cover warns of overstock.

### Q11. What is the usual grain of retail planning data, and why?

**Answer:** The grain is what one row represents, and in retail planning it is store × SKU × day. Replenishment decisions are made at exactly that level: how much of this SKU this store needs for this day. Totals at store or chain level would hide where stock is running out.

### Q12. Name a few retail KPIs and how you calculate them.

**Answer:** Total sales is the sum of amounts, and average selling price is total sales divided by units sold. Sell-through rate is units sold divided by units sold plus units left. Stock-out rate is the share of store-SKUs with zero stock. Days of cover is on-hand divided by daily demand.

## Level 3: Advanced and scenario questions

### Q13. Planners say store 102 shows zero eggs, but the store manager says the shelf is full. How do you investigate?

**Answer:** I would first check whether our data is stale or wrong. Did today's inventory file arrive, and what is its snapshot date? Then I compare the raw file with the curated table for that store and SKU, to see if our pipeline changed the value. I also check for a new or changed SKU code. Then I tell the planners what I found and fix the source of the problem.

### Q14. One store's sales doubled for a single day in the report. What could cause it?

**Answer:** The most likely cause is the same data loaded twice, for example when a store system resends its file. I would count rows per sale_id for that store and day to confirm duplicates. I have seen exactly this in my project. It led to the rule "keep the latest record per sale_id", and our validation checks catch it now.

### Q15. Why do planners want 2-decimal values, and why truncate instead of round?

**Answer:** Nobody ships 0.000000000001 of a milk packet, so 2 decimals is the business precision. Long decimals also make files bigger and cause false mismatches between systems. Truncation cuts the extra digits and never rounds up, so a quantity is never overstated. The client chose truncation as the business rule.

## Questions about your CV

### Q16. Your CV says you work in the retail domain. What retail data did you handle?

**Answer:** At Intelligic Software, I work for Fairway Stores, a retail chain. My pipeline reads the daily sales and inventory files from the stores, cleans them, and builds curated store-SKU-day data. I also worked on the Safety Stock merger, which joins forecast and safety stock values before replenishment planning.

### Q17. What is the Safety Stock merger, and what did you change in it?

**Answer:** The Safety Stock merger is a Spark step that runs after forecasting. It joins forecast quantities with safety stock values for each store, SKU and day. The values had long decimals, like 4.918273645123, so I implemented Precision Truncate: every value is cut to 2 decimals, done in a decimal-safe way. I validated it in BigQuery: the same row count, and every value within 0.01 of the original.

### Q18. Who used the data from your pipeline, and how did that shape your work?

**Answer:** The replenishment planning team and the reporting dashboards, through BigQuery. Planners decide every morning how much stock each store gets, so the data had to be correct and on time. That is why the job runs at about 2 AM and every job has a validation script before anyone uses the data.

---
⬅️ Previous: [Cheat sheet](04_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Python for Data Engineering](../02_Python_for_Data_Engineering/README.md)
