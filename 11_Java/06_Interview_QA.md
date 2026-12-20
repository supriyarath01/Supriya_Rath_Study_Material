# Java: Interview Questions and Answers

> **Group:** 11 · Java · **Study time:** about 15 minutes
>
> **How to use this file:** Read a question. Say your answer out loud first. Then read the model answer. Mark the questions you found hard and repeat them on Day 7.

## Level 1: Basics

### Q1. What are the JDK, the JRE and the JVM?

**Answer:** The JVM runs Java bytecode and manages memory. The JRE is the JVM plus the standard libraries, which is enough to run programs. The JDK is the JRE plus developer tools such as the `javac` compiler, which you need to write programs.

### Q2. What does "write once, run anywhere" mean?

**Answer:** `javac` compiles Java source into bytecode, not into machine code for one system. Any machine with a JVM can run that bytecode, so the same `.class` or `.jar` file runs on Windows, Linux or Mac without recompiling.

### Q3. Why is the main method `public static void`?

**Answer:** `public` so the JVM can call it from outside the class, `static` so it can run before any object exists, and `void` because it returns nothing. `String[] args` receives the command-line arguments.

### Q4. What is the difference between primitive and reference types?

**Answer:** Java has 8 primitive types, like `int`, `double` and `boolean`, which hold the value directly and can never be null. Everything else is a reference type, like `String`, arrays and my own classes; the variable holds a reference to an object and can be null.

### Q5. What is the difference between `==` and `.equals()`?

**Answer:** For objects, `==` checks whether two references point to the same object. `.equals()` checks whether the contents are equal, as defined by the class. So I always compare Strings with `.equals()`.

### Q6. Why are Strings immutable, and when do you use StringBuilder?

**Answer:** Immutable Strings are safe to share between threads, safe as HashMap keys because their hash never changes, and can be reused from the String pool. The downside is that every change creates a new object, so when I build text in a loop I use `StringBuilder`, which changes one buffer in place.

### Q7. What are a class, an object and a constructor?

**Answer:** A class is a blueprint, like a cookie cutter, and an object is one instance built from it, like a cookie. A constructor is a special method with the class's name and no return type that sets up a new object's starting state. `new MenuItem(1, "Masala Dosa", 120.0)` calls the constructor.

### Q8. What are the four pillars of OOP?

**Answer:** Encapsulation hides data behind methods. Inheritance lets a child class reuse a parent class. Polymorphism lets one call behave differently depending on the object. Abstraction shows what an object does and hides how. In my project, MenuItem's price is private with a validated setter, Customer and Admin extend User, each overrides getRole(), and the service layer uses DAOs without seeing SQL.

### Q9. What is the difference between overloading and overriding?

**Answer:** Overloading is several methods with the same name but different parameters in one class; Java picks one at compile time. Overriding is a child class redefining a parent method with the same signature; Java picks the version at runtime from the real object. I mark overrides with `@Override` so the compiler checks them.

### Q10. What is the difference between an abstract class and an interface?

**Answer:** An abstract class can have fields, constructors and both normal and abstract methods, and a class can extend only one. An interface is a contract with abstract methods, plus default and static methods since Java 8, and a class can implement many. I use an abstract class for a family that shares code, and an interface for a capability.

## Level 2: Working knowledge

### Q11. Explain the access modifiers.

**Answer:** `private` is visible only inside the class. No modifier means package-private: visible inside the same package. `protected` adds subclasses in other packages. `public` is visible everywhere. I keep fields private and expose only the methods other classes need.

### Q12. What does the `final` keyword do?

**Answer:** A final variable can be assigned only once, so it acts as a constant. A final method cannot be overridden. A final class cannot be extended; `String` is an example.

### Q13. What does `static` mean?

**Answer:** A static member belongs to the class, not to any object. A static field has one shared copy, and a static method can be called without an object, like `Math.max`, but cannot use `this`. `main` is static so the JVM can call it without creating an object.

### Q14. What is the `equals()` and `hashCode()` contract?

**Answer:** If two objects are equal by `equals()`, they must return the same `hashCode()`. Hash-based collections use the hash to pick a bucket and then `equals()` to find the object. If I override `equals()` without `hashCode()`, a HashSet can keep duplicates and a HashMap can lose keys.

### Q15. What is the difference between checked and unchecked exceptions?

**Answer:** Checked exceptions, like `IOException` and `SQLException`, must be caught or declared with `throws`, and the compiler enforces it. Unchecked exceptions extend `RuntimeException`, like `NullPointerException`, and usually mean a bug. `Error`, like `OutOfMemoryError`, is a serious JVM problem that programs normally do not catch.

### Q16. What is the difference between `throw` and `throws`, and what is try-with-resources?

