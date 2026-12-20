# Exceptions, Collections, JDBC and Java 8

> **Group:** 11 · Java · **Lesson 3 of 4** · **Study time:** about 35 minutes
>
> **You will learn:**
> - the exception hierarchy, checked vs unchecked exceptions, `throw` vs `throws`, and try-with-resources
> - the main collections (List, Set, Map, Queue), generics, and how a HashMap works inside
> - Java 8 lambdas, functional interfaces, the Stream API and `Optional`
> - threads in brief: `Thread`, `Runnable`, `ExecutorService`, `synchronized`
> - JDBC with MySQL: connections, `PreparedStatement` against SQL injection, and transactions

## 1. The big picture, in plain words

Lessons 1 and 2 covered the language and OOP. Real programs also need to handle errors, hold groups of objects, process data in a clear way, do several things at once, and talk to a database. Java's standard library covers all five, and your Online Food Ordering System used most of them.

## 2. Exceptions

An **exception** is an event that interrupts normal flow, like a missing file or a bad number. All exceptions come from the class `Throwable`. The diagram shows the main branches.

```mermaid
flowchart TD
    A["Throwable"] --> B["Error<br/>serious JVM problems,<br/>like OutOfMemoryError"]
    A --> C["Exception"]
    C --> D["Checked exceptions<br/>IOException, SQLException"]
    C --> E["RuntimeException<br/>unchecked"]
    E --> F["NullPointerException,<br/>NumberFormatException,<br/>IllegalArgumentException"]
```

| | Checked exception | Unchecked exception |
|---|---|---|
| Extends | `Exception` (but not `RuntimeException`) | `RuntimeException` |
| Compiler rule | Must be caught or declared with `throws` | No rule |
| Usually means | Something outside the program failed: file, network, database | A bug in the code: null reference, bad argument |
| Examples | `IOException`, `SQLException` | `NullPointerException`, `ArithmeticException` |

```java
public class Main {
    public static void main(String[] args) {
        try {
            placeOrder(0);
        } catch (InvalidQuantityException e) {           // checked: must be caught or declared
            System.out.println("Order rejected: " + e.getMessage());
        } finally {
            System.out.println("finally always runs");
        }

        try {
            int qty = Integer.parseInt("two");           // unchecked: NumberFormatException
        } catch (NumberFormatException e) {
            System.out.println("Not a number: " + e.getMessage());
        }
    }

    static void placeOrder(int qty) throws InvalidQuantityException {   // throws: may pass it on
        if (qty <= 0) {
            throw new InvalidQuantityException("quantity must be at least 1, got " + qty);
        }
        System.out.println("Order placed for " + qty);
    }
}

class InvalidQuantityException extends Exception {      // extends Exception: a checked exception
    InvalidQuantityException(String message) { super(message); }
}
```

**Output:**

```text
Order rejected: quantity must be at least 1, got 0
finally always runs
Not a number: For input string: "two"
```

- **`throw`** raises an exception right now: `throw new InvalidQuantityException(...)`.
- **`throws`** in a method signature warns callers that the method may pass this exception on.
- A **custom exception** extends `Exception` (checked) or `RuntimeException` (unchecked) and names the problem clearly.
- **`finally`** always runs, error or not, so it is the place for cleanup.

### try-with-resources

