# OOP in Java

> **Group:** 11 · Java · **Lesson 2 of 4** · **Study time:** about 35 minutes
>
> **You will learn:**
> - how classes, objects, constructors and `this` work
> - the four pillars of OOP (encapsulation, inheritance, polymorphism, abstraction) with code
> - overloading vs overriding, and abstract classes vs interfaces
> - access modifiers, `final`, `static` and enums
> - the `equals()`/`hashCode()` contract, and when to prefer composition over inheritance

## 1. The big picture, in plain words

**Object-oriented programming (OOP)** organizes a program around **objects**: bundles of data plus the actions that work on that data. A food-ordering app has menu items, carts, customers and orders, and each becomes a class.

A **class** is a blueprint. An **object** (an **instance**) is one thing built from it, with its own values.

> 💡 **Analogy:** A class is a cookie cutter; objects are the cookies. One `MenuItem` class can stamp out a Masala Dosa object and a Masala Tea object, each with its own name and price.

All examples in this lesson use classes from a food-ordering system like your MCA project: `MenuItem`, `Customer`, `Admin`, `Cart`, `OrderItem` and `OrderStatus`.

## 2. Classes, objects and constructors

```java
public class Main {
    public static void main(String[] args) {
        MenuItem dosa = new MenuItem(1, "Masala Dosa", 120.0);
        MenuItem tea = new MenuItem(2, "Masala Tea", 30.0);
        System.out.println(dosa.getName() + " costs " + dosa.getPrice());
        tea.setPrice(35.0);
        System.out.println(tea.getName() + " now costs " + tea.getPrice());
        try {
            tea.setPrice(-5.0);
        } catch (IllegalArgumentException e) {
            System.out.println("Rejected: " + e.getMessage());
        }
    }
}

class MenuItem {
    private final int itemId;              // private: only this class can touch it
    private final String name;
    private double price;

    MenuItem(int itemId, String name, double price) {    // constructor
        this.itemId = itemId;              // this.itemId = the field, itemId = the parameter
        this.name = name;
        setPrice(price);
    }

    String getName() { return name; }
    double getPrice() { return price; }

    void setPrice(double price) {          // the only way to change the price
        if (price <= 0) {
            throw new IllegalArgumentException("price must be positive");
        }
        this.price = price;
    }
}
```

**Output:**

```text
Masala Dosa costs 120.0
Masala Tea now costs 35.0
Rejected: price must be positive
```

- **`new MenuItem(...)`** creates an object and runs the **constructor**: a special method with the class's name and no return type, which sets the starting values.
- The price is a `double` here only to keep the example short. In your project, money is stored as `BigDecimal`, Java's exact decimal type (see [your project file](04_Your_Project_Online_Food_Ordering_System.md)).
- **`this`** means "this object". `this.name = name` copies the parameter into the object's field.
- A class without any constructor gets a free, empty **default constructor**. Constructors can be overloaded too.

## 3. The four pillars of OOP

| Pillar | Idea | Analogy |
|---|---|---|
| **Encapsulation** | Hide the data; allow changes only through methods | An ATM: you press buttons, you never touch the cash drawer |
| **Inheritance** | A child class reuses and extends a parent class | A child inherits features from parents and adds their own |
| **Polymorphism** | One call, different behavior depending on the object | The same "power" button turns on a TV, a fan or an AC, each in its own way |
| **Abstraction** | Show what an object does, hide how it does it | You drive a car with a wheel and pedals, without knowing how the engine works |

### Encapsulation

The `MenuItem` above is encapsulated. Its fields are `private`, so other classes cannot set a negative price directly. They must call `setPrice`, which checks the value. **Getters** and **setters** are the controlled doors. The benefit: one place guards each rule, and you can change the inside later without breaking the code that uses the class.

### Inheritance and abstraction with an abstract class

Customers and admins both log in with a name and email, so the shared part can live in a parent class. Here the parent is **abstract**: it cannot be created on its own and can declare **abstract methods** that every child must implement.

