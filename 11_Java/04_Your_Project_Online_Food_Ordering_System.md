# Your Project: Online Food Ordering System

> **Group:** 11 · Java · **Lesson 4 of 4** · **Study time:** about 25 minutes
>
> **You will learn:**
> - how to describe your MCA project in 30 seconds and in 2 minutes
> - its layered architecture, classes, tables and the "place order" transaction
> - where each OOP concept was used
> - answers to the 10 questions interviewers ask most about it

## 1. The project in one line

A Java application, built with object-oriented design, where customers browse a menu, add items to a cart and place orders, and admins manage the menu and update order status, with all data stored in MySQL through JDBC.

## 2. Your 30-second answer

> "For my MCA, I built an Online Food Ordering System in Java. Customers can register and log in, browse the menu, add items to a cart, place an order and see its status. Admins manage menu items and update order status. I used a layered design, with a user interface, a service layer for the business logic, and DAO classes that talk to MySQL through JDBC. Placing an order is one database transaction, so an order and its items are always saved together or not at all."

## 3. Your 2-minute answer

> "My MCA project was an Online Food Ordering System, written in Java with a MySQL database.
>
> It has two kinds of users. A customer can register, log in, browse the menu, add items to a cart, place an order and then check the order's status. An admin can add, change and remove menu items, and move an order through its statuses.
>
> I designed it in layers. The presentation layer is a simple user interface. Below it, the service layer holds the business rules, for example that an empty cart cannot be ordered. Below that, DAO classes such as MenuItemDao and OrderDao contain all the JDBC code, and MySQL stores the data in four tables: customers, menu items, orders and order items.
>
> The design is object-oriented. Classes like MenuItem keep their fields private and change them only through methods. Customer and Admin share a common user base class. A Cart and an Order are made of OrderItem objects, and order status is an enum, so only valid statuses exist.
>
> The most important part is placing an order. The order row and all its item rows are written inside one database transaction, with auto-commit turned off. If any insert fails, everything is rolled back, so the database never holds half an order.
>
> The project gave me a strong base in OOP, SQL and transactions, which I now use in data engineering, for example when I think about consistent loads and validation."

## 4. Business context

Ordering food by phone is slow and error-prone: items get missed, and customers cannot see the order's progress. The system lets customers order on their own and gives the restaurant one place to keep the menu and order statuses up to date. The key requirement is correctness: an order must contain exactly the items the customer chose.

## 5. Architecture

The diagram shows the four layers. Each layer talks only to the layer below it.

```mermaid
flowchart LR
    A["Presentation<br/>simple user interface"] --> B["Service layer<br/>business logic"]
    B --> C["DAO layer<br/>MenuItemDao, OrderDao<br/>JDBC"]
    C --> D[("MySQL<br/>customers, menu_items,<br/>orders, order_items")]
```

The main classes, in package `com.foodorder`, and how they relate:

```mermaid
classDiagram
    class User {
        -String name
        -String email
        +getRole() String
    }
    class Customer
    class Admin
    class MenuItem {
        -int itemId
        -String name
        -BigDecimal price
    }
    class Cart {
        -List~OrderItem~ items
        +addItem(MenuItem item, int qty)
        +total() BigDecimal
    }
    class Order {
        -int orderId
        -OrderStatus status
        -List~OrderItem~ items
    }
    class OrderItem {
        -MenuItem item
        -int qty
    }
    class OrderStatus {
        PLACED
        PREPARING
        DELIVERED
    }
    User <|-- Customer
    User <|-- Admin
    Customer --> Cart
    Cart o-- OrderItem
    Order *-- OrderItem
    OrderItem --> MenuItem
    Order --> OrderStatus
```