A **resource** is something that must be closed: a file, a database connection. **try-with-resources** (Java 7+) closes it automatically at the end of the block, even when an exception happens. Any class that implements `AutoCloseable` works.

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
    public static void main(String[] args) {
        try (BufferedReader reader = new BufferedReader(new FileReader("sample_data/stores.csv"))) {
            reader.readLine();                            // skip the header line
            String line;
            while ((line = reader.readLine()) != null) {
                String[] parts = line.split(",");
                System.out.println(parts[0] + " is in " + parts[2]);
            }
        } catch (IOException e) {                         // checked: file problems
            System.out.println("Could not read the file: " + e.getMessage());
        }                                                 // the reader is closed automatically
    }
}
```

**Output:**

```text
101 is in Pune
102 is in Mumbai
103 is in Bhubaneswar
```

> ⚠️ **Common mistake:** Catching `Exception` and doing nothing (`catch (Exception e) {}`). The error disappears, the program continues with bad data, and nobody knows why. Catch specific exceptions, and log or rethrow what you cannot handle.

## 3. Collections and generics

The **Collections Framework** gives ready-made containers. **Generics**, the `<String>` part, fix the type of the elements, so the compiler stops you from putting a `MenuItem` into a list of Strings.

| Interface | Ordered? | Duplicates? | Main classes |
|---|---|---|---|
| `List` | Yes, by position | Yes | `ArrayList` (fast index access), `LinkedList` (fast insert/remove at the ends) |
| `Set` | Depends | No | `HashSet` (no order, fastest), `TreeSet` (sorted), `LinkedHashSet` (insertion order) |
| `Map` (key → value) | Depends | Keys: no | `HashMap` (no order), `TreeMap` (sorted keys), `LinkedHashMap` (insertion order) |
| `Queue` | First in, first out | Yes | `ArrayDeque`, `LinkedList`, `PriorityQueue` |

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        List<String> soldSkus = new ArrayList<>(List.of("SKU001", "SKU002", "SKU001"));
        Set<String> uniqueSkus = new HashSet<>(soldSkus);          // duplicates removed
        Set<String> sortedSkus = new TreeSet<>(soldSkus);          // unique and sorted
        System.out.println(soldSkus + " " + uniqueSkus.size() + " " + sortedSkus);

        Map<String, Integer> stock = new HashMap<>();
        stock.put("SKU001", 25);
        stock.put("SKU002", 4);
        stock.merge("SKU001", -5, Integer::sum);                  // change an existing value
        System.out.println(stock.get("SKU001") + " " + stock.getOrDefault("SKU009", 0));

        Map<Integer, String> stores = new TreeMap<>(Map.of(103, "Riverside", 101, "Downtown", 102, "Lakeside"));
        System.out.println(stores);                               // keys come out sorted

        Queue<String> kitchen = new ArrayDeque<>();               // first in, first out
        kitchen.offer("order 1");
        kitchen.offer("order 2");
        System.out.println(kitchen.poll() + " first, then " + kitchen.peek());
    }
}
```

**Output:**

```text
[SKU001, SKU002, SKU001] 2 [SKU001, SKU002]
20 0
{101=Downtown, 102=Lakeside, 103=Riverside}
order 1 first, then order 2
```

**ArrayList vs LinkedList:** an `ArrayList` stores elements in an array, so reading by index is very fast; inserting in the middle shifts elements. A `LinkedList` links nodes, so adding or removing at the ends is cheap but reading by index walks the chain. In practice, `ArrayList` is the default choice.

## 4. How a HashMap works

A **HashMap** stores key-value pairs in an array of **buckets**. The diagram shows how `stock.get("SKU001")` finds its value.

```mermaid
flowchart LR
    A["key SKU001"] -->|"hashCode"| B["hash number"]
    B -->|"pick bucket"| C["bucket 5"]
    C -->|"equals check"| D["value 25"]
```

1. Java calls the key's `hashCode()` and turns the number into a bucket index.
2. It goes to that bucket and uses `equals()` to find the exact key, because different keys can land in the same bucket (a **collision**).
3. Colliding entries are kept in a small list; since Java 8, a very crowded bucket becomes a balanced tree, so lookups stay fast.
4. When the map gets about 75% full (the **load factor**, 0.75), it doubles its buckets and redistributes the entries (**rehashing**).

So `get` and `put` take about the same short time on average, whatever the map's size. This is also why keys need correct `equals()` and `hashCode()` methods, and why mutable objects make bad keys: if a key changes, its hash changes and the entry is lost.

## 5. Java 8: lambdas, functional interfaces, streams and Optional

A **lambda** is a short, unnamed function: `s -> s.amount() >= 500`. It can be used wherever Java expects a **functional interface**: an interface with exactly one abstract method, such as `Predicate<T>` (returns boolean), `Function<T, R>` (turns T into R), `Consumer<T>` (uses T) or `Supplier<T>` (produces T). A **method reference** like `Sale::amount` is a shortcut for a lambda that just calls one method.

