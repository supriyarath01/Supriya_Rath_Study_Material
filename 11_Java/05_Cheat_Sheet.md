# Java: Cheat Sheet

> **Group:** 11 · Java · **Study time:** about 5 minutes · Use this for revision, not first-time learning.

## Platform

| Term | One line |
|---|---|
| JVM | Runs bytecode; manages memory and garbage collection |
| JRE | JVM + standard libraries (to run programs) |
| JDK | JRE + tools like `javac` (to build programs) |
| Bytecode | `.class` output of `javac`; runs on any JVM: "write once, run anywhere" |

```bash
javac Main.java && java Main     # compile, then run
java Main.java                   # Java 11+: run a single source file directly
```

## Language basics

```java
public static void main(String[] args)   // public: JVM can call it; static: no object needed
int / int  -> int     7 / 2 = 3          // cast to keep the fraction: (double) 7 / 2 = 3.5
for (int qty : onHand) { ... }           // enhanced for loop
String next = switch (s) { case "A" -> "B"; default -> "C"; };   // Java 14+, no fall-through
```

- 8 primitives: `byte short int long float double char boolean`. Everything else is a reference type (can be `null`).
- Strings are immutable; compare with `.equals()`, not `==`; build in loops with `StringBuilder`.
- Money: `BigDecimal` (exact), not `double` (`0.1 + 0.2` = `0.30000000000000004`).
- Overloading: same name, different parameters. A different return type alone is not allowed.

## OOP

| Pillar | Meaning | Project example |
|---|---|---|
| Encapsulation | Private fields + validated methods | `MenuItem.setPrice` rejects negative prices |
| Inheritance | `extends`, `super(...)`; one parent class | `Customer`, `Admin` extend `User` |
| Polymorphism | Overriding (runtime) and overloading (compile time) | `getRole()`; `addItem(...)` overloads |
| Abstraction | Abstract classes and interfaces hide "how" | Service calls `OrderDao.saveOrder()` |

| Abstract class | Interface |
|---|---|
| State, constructors, normal + abstract methods | Constants only; abstract, `default`, `static` methods |
| One per class (`extends`) | Many per class (`implements`) |
| Shared base for a family ("is-a") | A capability for any class |

| Modifier | Class | Package | Subclass | World |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| (none) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes | No |
| `public` | Yes | Yes | Yes | Yes |

- `final`: variable assigned once · method cannot be overridden · class cannot be extended (`String`).
- `static`: belongs to the class; one shared copy; static methods have no `this`.
- `equals()`/`hashCode()`: equal objects **must** have equal hash codes; override both or neither.
- Composition ("has-a": Cart has OrderItems) is usually safer than inheritance ("is-a").

## Exceptions

`Throwable` → `Error` (JVM problems) and `Exception` → checked (`IOException`, `SQLException`) and `RuntimeException` (unchecked: `NullPointerException`, `NumberFormatException`).

```java
try (BufferedReader r = new BufferedReader(new FileReader(path))) {   // auto-closed
    ...
} catch (IOException e) {        // specific exception
    ...
} finally {                      // always runs
    ...
}
void place(int qty) throws InvalidQuantityException {   // throws: declare
    throw new InvalidQuantityException("qty < 1");       // throw: raise now
}
```

## Collections

| Need | Use |
|---|---|
| Ordered list, fast index | `ArrayList` |
| Cheap insert/remove at ends | `LinkedList`, `ArrayDeque` |
| Unique values / sorted unique | `HashSet` / `TreeSet` |
| Key → value / sorted keys / insertion order | `HashMap` / `TreeMap` / `LinkedHashMap` |
| First in, first out | `Queue` (`ArrayDeque`) |

HashMap: `hashCode()` → bucket → `equals()` finds the key; collisions in a list (tree when crowded, Java 8+); resize at 75% full (load factor 0.75); about constant time on average.

## Java 8 and later

```java
double total = sales.stream()
    .filter(s -> s.storeId() == 101)          // lambda
    .mapToDouble(Sale::amount)                 // method reference
    .sum();
Map<Integer, Double> byStore = sales.stream()
    .collect(Collectors.groupingBy(Sale::storeId, Collectors.summingDouble(Sale::amount)));
Optional<Sale> top = sales.stream().max(Comparator.comparingDouble(Sale::amount));
top.map(Sale::skuId).orElse("none");
```

Functional interfaces: `Predicate` (test), `Function` (transform), `Consumer` (use), `Supplier` (produce). Streams are lazy until the final step. Records (Java 16+): `record Sale(int storeId, String skuId, double amount) {}`.

## Threads

`ExecutorService pool = Executors.newFixedThreadPool(2);` · `Future<T> f = pool.submit(task);` · `f.get()` waits · `pool.shutdown()` · `synchronized` = one thread at a time.

## JDBC

```java
try (Connection conn = DriverManager.getConnection(url, user, pwd);
     PreparedStatement ps = conn.prepareStatement("SELECT ... WHERE price <= ?")) {
    ps.setDouble(1, maxPrice);                 // values sent separately: no SQL injection
    try (ResultSet rs = ps.executeQuery()) { while (rs.next()) { ... } }
}
conn.setAutoCommit(false);  ...  conn.commit();   // on error: conn.rollback()
```

## Your project in five lines

- Online Food Ordering System: Java, OOP, MySQL through JDBC (MCA, 2023).
- Customers: register, log in, browse, cart, order, track status. Admins: manage menu, update status.
- Layers: presentation → service → DAO (`MenuItemDao`, `OrderDao`) → MySQL.
- Tables: customers, menu_items, orders, order_items (junction).
- Placing an order = one transaction: orders + order_items committed together or rolled back.

## Must remember

- The JDK contains the JRE, which contains the JVM.
- `==` compares references; `.equals()` compares content.
- Overriding = runtime polymorphism; overloading = compile-time polymorphism.
- Override `hashCode()` whenever you override `equals()`.
- `PreparedStatement` for every query with user input.

---
⬅️ Previous: [Project: Online Food Ordering System](04_Your_Project_Online_Food_Ordering_System.md) · 🏠 [Group home](README.md) · ➡️ Next: [Java interview questions and answers](06_Interview_QA.md)