```java
public class Main {
    public static void main(String[] args) {
        User[] users = {
            new Customer("Asha", "asha@example.com", "Pune"),
            new Admin("Ravi", "ravi@example.com")
        };
        for (User u : users) {             // one loop, two kinds of user
            System.out.println(u.getName() + " -> " + u.getRole() + " -> " + u.homeScreen());
        }
    }
}

abstract class User {                      // abstract: you cannot create a plain User
    private final String name;
    private final String email;

    User(String name, String email) {
        this.name = name;
        this.email = email;
    }

    String getName() { return name; }
    abstract String getRole();             // every child class must implement this
    String homeScreen() { return "Menu"; } // shared default behavior
}

class Customer extends User {
    private final String city;

    Customer(String name, String email, String city) {
        super(name, email);                // call the parent constructor first
        this.city = city;
    }

    @Override
    String getRole() { return "CUSTOMER"; }
}

class Admin extends User {
    Admin(String name, String email) { super(name, email); }

    @Override
    String getRole() { return "ADMIN"; }

    @Override
    String homeScreen() { return "Manage menu and orders"; }   // replaces the default
}
```

**Output:**

```text
Asha -> CUSTOMER -> Menu
Ravi -> ADMIN -> Manage menu and orders
```

- **`extends`** makes `Customer` a child (subclass) of `User`. It inherits `getName()` and `homeScreen()`.
- **`super(...)`** calls the parent's constructor; it must be the first line of the child's constructor. `super.method()` calls the parent's version of a method.
- Java allows only **one parent class** (single inheritance of classes).

### Polymorphism: overriding and overloading

The loop above calls `u.getRole()` on a variable of type `User`, yet each object answers in its own way. Java decides which method to run **at runtime**, from the real object. This is **runtime polymorphism**, done by **overriding**: a child redefines a parent method with the same signature. `@Override` asks the compiler to check that you really are overriding something.

**Overloading** is the other kind: several methods with the same name and different parameters in one class. Java picks the method **at compile time** from the arguments, so it is called **compile-time polymorphism**.

| | Overloading | Overriding |
|---|---|---|
| Where | Same class | Parent and child class |
| Signature | Same name, **different** parameters | Same name, **same** parameters |
| Decided | At compile time | At runtime, by the real object |
| Example | `addItem(name, price)` and `addItem(name, price, qty)` | `Admin.homeScreen()` replaces `User.homeScreen()` |

### Abstraction with an interface

An **interface** is a pure contract: it lists methods a class promises to provide. A class can implement many interfaces.

```java
public class Main {
    public static void main(String[] args) {
        Discount[] offers = {new NoDiscount(), new PercentDiscount(10)};
        for (Discount d : offers) {
            System.out.println(d.getClass().getSimpleName() + ": " + d.apply(500.0));
        }
    }
}

interface Discount {                       // a contract: WHAT to do, not HOW
    double apply(double amount);
}

class NoDiscount implements Discount {
    public double apply(double amount) { return amount; }
}

class PercentDiscount implements Discount {
    private final double percent;

    PercentDiscount(double percent) { this.percent = percent; }

    public double apply(double amount) { return amount * (1 - percent / 100); }
}
```

**Output:**

```text
NoDiscount: 500.0
PercentDiscount: 450.0
```

| | Abstract class | Interface |
|---|---|---|
| Methods | Abstract and normal methods | Abstract methods; also `default` and `static` methods (Java 8+) |
| Fields | Any fields, with state | Only constants (`static final`) |
| Constructors | Yes | No |
| A class can use | Only one (`extends`) | Many (`implements`) |
| Use it for | A shared base with common code ("is-a" family) | A capability that unrelated classes can share |