`User` is an abstract base class, and `OrderStatus` is an enum; the values shown are examples. The database has four tables. One customer places many orders, one order contains many order items, and each order item points to one menu item.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "places"
    ORDERS ||--|{ ORDER_ITEMS : "contains"
    MENU_ITEMS ||--o{ ORDER_ITEMS : "appears in"
    CUSTOMERS {
        int customer_id PK
        string name
        string email
    }
    MENU_ITEMS {
        int item_id PK
        string name
        decimal price
    }
    ORDERS {
        int order_id PK
        int customer_id FK
        datetime order_time
        string status
        decimal total_amount
    }
    ORDER_ITEMS {
        int order_item_id PK
        int order_id FK
        int item_id FK
        int qty
        decimal unit_price
    }
```

`ORDER_ITEMS` is the junction table between orders and menu items. Keeping `unit_price` on each order item records the price at the time of ordering, so a later menu price change does not alter old orders.

## 6. What you built, step by step

1. **Database:** the four MySQL tables with primary keys, foreign keys and `AUTO_INCREMENT` IDs.
2. **Model classes:** `Customer`, `Admin`, `MenuItem`, `Cart`, `Order`, `OrderItem` and the `OrderStatus` enum.
3. **DAO layer:** `MenuItemDao` for reading and managing menu items, `OrderDao` for saving orders and changing their status, all with JDBC.
4. **Service layer:** business rules, such as "an empty cart cannot be ordered" and "only an admin can change order status".
5. **User interface:** customer screens (register, log in, menu, cart, order status) and admin screens (manage menu, update status).

The sequence diagram shows "place order", including the transaction.

```mermaid
sequenceDiagram
    participant UI as User interface
    participant S as OrderService
    participant D as OrderDao
    participant DB as MySQL
    UI->>S: placeOrder with customer and cart
    S->>S: check cart is not empty
    S->>D: saveOrder(order)
    D->>DB: turn off auto-commit
    D->>DB: INSERT INTO orders
    D->>DB: INSERT INTO order_items
    alt all inserts succeed
        D->>DB: COMMIT
        D-->>S: new order id
        S-->>UI: show order as PLACED
    else any insert fails
        D->>DB: ROLLBACK
        D-->>S: SQLException
        S-->>UI: show error and keep the cart
    end
```

## 7. Code walkthrough

The service layer checks the business rule and calls the DAO:

```java
package com.foodorder;

import java.sql.SQLException;

public class OrderService {
    private final OrderDao orderDao;

    public OrderService(OrderDao orderDao) {
        this.orderDao = orderDao;
    }

    public int placeOrder(Customer customer, Cart cart) throws SQLException {
        if (cart.isEmpty()) {
            throw new IllegalStateException("cart is empty");           // a business rule
        }
        Order order = new Order(customer.getCustomerId(), cart.toOrderItems());
        int orderId = orderDao.saveOrder(order);                        // one transaction in the DAO
        cart.clear();                                                   // empty the cart only after success
        return orderId;
    }
}
```

The DAO saves the order and its items in one transaction:

```java
package com.foodorder;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class OrderDao {
    private static final String URL = "jdbc:mysql://localhost:3306/food_order_db";
    private final String user;
    private final String password;

    public OrderDao(String user, String password) {
        this.user = user;
        this.password = password;
    }

    /** Saves an order and all its items in one transaction, and returns the new order id. */
    public int saveOrder(Order order) throws SQLException {
        String orderSql = "INSERT INTO orders (customer_id, status, total_amount) VALUES (?, ?, ?)";
        String itemSql = "INSERT INTO order_items (order_id, item_id, qty, unit_price) VALUES (?, ?, ?, ?)";
        try (Connection conn = DriverManager.getConnection(URL, user, password)) {
            conn.setAutoCommit(false);                                    // start the transaction
            try (PreparedStatement orderPs = conn.prepareStatement(orderSql, Statement.RETURN_GENERATED_KEYS);
                 PreparedStatement itemPs = conn.prepareStatement(itemSql)) {
                orderPs.setInt(1, order.getCustomerId());
                orderPs.setString(2, OrderStatus.PLACED.name());
                orderPs.setBigDecimal(3, order.getTotal());
                orderPs.executeUpdate();
                int orderId;
                try (ResultSet keys = orderPs.getGeneratedKeys()) {
                    keys.next();
                    orderId = keys.getInt(1);                             // the new AUTO_INCREMENT id
                }
                for (OrderItem item : order.getItems()) {
                    itemPs.setInt(1, orderId);
                    itemPs.setInt(2, item.getItemId());
                    itemPs.setInt(3, item.getQty());
                    itemPs.setBigDecimal(4, item.getUnitPrice());
                    itemPs.addBatch();                                    // queue each item line
                }
                itemPs.executeBatch();                                    // send all lines together
                conn.commit();                                            // order and items saved together
                return orderId;
            } catch (SQLException e) {
                conn.rollback();                                          // or nothing is saved
                throw e;
            }
        }
    }
}
```

Both classes compile with Java 19 together with simple model classes; running them needs a MySQL server and the MySQL JDBC driver. Money uses `BigDecimal`, Java's exact decimal type, matching `DECIMAL` columns in MySQL.

### Where each OOP concept was used

| Concept | In the project |
|---|---|
| Encapsulation | `MenuItem` and `Order` keep fields private; price and status change only through methods that check the values |
| Inheritance | `Customer` and `Admin` extend the common `User` base class |
| Polymorphism | Each user type overrides `getRole()`; overloaded `addItem` methods in `Cart` |
| Abstraction | The service layer calls `OrderDao.saveOrder()` without knowing any SQL |
| Composition | A `Cart` and an `Order` are made of `OrderItem` objects |
| Enum | `OrderStatus` allows only valid statuses |

## 8. Challenges and how you solved them

- **Never saving half an order.** An order is one row in `orders` plus several rows in `order_items`. Solved with one JDBC transaction: auto-commit off, commit after all inserts, rollback on any error.
- **Keeping code easy to change.** Mixing SQL into screens makes every change risky. Solved with layers: screens call services, services call DAOs, and only DAOs contain SQL.
- **Safe database access.** User input goes into queries only through `PreparedStatement` placeholders, never by joining strings, which blocks SQL injection.

## 9. Impact

The system covers the full flow for both user types, from browsing the menu to tracking an order, with consistent data in MySQL. For you, it built the foundation you now use daily: object-oriented design, SQL, keys and transactions.

## 10. Follow-up questions and answers

### Q1. Why did you split the project into layers?

**Answer:** So that each part has one job. The user interface only shows things, the service layer holds the business rules, and the DAO layer is the only place with SQL. If the database changes, I change only the DAOs, and I can test the business rules without screens.

### Q2. How did you use OOP in the project?

**Answer:** MenuItem keeps its fields private and changes the price only through a method that checks the value, which is encapsulation. Customer and Admin extend a common User class, which is inheritance, and each overrides getRole(), which is polymorphism. The service layer calls DAO methods without knowing the SQL, which is abstraction.

### Q3. Walk me through placing an order.

**Answer:** The customer adds items to the cart and clicks place order. The service layer checks that the cart is not empty and builds an Order with its OrderItems. OrderDao turns off auto-commit, inserts the order row, gets the new order ID, inserts all the order item rows, and commits. The customer then sees the order with status PLACED.

### Q4. What happens if inserting one order item fails?

**Answer:** The DAO catches the SQLException and calls rollback, so the order row inserted earlier is undone too. The database is left exactly as before, and the customer sees an error with the cart still intact. This is atomicity, the A in ACID.

### Q5. How did your Java code connect to MySQL?

**Answer:** Through JDBC. I added the MySQL JDBC driver, opened a Connection with DriverManager and a JDBC URL, ran SQL with PreparedStatement, and read query results from a ResultSet. I used try-with-resources so connections and statements were always closed.

### Q6. How did you protect against SQL injection?

**Answer:** Every value from the user went into a PreparedStatement through `?` placeholders. The SQL text and the values travel separately, so input like `' OR '1'='1` is treated as plain text, not as part of the query.

### Q7. How did you design the tables?

**Answer:** Four normalized tables: customers, menu_items, orders and order_items. Each has a primary key; orders has a foreign key to customers, and order_items has foreign keys to orders and menu_items. order_items is the junction table between orders and menu items, and it stores the unit price at order time.

### Q8. How is the order status managed?

**Answer:** In Java it is an enum, OrderStatus, so only valid statuses can exist; in the database it is stored in the status column of orders. A new order starts as PLACED. An admin moves it through the next statuses, and the customer sees the current one on the order status screen.

### Q9. What would you improve if you built it again?

**Answer:** I would add unit tests for the service layer and use a connection pool instead of opening a new connection for every call. I would also consider a framework like Spring Boot to handle the plumbing. The core design, with layers and transactional orders, I would keep.

### Q10. How does this project relate to your data engineering work?

**Answer:** It taught me how a transactional database works: keys, normalization and transactions. That is exactly what source systems look like before their data reaches a pipeline. It also gave me Java and OOP, which helps me read JVM errors from Spark and understand Java-based tools like Kafka and ActiveMQ.

## 11. Traps to avoid

- Do not invent details you cannot defend: team size, number of users, hosting or deployment. Speak about the design, the code and the transaction.
- Do not mix up the layers: the service layer holds business rules; only DAOs contain SQL.
- Know why money uses `BigDecimal` and `DECIMAL`, not `double`: binary floats are not exact.
- If asked about a framework you did not use (Hibernate, Spring), say so honestly, and explain what JDBC does underneath them.

## Quick recap

- Java + MySQL + JDBC, with a layered design: presentation → service → DAO → MySQL.
- Customers browse, add to cart, order and track status; admins manage the menu and update status.
- Tables: customers, menu_items, orders, order_items (the junction table).
- Placing an order is one transaction: commit both inserts or roll back both.
- OOP: encapsulated MenuItem, Customer/Admin inheritance, overriding and overloading, DAO abstraction, composition in Cart and Order, the OrderStatus enum.
- PreparedStatement blocks SQL injection; try-with-resources closes connections.

## Check yourself

**1. Name the four layers of the project and what each does.**

<details>
<summary>Show answer</summary>

Presentation (shows screens and takes input), service (business rules), DAO (all JDBC and SQL), and MySQL (stores the data).

</details>

**2. Which JDBC calls make placing an order atomic?**

<details>
<summary>Show answer</summary>

`conn.setAutoCommit(false)` before the inserts, `conn.commit()` after all of them succeed, and `conn.rollback()` in the catch block if any insert fails.

</details>

**3. Why is `order_items` needed instead of storing items inside `orders`?**

<details>
<summary>Show answer</summary>

An order has many items and a menu item appears in many orders, a many-to-many relationship. A junction table with one row per order line keeps the design in 1NF and lets you join, count and total the items.

</details>

**4. Give one example from the project for each of the four OOP pillars.**

<details>
<summary>Show answer</summary>

Encapsulation: private MenuItem price with a validated setter. Inheritance: Customer and Admin extend User. Polymorphism: each user type overrides getRole(). Abstraction: the service calls `OrderDao.saveOrder()` without seeing SQL.

</details>

---
⬅️ Previous: [Exceptions, collections, JDBC and Java 8](03_Exceptions_Collections_JDBC_And_Java_8.md) · 🏠 [Group home](README.md) · ➡️ Next: [Java cheat sheet](05_Cheat_Sheet.md)