**Answer:** `throw` raises an exception at that point; `throws` in a method signature declares that the method may pass it to the caller. Try-with-resources, `try (Connection c = ...) { }`, closes any `AutoCloseable` resource automatically at the end, even if an exception happens, so I never leak connections.

### Q17. ArrayList or LinkedList?

**Answer:** ArrayList stores elements in an array, so reading by index is fast, but inserting in the middle shifts elements. LinkedList links nodes, so adding or removing at the ends is cheap, but reading by index walks the list. ArrayList is the right default in most code.

### Q18. How does a HashMap work internally?

**Answer:** It keeps an array of buckets. `hashCode()` of the key chooses the bucket, and `equals()` finds the exact key inside it, because different keys can collide. Since Java 8, a very crowded bucket turns into a balanced tree. When the map is about 75% full, it doubles its buckets and rehashes, so get and put stay fast on average.

### Q19. What is the difference between HashMap, TreeMap and LinkedHashMap?

**Answer:** HashMap has no order and is usually the fastest. TreeMap keeps keys sorted, so it is useful for ordered reports. LinkedHashMap keeps insertion order. The same pattern holds for HashSet, TreeSet and LinkedHashSet.

### Q20. What are the main Java 8 features?

**Answer:** Lambdas and functional interfaces, the Stream API for filter, map and collect pipelines, `Optional` to avoid null checks, default methods in interfaces, and the `java.time` date API. For example, I can total sales per store with `groupingBy` and `summingDouble` in one stream.

## Level 3: Advanced and scenario questions

### Q21. What is Optional, and why use it?

**Answer:** `Optional` is a container that either holds a value or is empty. Returning `Optional` instead of null forces the caller to handle the empty case, with methods like `orElse` or `map`. It reduces NullPointerExceptions, for example `sales.stream().max(...)` returns an Optional because an empty list has no maximum.

### Q22. What is a functional interface?

**Answer:** An interface with exactly one abstract method, so a lambda can implement it. Common ones are `Predicate` (returns boolean), `Function` (transforms a value), `Consumer` (uses a value) and `Supplier` (produces a value). `@FunctionalInterface` asks the compiler to check the rule.

### Q23. How do you make code thread-safe?

**Answer:** First, I avoid sharing mutable data between threads. When I must share it, I protect the critical section with `synchronized` or a lock, or use thread-safe classes like `ConcurrentHashMap` and `AtomicInteger`. For running tasks in parallel, I use an `ExecutorService` thread pool instead of creating threads by hand.

### Q24. What is the difference between Statement and PreparedStatement?

**Answer:** A Statement runs SQL built as text, so joining user input into it allows SQL injection. A PreparedStatement uses `?` placeholders and sends the values separately, so input can never change the query. It can also be reused with new values, and the database can reuse its plan.

### Q25. How do you run a transaction with JDBC?

**Answer:** Call `conn.setAutoCommit(false)`, run all the statements, then `conn.commit()`. If any statement throws an SQLException, call `conn.rollback()` in the catch block so nothing is saved. I keep the connection in try-with-resources so it is always closed.

### Q26. Your HashSet of MenuItems contains the same item twice. What is wrong?

**Answer:** The MenuItem class probably overrides `equals()` but not `hashCode()`. The two equal objects get different hash codes, land in different buckets, and the set never compares them. Overriding `hashCode()` using the same field as `equals()`, the item ID, fixes it.

## Questions about your CV

### Q27. Tell me about your Online Food Ordering System.

**Answer:** It was my MCA project, a Java application with a MySQL database accessed through JDBC. Customers register, log in, browse the menu, add items to a cart, place orders and see the status; admins manage menu items and update order status. It has a layered design: user interface, service layer, DAO layer and MySQL. Placing an order is one database transaction.

### Q28. How did you use OOP in that project?

**Answer:** MenuItem keeps its fields private and changes the price only through a validating method. Customer and Admin extend a common User class, and each overrides getRole(). A Cart and an Order are composed of OrderItem objects, order status is an enum, and the service layer works with DAOs like OrderDao without knowing the SQL inside.

### Q29. How did you make sure an order was saved correctly?

**Answer:** The order row and all its order item rows are written in one JDBC transaction. OrderDao turns off auto-commit, inserts the order, uses the generated order ID to insert the items, and commits. If anything fails, it rolls back, so the database never holds half an order. All values go through PreparedStatement placeholders.

### Q30. How is Java relevant to your data engineering work?

**Answer:** Spark, Kafka and ActiveMQ all run on the JVM, so Java helps me read Spark's Java stack traces and understand how these tools work. PySpark itself talks to Spark's JVM engine. And my Java project gave me a solid base in SQL, keys and transactions, which I use every day in pipelines and validation.

---
⬅️ Previous: [Java cheat sheet](05_Cheat_Sheet.md) · 🏠 [Group home](README.md) · ➡️ Next: [Next group: Git, Jenkins, CI/CD, AI Tools and Agile](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/README.md)