> 🎯 **Interview tip:** When asked about the four pillars, give each a one-line definition plus an example from your project: "Encapsulation: MenuItem's price is private and can only change through a validated setter. Inheritance: Customer and Admin share a User parent. Polymorphism: each user type answers getRole() in its own way. Abstraction: the service layer calls DAO methods without knowing the SQL inside."

## 4. Access modifiers

| Modifier | Same class | Same package | Subclass in another package | Everywhere |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| (none: "package-private") | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes | No |
| `public` | Yes | Yes | Yes | Yes |

A **package** is a folder of related classes, like `com.foodorder`. The usual rule: make fields `private`, and make only the methods other classes need `public`.

## 5. final, static and enums

**`final`** means "cannot change":

- A `final` variable is assigned once (a constant: `final int MAX_QTY = 20;`).
- A `final` method cannot be overridden.
- A `final` class cannot be extended. `String` is a final class.

**`static`** means "belongs to the class, not to an object". A `static` field has one copy shared by all objects (for example, a counter of orders created). A `static` method can be called without an object (`Math.max(3, 5)`) and cannot use `this`.

An **enum** is a type with a fixed set of named values. It is safer than plain Strings because a typo will not compile.

```java
public class Main {
    public static void main(String[] args) {
        OrderStatus status = OrderStatus.PLACED;
        System.out.println(status + " " + status.ordinal());
        for (OrderStatus s : OrderStatus.values()) {
            System.out.print(s + " ");
        }
        System.out.println();
        System.out.println(OrderStatus.valueOf("DELIVERED") == OrderStatus.DELIVERED);
    }
}

enum OrderStatus { PLACED, PREPARING, OUT_FOR_DELIVERY, DELIVERED, CANCELLED }
```

**Output:**

```text
PLACED 0
PLACED PREPARING OUT_FOR_DELIVERY DELIVERED CANCELLED
true
```

`ordinal()` is the position (starting at 0), `values()` lists all values, and `valueOf()` turns text into an enum value. Enum values are single objects, so `==` is safe to compare them.

## 6. The equals() and hashCode() contract

By default, `equals()` compares references, like `==`. For business objects you usually want "same ID means equal". If you override `equals()`, you **must** also override `hashCode()`, because hash-based collections (`HashSet`, `HashMap`) use the hash code first to find the right bucket.

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        MenuItem a = new MenuItem(1, "Masala Dosa");
        MenuItem b = new MenuItem(1, "Masala Dosa");
        System.out.println(a == b);              // two different objects
        System.out.println(a.equals(b));         // same item id, so equal

        Set<MenuItem> menu = new HashSet<>();
        menu.add(a);
        menu.add(b);
        System.out.println(menu.size());         // the set treats them as one item
    }
}

class MenuItem {
    private final int itemId;
    private final String name;

    MenuItem(int itemId, String name) { this.itemId = itemId; this.name = name; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof MenuItem)) return false;
        return itemId == ((MenuItem) o).itemId;
    }

    @Override
    public int hashCode() { return Objects.hash(itemId); }   // equal objects, equal hash
}
```

**Output:**

```text
false
true
1
```

The contract: **if `a.equals(b)` is true, then `a.hashCode() == b.hashCode()` must be true.** (The reverse need not hold: different objects may share a hash.) When we tested this class without the `hashCode()` method, the set kept both copies and its size was 2.

> ⚠️ **Common mistake:** Overriding `equals()` but not `hashCode()`. Equal objects then land in different buckets, so a `HashSet` keeps duplicates and a `HashMap` cannot find keys you put in.

## 7. Composition vs inheritance

**Inheritance** models an **"is-a"** relationship: an Admin *is a* User. **Composition** models a **"has-a"** relationship: a Cart *has* order items. Composition is usually the safer default, because the parts can change independently and you avoid deep, fragile class trees.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        Cart cart = new Cart();
        cart.addItem("Masala Dosa", 120.0);         // overload 1: quantity 1
        cart.addItem("Masala Tea", 30.0, 2);        // overload 2: given quantity
        System.out.println(cart);                   // uses the overridden toString()
        System.out.println("total: " + cart.total());
    }
}

class OrderItem {
    final String name;
    final double price;
    final int qty;

    OrderItem(String name, double price, int qty) { this.name = name; this.price = price; this.qty = qty; }

    double lineTotal() { return price * qty; }
}

class Cart {
    private final List<OrderItem> items = new ArrayList<>();   // composition: a Cart HAS items

    void addItem(String name, double price) { addItem(name, price, 1); }
    void addItem(String name, double price, int qty) { items.add(new OrderItem(name, price, qty)); }

    double total() {
        double sum = 0;
        for (OrderItem item : items) { sum += item.lineTotal(); }
        return sum;
    }

    @Override
    public String toString() { return "Cart with " + items.size() + " lines"; }
}
```

