# DBMS and Operating Systems: Interview Questions and Answers

> **Group:** 04 · DBMS and Operating Systems · **Study time:** about 20 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is a DBMS, and why is it better than storing data in files?

**Answer:** A DBMS is software that stores, protects and queries data. Compared with plain files, it removes redundancy and inconsistency, enforces integrity rules, lets many users work at once safely with transactions and locks, controls access, and recovers after a crash. It also lets you ask new questions with SQL instead of writing a new program each time.

### Q2. What is the difference between a DBMS and an RDBMS?

**Answer:** An RDBMS is a DBMS that stores data in tables and links them with primary and foreign keys, and it is queried with SQL. MySQL, PostgreSQL and Oracle are RDBMSs. A general DBMS may use other models, like documents or key-value pairs.

### Q3. What is the difference between a schema and an instance?

**Answer:** The schema is the structure: tables, columns, types and constraints. It rarely changes. An instance is the data stored at a given moment, which changes with every insert, update and delete.

### Q4. Explain super, candidate, primary, alternate and foreign keys.

**Answer:** A super key is any set of columns that uniquely identifies a row. A candidate key is a minimal super key. The primary key is the candidate key we choose, and it can never be NULL; the remaining candidate keys are alternate keys. A foreign key is a column that must match a key in another table, like `inventory.store_id` pointing to `stores.store_id`.

### Q5. What is the difference between a natural key and a surrogate key?

**Answer:** A natural key has business meaning, like a SKU code or a sale ID from the store system. A surrogate key is a meaningless ID created by the system, like an AUTO_INCREMENT number. Surrogate keys never change and join fast, so data warehouses often use them, while keeping the natural key for lookups.

### Q6. What is normalization, and why do we do it?

**Answer:** Normalization is organizing tables so each fact is stored only once. It removes insert, update and delete anomalies; for example, a store's city stored on every sales row can get out of sync. The cost is more joins when reading.

### Q7. Explain 1NF, 2NF and 3NF.

**Answer:** 1NF means every cell holds one atomic value, with no lists. 2NF means no column depends on only part of a composite key. 3NF means no non-key column depends on another non-key column. In short: every column depends on the key, the whole key, and nothing but the key.

### Q8. What does ACID mean?

**Answer:** Atomicity: all operations of a transaction happen or none do. Consistency: the data moves from one valid state to another. Isolation: concurrent transactions do not see each other's half-done work. Durability: committed changes survive a crash. A stock transfer between two stores is a good example of all four.

### Q9. What do COMMIT, ROLLBACK and SAVEPOINT do?

**Answer:** COMMIT saves all changes of the current transaction permanently. ROLLBACK undoes them. SAVEPOINT sets a marker inside a transaction, so `ROLLBACK TO SAVEPOINT` can undo only the work after it and keep the rest.

### Q10. What is the difference between a process and a thread?

**Answer:** A process is a running program with its own memory space. A thread is a path of execution inside a process, and threads share that process's memory. Threads are cheaper and communicate faster, but they need locks to avoid corrupting shared data.

### Q11. What does an operating system do? What are kernel mode and user mode?

**Answer:** The OS manages the CPU, memory, files and devices, and lets programs share them safely. The kernel runs in kernel mode with full hardware access; normal programs run in user mode with limited access and ask the kernel for services through system calls. This protects the system from buggy programs.

### Q12. What is a deadlock, and what conditions cause it?

**Answer:** A deadlock is when processes wait for each other forever, each holding a resource the other needs. It needs four conditions at once: mutual exclusion, hold and wait, no preemption, and circular wait. Breaking any one, usually by taking resources in a fixed order, prevents it.

## Level 2: Working knowledge

### Q13. What is BCNF, and how is it different from 3NF?

**Answer:** BCNF requires that for every functional dependency X → Y, X is a candidate key. 3NF allows one exception: Y may be part of a candidate key. So BCNF is stricter. Violations are rare and appear only with overlapping candidate keys.

### Q14. What is denormalization, and when would you use it?

**Answer:** Denormalization adds redundancy on purpose to make reads faster, for example copying region into a sales summary table so reports need no join. I use it in warehouses and reporting tables, which a pipeline writes once and many people read. Transactional systems stay normalized.

### Q15. Explain dirty reads, non-repeatable reads and phantom reads.

**Answer:** A dirty read sees another transaction's uncommitted change, which may be rolled back. A non-repeatable read gets a different value when reading the same row twice, because another transaction committed a change in between. A phantom read gets new rows when running the same query twice, because another transaction inserted them.

### Q16. What are the isolation levels, and what is MySQL's default?

**Answer:** READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ and SERIALIZABLE, each preventing more anomalies at the cost of concurrency. MySQL InnoDB defaults to REPEATABLE READ. With MVCC snapshots and gap locks, InnoDB also prevents most phantom reads at that level.

### Q17. What is the difference between shared and exclusive locks?

**Answer:** A shared lock is for reading: many transactions can hold it on the same row at once. An exclusive lock is for writing: only one transaction can hold it, and it blocks other locks on that row. InnoDB locks individual rows, while MyISAM locks whole tables.

### Q18. How does a B-tree index speed up a query?

**Answer:** A B-tree keeps keys sorted in a balanced tree of pages. To find a key, the database reads the root, then follows one branch down to the right leaf, so even millions of rows need only 3 or 4 page reads instead of a full scan. Because the keys are sorted, it also handles ranges and ORDER BY well.

### Q19. What is the difference between a clustered and a non-clustered index?

