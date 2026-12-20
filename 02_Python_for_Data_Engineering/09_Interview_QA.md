# Python for Data Engineering: Interview Questions and Answers

> **Group:** 02 · Python for Data Engineering · **Study time:** about 15 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What is Python, and why do data engineers use it?

**Answer:** Python is an interpreted, dynamically typed language that is easy to read. Data engineers use it because the main data tools speak Python: PySpark, Pandas, and the cloud client libraries for BigQuery and GCS. It is also great for small glue scripts around a pipeline.

### Q2. What is the difference between a list and a tuple?

**Answer:** Both keep items in order. A list is mutable, so you can add, remove or change items. A tuple is immutable. Because a tuple cannot change, it can be a dict key, for example `(store_id, sku_id)` as a composite key.

### Q3. When would you use a set instead of a list?

**Answer:** When I need unique values or fast membership checks. A set lookup uses a hash, so it stays fast at any size, while a list scans item by item. For example, I load the known store IDs into a set and check every sales row against it.

### Q4. What are mutable and immutable types?

**Answer:** A mutable object can change in place: list, dict, set. An immutable object cannot: int, float, str, bool, tuple. Methods on immutable objects return new objects, like `name.upper()`.

### Q5. What is the difference between `==` and `is`?

**Answer:** `==` checks if two values are equal. `is` checks if two names point to the same object in memory. Use `is` only for `None`: `if qty is None`.

### Q6. Why is `0.1 + 0.2` not equal to `0.3`?

**Answer:** Floats are stored in binary, and 0.1 has no exact binary form, so the result is `0.30000000000000004`. For money and business values, I use `Decimal` built from strings in Python, or `DECIMAL` in SQL.

**If they dig deeper:** `math.floor(1.13 * 100) / 100` gives 1.12, because `1.13 * 100` is `112.99999999999999`. That is the float trap behind decimal-safe truncation.

### Q7. What are `*args` and `**kwargs`?

**Answer:** `*args` collects any number of extra positional arguments into a tuple. `**kwargs` collects extra keyword arguments into a dict. They let a function, or a decorator's wrapper, accept any arguments and pass them on.

### Q8. What is a lambda function?

**Answer:** A small, unnamed, one-line function, like `lambda p: p[2]`. It is handy as a sort key: `sorted(products, key=lambda p: p[2])`. For anything longer, a normal `def` is clearer.

### Q9. What is a list comprehension?

**Answer:** A short way to build a list from another collection, with an optional filter: `[a for a in amounts if a >= 500]`. Dict and set comprehensions work the same way. They are usually clearer and a little faster than a loop with `append`.

### Q10. What does `if __name__ == "__main__":` do?

**Answer:** The code under it runs only when the file is run directly, not when it is imported. So tests can import functions from my job file without starting the whole job.

### Q11. What is a virtual environment, and why use one?

**Answer:** A private folder of packages for one project. Two projects can then use different library versions safely. Together with a pinned `requirements.txt`, it makes the same code run the same way on my laptop, in CI and in production.

### Q12. What is truthiness, and why can `if not qty:` be a bug?

**Answer:** In an `if`, values like `0`, `""`, `[]` and `None` count as false. So `if not qty:` treats a real quantity of 0, an empty shelf, as missing. To check for missing values, I write `if qty is None:`.

## Level 2: Working knowledge

### Q13. What is the problem with a mutable default argument?

**Answer:** Python creates the default value once, when the function is defined. With `def add(x, items=[])`, every call shares the same list, so it keeps growing. The fix is `items=None` and creating a new list inside the function.

### Q14. What is the difference between a shallow copy and a deep copy?

**Answer:** A shallow copy creates a new outer object but shares the inner objects, so changing a nested list shows up in both. A deep copy, `copy.deepcopy()`, copies every level. And `b = a` copies nothing at all.

### Q15. How do you handle exceptions in Python?

**Answer:** With `try`/`except`/`else`/`finally`. I catch only the errors I expect, like a `ValueError` on a bad number. `else` runs when no error happened, and `finally` always runs, for cleanup. For business-rule failures, I raise a custom exception such as `DataValidationError`.

**If they dig deeper:** I never write `except Exception: pass`. It hides real bugs and lets the job "succeed" with wrong data.

### Q16. Why use `logging` instead of `print` in a pipeline?

**Answer:** Log lines carry a timestamp, a level and the logger name. I can hide DEBUG detail in production without changing code, and logs can go to a file or Cloud Logging, where the team can search and alert on them.

### Q17. What is a generator, and why is it useful for big files?

**Answer:** A generator is a function that uses `yield` to produce one value at a time. It keeps only the current value in memory, so it can process a file much bigger than RAM, row by row. A generator can be used only once.

### Q18. What is a decorator? Give an example.

**Answer:** A decorator is a function that wraps another function to add behavior without changing its code. Common examples are timing, logging and retries. A retry decorator, for example, catches a `ConnectionError`, waits a bit longer each time, and tries again a few times.

### Q19. What is the difference between `__str__` and `__repr__`?