**Output:**

```text
Cart with 2 lines
total: 180.0
```

The two `addItem` methods are overloads. `toString()` is an override of the method every class inherits from `Object`, the root of all Java classes.

## 8. Where this shows up on your CV

> 🧾 **On your CV:** "academic project: Online Food Ordering System in Java"

Your project description says it was built "using OOP", so expect "Explain the four pillars with examples from your project". Use the classes from this lesson: encapsulated `MenuItem` prices, `Customer` and `Admin` user types, composition in `Cart` and `Order`, and the `OrderStatus` enum. The full project walkthrough is in [Project: Online Food Ordering System](04_Your_Project_Online_Food_Ordering_System.md), and Python's version of these ideas is in [Functions, OOP, generators and decorators](../02_Python_for_Data_Engineering/04_Functions_OOP_Generators_And_Decorators.md).

## Quick recap

- A class is a blueprint; an object is an instance; a constructor sets its starting state; `this` is the current object.
- Encapsulation: private fields plus validated getters and setters.
- Inheritance: `extends` and `super(...)`; one parent class only.
- Polymorphism: overriding (runtime, `@Override`) and overloading (compile time).
- Abstraction: abstract classes (shared base, state, constructors) and interfaces (contracts; a class can implement many).
- Access: `private` < package-private < `protected` < `public`.
- `final` = cannot change, override or extend; `static` = belongs to the class; enums give fixed, type-safe values.
- Override `hashCode()` whenever you override `equals()`; prefer composition ("has-a") over inheritance ("is-a") when in doubt.

## Check yourself

**1. What is the difference between overloading and overriding?**

<details>
<summary>Show answer</summary>

Overloading: same method name, different parameters, in the same class; chosen at compile time. Overriding: a child class redefines a parent method with the same signature; chosen at runtime from the real object.

</details>

**2. When would you use an interface instead of an abstract class?**

<details>
<summary>Show answer</summary>

Use an interface for a capability that unrelated classes can share, or when a class needs several contracts, because a class can implement many interfaces. Use an abstract class for a family of related classes that share code and state.

</details>

**3. You override `equals()` in `MenuItem` but not `hashCode()`. What goes wrong?**

<details>
<summary>Show answer</summary>

Two equal items can get different hash codes, so a `HashSet` stores both and a `HashMap` may not find a key. The contract says equal objects must have equal hash codes.

</details>

**4. Why make the `price` field private?**

<details>
<summary>Show answer</summary>

Encapsulation: other classes can change the price only through `setPrice`, which rejects invalid values like negative prices. The rule lives in one place.

</details>

**5. Is "a Cart has OrderItems" inheritance or composition?**

<details>
<summary>Show answer</summary>

Composition ("has-a"): the Cart holds a list of OrderItem objects. Inheritance would mean a Cart *is an* OrderItem, which is wrong.

</details>

---
⬅️ Previous: [Java basics](01_Java_Basics.md) · 🏠 [Group home](README.md) · ➡️ Next: [Exceptions, collections, JDBC and Java 8](03_Exceptions_Collections_JDBC_And_Java_8.md)
