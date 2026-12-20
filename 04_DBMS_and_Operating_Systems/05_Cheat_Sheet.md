# DBMS and Operating Systems: Cheat Sheet

> **Group:** 04 · DBMS and Operating Systems · **Study time:** about 5 minutes · Use this for revision, not first-time learning.

## DBMS basics

| Term | One line |
|---|---|
| Data vs information | Raw facts vs facts with meaning for a decision |
| DBMS | Software that stores, protects and queries data |
| RDBMS | DBMS with tables linked by keys, queried with SQL (MySQL) |
| Schema vs instance | Structure (rarely changes) vs data at a moment |
| Three levels | External (views) · conceptual (tables) · internal (files, indexes) → data independence |
| File-system problems | Redundancy, inconsistency, hard queries, no integrity, unsafe sharing, no security, poor recovery |

## ER model and keys

- Entity (thing), attribute (simple, composite, derived, multi-valued), relationship, cardinality 1:1, 1:N, M:N.
- M:N needs a junction table (`inventory` links stores and products).

| Key | Rule | Example |
|---|---|---|
| Super | Any unique column set | `{store_id, city}` |
| Candidate | Minimal super key | `{sku_id}`, `{product_name}` |
| Primary | Chosen candidate; unique, never NULL | `sku_id` |
| Alternate | Candidate not chosen | `product_name` |
| Foreign | Must match a key in another table | `inventory.store_id` |
| Composite | Two or more columns | `(snapshot_date, store_id, sku_id)` |
| Natural / surrogate | Business ID / system ID | `sale_id` / `AUTO_INCREMENT` key |

Integrity: domain (type, CHECK) · entity (PK unique, not NULL) · referential (FK exists) · key (UNIQUE).

## Normalization

| Form | Rule | Fix |
|---|---|---|
| 1NF | Atomic values, no lists in a cell | One row per value |
| 2NF | No partial dependency on part of a composite key | Move to its own table |
| 3NF | No transitive dependency (non-key → non-key) | `cities (city, region)` |
| BCNF | Every determinant is a candidate key | Split on the offending dependency |

Anomalies: insert, update, delete. "The key, the whole key, and nothing but the key." Denormalize on purpose for read-heavy reporting.

## Transactions and concurrency

- ACID: **A**tomic (all or nothing) · **C**onsistent (rules hold) · **I**solated (no half-done views) · **D**urable (survives crashes).
- `START TRANSACTION` · `COMMIT` · `ROLLBACK` · `SAVEPOINT name` · `ROLLBACK TO SAVEPOINT name`.

| Level | Dirty | Non-repeatable | Phantom |
|---|---|---|---|
| READ UNCOMMITTED | Yes | Yes | Yes |
| READ COMMITTED | No | Yes | Yes |
| REPEATABLE READ (InnoDB default) | No | No | Mostly no in InnoDB |
| SERIALIZABLE | No | No | No |

- Lost update fix: `SET qty = qty - 2` or `SELECT ... FOR UPDATE`.
- Shared lock = many readers; exclusive lock = one writer. InnoDB: row locks + MVCC snapshots.
- DB deadlock: InnoDB rolls one back (error 1213). Lock rows in the same order, keep transactions short, retry.

## Indexes

- B-tree: sorted, balanced pages; millions of rows in 3–4 page reads; good for `=`, ranges, `ORDER BY`.
- Clustered = the table in index order (InnoDB primary key, one per table). Secondary = separate, stores the PK.
- Pros: fast reads. Cons: slower writes, more space.

SQL vs NoSQL: fixed schema + ACID vs flexible schema + scale-out. CAP: during a network partition, choose consistency or availability.

## Operating systems

| Term | One line |
|---|---|
| Kernel / user mode | Full hardware access / limited; programs use system calls |
| Program / process / thread | File on disk / running program with own memory / execution path sharing process memory |
| States | New → Ready → Running → Waiting → Ready … → Terminated |
| PCB | Process ID card: state, program counter, registers, memory, files, priority |
| Context switch | Save one PCB, load another; costs time |

Scheduling (bursts 6, 3, 1, all at time 0): FCFS avg wait 5.00 · SJF 1.67 (optimal) · Priority 4.00 · Round Robin q=2 4.33. Waiting = finish − arrival − burst.

| Sync tool | Lets in |
|---|---|
| Mutex | One thread; only the owner unlocks |
| Semaphore | Up to N threads |

Deadlock needs all four: mutual exclusion, hold and wait, no preemption, circular wait. Prevent (same order), avoid (Banker's algorithm), detect and recover. Starvation → fix with aging.

Memory: virtual memory → pages in RAM frames via page table · page fault = load from disk · thrashing = constant swapping · segmentation = variable-size parts.

Python GIL: one thread runs Python code at a time → threads for waiting work, processes or Spark for CPU work.

## In data engineering

| OS/DBMS idea | In a pipeline |
|---|---|
| Processes, cores | Spark driver and executors are JVMs; 1 core = 1 task at a time |
| Paging | Spark spills to disk when memory is short (slow) |
| Out of memory | `collect()` → driver OOM; skew → executor OOM |
| Context-switch overhead | Many small files = per-file overhead |
| Transactions, idempotency | Replace the day's data, never double it on a re-run |

Linux: `ls` `cd` `pwd` `cat` `head` `tail -f` `grep` `wc -l` `ps` `top` `kill` `df -h` `du -sh` `chmod` `ssh` `scp` `crontab`. Cron: `minute hour day month weekday command`; `0 2 * * *` = daily at 02:00 (same format as Cloud Scheduler).

## Must remember

- Candidate keys are minimal super keys; one becomes the primary key.
- 2NF kills partial dependencies; 3NF kills transitive ones.
- MySQL InnoDB default isolation is REPEATABLE READ.
- Deadlock = circular wait; starvation = never getting a turn.
- SJF gives the lowest average waiting time; Round Robin gives the best response.

---
⬅️ Previous: [OS and DBMS in data engineering](04_OS_And_DBMS_In_Data_Engineering.md) · 🏠 [Group home](README.md) · ➡️ Next: [DBMS and OS interview questions and answers](06_Interview_QA.md)