The **Stream API** processes collections as a pipeline of steps: `filter`, `map`, then a final step like `sum` or `collect`. Streams are lazy: nothing runs until the final step, much like Spark transformations and actions.

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    record Sale(int storeId, String skuId, double amount) {}     // a short data class (Java 16+)

    public static void main(String[] args) {
        List<Sale> sales = List.of(
            new Sale(101, "SKU001", 600.0), new Sale(101, "SKU002", 200.0), new Sale(102, "SKU001", 480.0),
            new Sale(103, "SKU004", 700.0), new Sale(101, "SKU001", 720.0), new Sale(102, "SKU003", 360.0),
            new Sale(103, "SKU005", 540.0), new Sale(102, "SKU001", 540.0), new Sale(103, "SKU004", 350.0));

        double bigTotal = sales.stream()
            .filter(s -> s.amount() >= 500)                          // a lambda: keep big sales
            .mapToDouble(Sale::amount)                               // a method reference
            .sum();
        System.out.println("total of big sales: " + bigTotal);

        Map<Integer, Double> byStore = sales.stream()
            .collect(Collectors.groupingBy(Sale::storeId, TreeMap::new,
                     Collectors.summingDouble(Sale::amount)));
        System.out.println(byStore);

        Optional<Sale> top = sales.stream().max(Comparator.comparingDouble(Sale::amount));
        System.out.println(top.map(Sale::skuId).orElse("none"));
    }
}
```

**Output:**

```text
total of big sales: 3100.0
{101=1520.0, 102=1380.0, 103=1590.0}
SKU001
```

The 9 rows are the clean sales of the practice dataset, so the store totals match the reference numbers. `groupingBy` works like SQL `GROUP BY`; passing `TreeMap::new` keeps the stores sorted. **`Optional`** is a box that may be empty; `max` returns one because an empty list has no maximum. `orElse` gives a fallback, which avoids `NullPointerException`.

> 📌 **Remember:** Java 8 features to name in an interview: lambdas, functional interfaces, the Stream API, `Optional`, default methods in interfaces, and the new date-time API (`java.time`).

## 6. Threads in brief

A **thread** runs code in parallel with other threads in the same program (the process vs thread idea is in [Operating system essentials](../04_DBMS_and_Operating_Systems/03_Operating_System_Essentials.md)). You can extend `Thread` or pass a `Runnable` to it, but the modern way is an **`ExecutorService`**: a managed pool of threads that runs tasks you submit.

```java
import java.util.concurrent.*;

public class Main {
    private static int processed = 0;