**Answer:** `__str__` gives friendly text for people, used by `print()`. `__repr__` gives an exact text for developers, used in the console and inside lists. A good `__repr__` looks like the code that creates the object.

### Q20. What are `__init__` and `self`?

**Answer:** `__init__` is the constructor: it runs when an object is created and sets its starting attributes. `self` is the object itself, passed automatically as the first argument of every method.

### Q21. How does the `with` statement work?

**Answer:** `with` uses a context manager. It runs setup code at the start and guaranteed cleanup at the end, even if an error happens. `with open(...)` always closes the file; database connections and locks use the same pattern.

### Q22. You read a CSV with `csv.DictReader`. What type are the values?

**Answer:** Every value is a string, including numbers like `'10'`, and an empty field is an empty string `''`, not `None`. So I check for `''` and then convert with `int()` or `float()`.

### Q23. What are `Counter` and `defaultdict` used for?

**Answer:** `Counter` counts how often each value appears and has `most_common()`. `defaultdict` gives a missing key a starting value, like `0.0` or `[]`. Both remove a lot of "if key not in dict" code when grouping and totaling.

### Q24. In Pandas, why does an integer column become `float64`?

**Answer:** Because it has a missing value. Pandas stores missing numbers as NaN, and NaN is a float, so the whole column becomes float. After handling the nulls I convert back with `astype("int64")`, or I use the nullable `Int64` type.

### Q25. In Pandas, how do you find rows that have no match in another table?

**Answer:** I do a left `merge` with `indicator=True` and keep rows where `_merge == "left_only"`. A shorter way is `~df["store_id"].isin(stores_df["store_id"])`. On the practice data, both find the sale from unknown store 999.

## Level 3: Advanced and scenario questions

### Q26. Your Python script runs out of memory reading a 5 GB CSV. What do you do?

**Answer:** First, I avoid loading everything at once: I read line by line with a generator, or use `pd.read_csv(..., chunksize=...)` and process one chunk at a time. I also read only the needed columns with `usecols`. If the data keeps growing, the right move is PySpark on a cluster.

### Q27. A BigQuery call in your script sometimes fails with a timeout. How do you make it reliable?

**Answer:** I retry only temporary errors, like timeouts and connection errors, a few times with backoff, and I log each attempt. If it still fails, the script fails loudly so the alert fires. I never retry errors that will always fail, like bad SQL.

### Q28. You must re-run last Tuesday's load. How should the script be designed for that?

**Answer:** The job takes the business date as an argument, like `--run-date 2025-03-01`, instead of using today's date. The write is idempotent: it replaces only that day's output, so running twice gives the same result. Then a re-run needs no code change.

### Q29. How do you keep credentials out of your code?

**Answer:** I use Application Default Credentials. In production, the job runs as a service account attached to the machine, so there is no key file. Settings come from environment variables, and key files never go into Git; I add them to `.gitignore`.

### Q30. What is the GIL?

**Answer:** The Global Interpreter Lock lets only one thread run Python code at a time in standard Python. So threads help with waiting work, like network calls, but not with heavy calculation. For heavy work, use multiple processes, or Spark, which spreads work across many machines.

**If they dig deeper:** See [Operating system essentials](../04_DBMS_and_Operating_Systems/03_Operating_System_Essentials.md) for processes vs threads.

### Q31. How do you decide between Pandas and PySpark?

**Answer:** By data size and growth. If the data fits comfortably in one machine's memory, Pandas is simpler and faster to write. If it does not, or the job must scale, I use PySpark. Our daily store sales, about 4 million rows a day, run in PySpark on Dataproc.

## Questions about your CV

### Q32. Where have you used Python in your work?

**Answer:** Python is my main language. My Fairway Stores pipeline at Intelligic is PySpark, which is Python on Spark. I built the ActiveMQ message bridge as a small Python service using the STOMP protocol. In my internship, I built ai-analytics-agent in Python with Hugging Face, the BigQuery client, Pandas and Matplotlib.

### Q33. How did you prepare the datasets for ai-analytics-agent?

**Answer:** I wrote Python scripts and BigQuery SQL to extract, clean and prepare the tables the agent queried. I gave the columns clear names and created simple views, so the questions mapped easily to the right columns. Clean, well-named tables made the generated SQL more accurate.

### Q34. How does your Python message bridge handle failures?

**Answer:** It acknowledges a message only after processing it successfully, so a crash leads to redelivery, not loss. Failed calls are retried with backoff. A message that keeps failing goes to ActiveMQ's dead letter queue, so it cannot block the others. Message IDs make duplicates harmless, and every step writes structured logs.

### Q35. How did you validate the agent's generated queries and outputs?

**Answer:** I built a test set of about 50 questions with known correct answers. I ran the agent on them, compared its query results with the expected results, and checked the charts. Before any generated query ran, the agent checked that it was SELECT-only, used known tables, had a LIMIT, and passed a BigQuery dry run.

---
⬅️ Previous: [Python cheat sheet](08_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: SQL and MySQL](../03_SQL_and_MySQL/README.md)