**Answer:** A clustered index stores the table rows themselves in index order, so there is only one per table; in InnoDB it is the primary key. A non-clustered, or secondary, index is a separate structure that points to the rows; in InnoDB it stores the primary key value to find the row.

### Q20. What are process states, and what is a context switch?

**Answer:** A process moves between new, ready, running, waiting and terminated. A context switch is when the CPU stops one process and starts another: the OS saves the first process's state in its process control block and loads the next one's. Switches enable multitasking but cost time.

### Q21. Which CPU scheduling algorithm gives the lowest average waiting time?

**Answer:** Shortest Job First. For three jobs with bursts 6, 3 and 1 arriving together, FCFS gives an average wait of 5.00, while SJF gives 1.67. Its weaknesses are that job lengths must be known and long jobs can starve. Round Robin is fairer and more responsive for interactive systems.

### Q22. What is the difference between a mutex and a semaphore?

**Answer:** A mutex is a lock that lets exactly one thread into a critical section, and only its owner can release it. A semaphore is a counter that lets up to N threads in, for example limiting a pool to 5 database connections. A semaphore with N = 1 behaves much like a mutex.

### Q23. Explain virtual memory, paging, page faults and thrashing.

**Answer:** Virtual memory gives each process its own large address space, mapped by the OS onto RAM and disk. Paging splits memory into fixed-size pages placed in RAM frames, tracked by a page table. A page fault happens when a needed page is not in RAM and must be loaded from disk. Thrashing is when page faults are so frequent that the system does almost no real work.

### Q24. How do you handle deadlocks: prevention, avoidance or detection?

**Answer:** Prevention breaks one of the four conditions, for example by always taking resources in the same order. Avoidance checks every request and grants it only if the system stays in a safe state; Banker's algorithm is the classic method. Detection lets deadlocks happen, finds the cycle and rolls back or kills one process, which is what MySQL InnoDB does.

### Q25. What is starvation?

**Answer:** Starvation is when a ready process never gets its turn because others keep going first, for example a low-priority job under priority scheduling. Unlike deadlock, the system keeps working; just one process is left behind. The fix is aging: raising a process's priority the longer it waits.

### Q26. What is a race condition, and how do you prevent it?

**Answer:** A race condition is when threads use shared data at the same time and the result depends on timing. `stock += 1` is really read, add and write, so two threads can lose an update. I protect the critical section with a lock, so only one thread runs it at a time.

## Level 3: Advanced and scenario questions

### Q27. Two jobs that update stock keep failing with "Deadlock found when trying to get lock". What do you do?

**Answer:** It is a database deadlock: the jobs lock the same rows in different orders. InnoDB rolls one back to break it. I make both jobs lock rows in the same order, for example sorted by store_id and sku_id, keep each transaction short, and add a retry for the deadlock error. If possible, I schedule the jobs so they do not overlap.

### Q28. A Spark job started failing with out-of-memory errors after someone added a `collect()`. Why?

**Answer:** `collect()` pulls every row of the DataFrame into the driver, which is a single JVM process with limited memory. On big data, the driver runs out of memory. I would remove it and write the result to storage instead, or use `take(n)` or `show()` to look at a few rows.

### Q29. A daily load was re-run and the data doubled. How do you prevent this?

**Answer:** Make the load idempotent: re-running a day must replace that day's data, not append to it. In a database, I delete the day's rows and insert the new ones inside one transaction. In a data lake, I overwrite only that date's partition. Then any number of re-runs gives the same result.

### Q30. Your Python script uses 8 threads for a heavy calculation but is no faster. Why?

**Answer:** Because of the GIL: in standard Python only one thread runs Python code at a time, so threads do not speed up CPU-heavy work. Threads help with waiting work, like network calls. For heavy calculation I would use the `multiprocessing` module, or Spark for large data.

### Q31. When would you choose NoSQL over SQL? What does CAP say?

**Answer:** I choose NoSQL for flexible or fast-changing structures, or for massive scale-out with simple access patterns, like user sessions or event logs. For relational data that needs joins and ACID transactions, I choose SQL. CAP says that during a network partition, a distributed system must choose between consistency and availability.

### Q32. A server's disk is full and your job cannot write logs. Which commands help?

**Answer:** `df -h` shows which disk is full. `du -sh` on the main folders shows what is using the space, and `ls -lh` lists large files. Then I clean up safely, for example old logs or temporary files, and fix the cause, such as a missing log rotation.

## Questions about your CV

### Q33. How did you use DBMS concepts in your MCA project?

**Answer:** My Online Food Ordering System stored its data in MySQL in normalized tables: customers, menu items, orders and order items, linked by primary and foreign keys. Order items work as the link between orders and menu items. Placing an order was one transaction, so the order and its items were saved together or rolled back together.

### Q34. Where do DBMS concepts show up in your data engineering work?

**Answer:** My BigQuery validation scripts check integrity rules on every job's output: no duplicate business keys, no NULL keys, and every store in the output exists in the store master list. Re-runs are safe because the pipeline overwrites only that day's partition. And the reporting tables are pre-aggregated, a deliberate kind of denormalization for fast reads.

### Q35. How do OS concepts help you understand your Spark pipeline?

**Answer:** My pipeline runs on Dataproc, where Spark's driver and executors are JVM processes and each core runs one task at a time. When a job is slow or fails, I think in OS terms: is an executor short of memory and spilling to disk, is one partition much bigger than the others, or are there too many small files? These ideas guide the fix.

---
⬅️ Previous: [DBMS and OS cheat sheet](05_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Data Engineering Concepts](../05_Data_Engineering_Concepts/README.md)