    private static synchronized void markProcessed() { processed++; }   // one thread at a time

    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);         // 2 worker threads
        Future<Integer> first = pool.submit(() -> { markProcessed(); return 101; });
        Future<Integer> second = pool.submit(() -> { markProcessed(); return 102; });
        System.out.println("stores done: " + first.get() + ", " + second.get());   // get() waits
        pool.shutdown();
        pool.awaitTermination(5, TimeUnit.SECONDS);
        System.out.println("processed: " + processed);
    }
}
```

**Output:**

```text
stores done: 101, 102
processed: 2
```

A **`Future`** holds a result that will be ready later; `get()` waits for it. **`synchronized`** lets only one thread at a time run the method, which prevents lost updates to `processed`.

## 7. JDBC: Java and MySQL

**JDBC** (Java Database Connectivity) is Java's standard API for talking to relational databases. You add the database's **driver** (for MySQL, MySQL Connector/J) to the project, and then use the same JDBC classes for any database:

| Class | Job |
|---|---|
| `DriverManager` | Opens a connection from a JDBC URL, like `jdbc:mysql://localhost:3306/food_order_db` |
| `Connection` | One session with the database; controls transactions |
| `PreparedStatement` | A SQL statement with `?` placeholders for values |
| `ResultSet` | The rows returned by a query; `next()` moves to the next row |

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class MenuItemDao {
    private static final String URL = "jdbc:mysql://localhost:3306/food_order_db";

    public void printItemsUpTo(double maxPrice, String user, String password) throws SQLException {
        String sql = "SELECT item_id, name, price FROM menu_items WHERE price <= ? ORDER BY price";
        try (Connection conn = DriverManager.getConnection(URL, user, password);
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setDouble(1, maxPrice);                   // the value travels separately from the SQL
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {                      // move to the next row
                    System.out.println(rs.getInt("item_id") + " " + rs.getString("name")
                            + " " + rs.getDouble("price"));
                }
            }
        }
    }
}
```

**Example output (yours may look slightly different)** for `printItemsUpTo(100.0, ...)`:

```text
2 Masala Tea 30.0
3 Veg Sandwich 80.0
```

### PreparedStatement and SQL injection

Building SQL by joining strings is dangerous: `"SELECT * FROM customers WHERE email = '" + email + "'"`. If a user types `' OR '1'='1` as their email, the query becomes `... WHERE email = '' OR '1'='1'` and returns every customer. This is **SQL injection**. A `PreparedStatement` sends the SQL and the values separately, so a value can never change the query's structure. It also lets the database reuse the query plan.

### Transactions in JDBC

By default, JDBC commits every statement at once (**auto-commit**). To save several statements as one unit, turn auto-commit off:

```java
conn.setAutoCommit(false);          // start a transaction
try {
    insertOrder(conn, order);       // INSERT INTO orders ...
    insertOrderItems(conn, order);  // INSERT INTO order_items ...
    conn.commit();                  // save both together
} catch (SQLException e) {
    conn.rollback();                // undo both
    throw e;
}
```

Either the order and all its items are saved, or nothing is. This is exactly how placing an order worked in your project; the full flow is in [Project: Online Food Ordering System](04_Your_Project_Online_Food_Ordering_System.md).

> 🎯 **Interview tip:** If asked "Statement or PreparedStatement?", say: "PreparedStatement, always for user input. It prevents SQL injection because values are sent separately from the SQL, and the database can reuse the plan."

## 8. Java in data engineering

Even in Python-based data work, Java is close by:

- **Apache Spark** is written in Scala and runs on the JVM. PySpark is a Python layer that talks to Spark's JVM engine through a bridge called Py4J. That is why Spark errors often show Java stack traces, and why PySpark needs Java installed.
- **Apache Kafka** and **ActiveMQ** brokers are Java applications.
- **JMS** (Java Message Service) is the standard Java API for messaging, and ActiveMQ implements it. See [ActiveMQ and the message bridge pattern](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/04_ActiveMQ_And_The_Message_Bridge_Pattern.md).

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Languages: Python, SQL, Java" and "academic project: Online Food Ordering System in Java"

Your project accessed MySQL through JDBC and saved each order in one transaction, which uses sections 2 and 7 directly. Collections held the cart and order items, and exceptions handled invalid input. Knowing that Spark, Kafka and ActiveMQ run on the JVM also links your Java knowledge to your data engineering work.

## Quick recap

- `Throwable` → `Error` and `Exception`; checked exceptions must be caught or declared, unchecked (`RuntimeException`) need not be.
- `throw` raises an exception; `throws` declares it; `finally` always runs; try-with-resources closes resources automatically.
- List (ordered, duplicates), Set (unique), Map (key → value), Queue (FIFO); generics fix the element type.
- HashMap: `hashCode()` picks a bucket, `equals()` finds the key; resizes at 75% full; about constant time on average.
- Java 8: lambdas, functional interfaces, streams (`filter`, `map`, `collect`, `groupingBy`), `Optional`.
- `ExecutorService` runs tasks on a thread pool; `synchronized` lets one thread at a time into a method.
- JDBC: `DriverManager` → `Connection` → `PreparedStatement` → `ResultSet`; `setAutoCommit(false)`, `commit()`, `rollback()` for transactions.
- Spark, Kafka and ActiveMQ run on the JVM; JMS is Java's messaging API.

## Check yourself

**1. What is the difference between checked and unchecked exceptions?**

<details>
<summary>Show answer</summary>

Checked exceptions (like `IOException`, `SQLException`) must be caught or declared with `throws`; the compiler enforces it. Unchecked exceptions extend `RuntimeException` (like `NullPointerException`) and have no such rule; they usually signal bugs.

</details>

**2. What is the difference between `throw` and `throws`?**

<details>
<summary>Show answer</summary>

`throw` raises an exception at that point in the code. `throws` appears in a method signature and declares that the method may pass certain exceptions to its caller.

</details>

**3. How does a HashMap find the value for a key?**

<details>
<summary>Show answer</summary>

It calls the key's `hashCode()` to choose a bucket, then uses `equals()` to find the exact key inside that bucket. On average this takes constant time.

</details>

**4. Write a stream that sums the amounts of sales of store 101 from a `List<Sale> sales`.**

<details>
<summary>Show answer</summary>

```java
double total = sales.stream()
    .filter(s -> s.storeId() == 101)
    .mapToDouble(Sale::amount)
    .sum();   // 1520.0 on the practice data
```

</details>

**5. Why should you use `PreparedStatement` instead of building SQL with string concatenation?**

<details>
<summary>Show answer</summary>

It prevents SQL injection, because values are sent separately from the SQL text and can never change the query's structure. It also lets the database reuse the query plan.

</details>

---
⬅️ Previous: [OOP in Java](02_OOP_In_Java.md) · 🏠 [Group home](README.md) · ➡️ Next: [Project: Online Food Ordering System](04_Your_Project_Online_Food_Ordering_System.md)
