# Java Basics

> **Group:** 11 · Java · **Lesson 1 of 4** · **Study time:** about 30 minutes
>
> **You will learn:**
> - the difference between the JDK, the JRE and the JVM, and what "write once, run anywhere" means
> - how to compile and run a Java program, and what a class with a `main` method is
> - primitive vs reference types, operators, conditions, `switch`, loops and arrays
> - why Strings are immutable and when to use `StringBuilder`
> - how methods, overloading and `static` work, and how Java differs from Python

## 1. The big picture, in plain words

**Java** is a general-purpose, object-oriented programming language. It is used for large business applications, Android apps and many back-end systems. It also matters for data engineering: Apache Spark, Apache Kafka and ActiveMQ all run on Java's platform.

Unlike Python, Java is **compiled** before it runs, and it is **statically typed**: every variable has a fixed type that the compiler checks. Many mistakes are caught before the program ever runs.

### JDK, JRE and JVM

Java code is not compiled to machine code for one computer. The compiler, **`javac`**, turns your `.java` source file into **bytecode** (a `.class` file). The **JVM** (Java Virtual Machine) then runs that bytecode on any operating system. The diagram shows the path.

```mermaid
flowchart LR
    A["Main.java<br/>source code"] -->|"javac compiles"| B["Main.class<br/>bytecode"]
    B --> C["JVM on Windows"]
    B --> D["JVM on Linux"]
    B --> E["JVM on Mac"]
```

| Part | What it is | Who needs it |
|---|---|---|
| **JVM** | The engine that runs bytecode; also manages memory and garbage collection | Every machine that runs Java |
| **JRE** (Java Runtime Environment) | The JVM plus the standard libraries | People who only run Java programs |
| **JDK** (Java Development Kit) | The JRE plus developer tools: `javac`, debugger, `jar` | Developers |

> 💡 **Analogy:** Bytecode is like a video file (MP4). The JVM is the video player. The same file plays on any phone or laptop that has a player. That is Java's promise: "write once, run anywhere".

## 2. Your first program

Every Java program lives inside a **class**. Execution starts at the **`main` method**, which must have exactly this signature:

```java
public class Main {
    public static void main(String[] args) {
        int storeId = 101;
        double unitPrice = 60.0;
        boolean inStock = true;
        char grade = 'A';
        long dailyRows = 4_000_000L;
        String productName = "Milk 1L";       // String is a reference type

        System.out.println(productName + " costs " + unitPrice + " at store " + storeId);
        System.out.println("in stock: " + inStock + ", grade: " + grade + ", rows: " + dailyRows);
    }
}
```

**Output:**

```text
Milk 1L costs 60.0 at store 101
in stock: true, grade: A, rows: 4000000
```

Save it as `Main.java`, then compile and run:

```bash
javac Main.java     # creates Main.class (bytecode)
java Main           # the JVM runs the class
java Main.java      # Java 11+: compile in memory and run in one step
```

- `public static void main(String[] args)`: `public` so the JVM can call it, `static` so it runs without creating an object, `void` because it returns nothing, and `args` holds command-line arguments.
- Every statement ends with `;`, and blocks use `{ }` instead of indentation.
- `System.out.println` prints a line. `+` joins Strings with other values.

## 3. Primitive types and reference types

A **primitive type** holds a simple value directly. Java has exactly eight:

| Type | Holds | Example |
|---|---|---|
| `byte`, `short`, `int`, `long` | Whole numbers of growing size | `int qty = 10;` `long rows = 4_000_000L;` |
| `float`, `double` | Decimal numbers (binary, approximate) | `double price = 60.0;` |
| `char` | One character | `char grade = 'A';` |
| `boolean` | `true` or `false` | `boolean inStock = true;` |

A **reference type** holds a *reference* (an address) to an object: `String`, arrays, and every class you write. A reference can be `null`, meaning "points to nothing". Primitives can never be `null`.

> 📌 **Remember:** 8 primitives: byte, short, int, long, float, double, char, boolean. Everything else is a reference type. For exact money values, Java uses the `BigDecimal` class, just as Python uses `Decimal`.

## 4. Operators and type casting

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(7 / 2);            // int / int gives an int
        System.out.println(7 % 2);            // remainder
        System.out.println(7.0 / 2);          // a double in the division gives a double
        System.out.println((double) 7 / 2);   // cast first, then divide
        int qty = 10;
        qty += 5;
        qty++;
        System.out.println(qty);
        System.out.println(0.1 + 0.2);        // the same float trap as Python
    }
}
```

**Output:**

```text
3
1
3.5
3.5
16
0.30000000000000004
```

Dividing two `int` values drops the fraction: `7 / 2` is `3`. To get `3.5`, make one side a `double`, for example with a **cast**: `(double) 7`. `qty++` adds 1. Comparison (`==`, `!=`, `<`, `>`) and logical operators (`&&`, `||`, `!`) work as you expect.

> ⚠️ **Common mistake:** Computing an average as `int total / int count`. The result is cut to a whole number. Cast one side to `double` first.

## 5. Conditions, loops and arrays

An **array** is a fixed-size list of values of one type. Its size is set when it is created and never changes.

```java
public class Main {
    public static void main(String[] args) {
        String[] skus = {"SKU001", "SKU002", "SKU003"};
        int[] onHand = {25, 4, 0};

        for (int i = 0; i < onHand.length; i++) {
            String status;
            if (onHand[i] == 0) {
                status = "stock-out";
            } else if (onHand[i] < 5) {
                status = "low";
            } else {
                status = "ok";
            }
            System.out.println(skus[i] + " " + onHand[i] + " " + status);
        }

        int total = 0;
        for (int qty : onHand) {              // enhanced for loop: each value in turn
            total += qty;
        }
        System.out.println("total on hand: " + total);
    }
}
```

**Output:**

```text
SKU001 25 ok
SKU002 4 low
SKU003 0 stock-out
total on hand: 29
```

The classic `for` loop has three parts: start (`int i = 0`), condition (`i < onHand.length`), and step (`i++`). Java also has `while` and `do-while` loops, plus `break` and `continue`, which work as in Python.

### switch

```java
public class Main {
    public static void main(String[] args) {
        String status = "PLACED";

        switch (status) {                         // classic switch statement
            case "PLACED":
                System.out.println("Send to kitchen");
                break;                            // without break, it falls through
            case "DELIVERED":
                System.out.println("Close the order");
                break;
            default:
                System.out.println("Unknown status");
        }

        String next = switch (status) {           // switch expression (Java 14+)
            case "PLACED" -> "PREPARING";
            case "PREPARING" -> "OUT_FOR_DELIVERY";
            default -> "DONE";
        };
        System.out.println(next);
    }
}
```

**Output:**

```text
Send to kitchen
PREPARING
```

In the classic form, forgetting `break` makes execution "fall through" into the next case. The newer arrow form has no fall-through and returns a value.

## 6. Strings and StringBuilder

A `String` is **immutable**: once created, it never changes. Methods like `toUpperCase()` return a new String.

```java
public class Main {
    public static void main(String[] args) {
        String a = "milk";
        String b = new String("milk");
        System.out.println(a == b);               // compares references (addresses)
        System.out.println(a.equals(b));          // compares the text
        String upper = a.toUpperCase();           // returns a new String
        System.out.println(a + " " + upper);      // a itself never changes

        StringBuilder sb = new StringBuilder();   // mutable, for building text in loops
        for (int i = 1; i <= 3; i++) {
            sb.append("SKU00").append(i).append(";");
        }
        System.out.println(sb.toString());
    }
}
```

**Output:**

```text
false
true
milk MILK
SKU001;SKU002;SKU003;
```

`==` on objects asks "are these the same object?", not "is the text the same?". Always compare Strings with `.equals()`. Because Strings are immutable, adding to a String in a loop creates a new String every time; **`StringBuilder`** changes one buffer in place, which is much faster.

> 🎯 **Interview tip:** "Why are Strings immutable in Java?" Answer: they are safe to share between threads, safe to use as keys in a HashMap (their hash never changes), and Java can reuse equal String literals from a shared pool to save memory.

## 7. Methods, overloading and static

A **method** is a named block of code inside a class. **Overloading** means several methods with the same name but different parameter lists; Java picks the right one from the arguments. **`static`** members belong to the class itself, not to any one object.

```java
public class Main {
    static int ordersPlaced = 0;                  // static: one copy for the whole class

    static double lineAmount(int qty, double unitPrice) {
        return qty * unitPrice;
    }

    static double lineAmount(int qty, double unitPrice, double discount) {   // overload
        return qty * unitPrice * (1 - discount);
    }

    public static void main(String[] args) {
        System.out.println(lineAmount(10, 60.0));
        System.out.println(lineAmount(10, 60.0, 0.1));
        ordersPlaced++;
        System.out.println("orders placed: " + ordersPlaced);
    }
}
```

**Output:**

```text
600.0
540.0
orders placed: 1
```

A method declares its return type (`double`) and the type of each parameter. Overloads must differ in their parameters; a different return type alone is not enough.

## 8. Java vs Python

| | Java | Python |
|---|---|---|
| Typing | Static: types checked at compile time | Dynamic: types checked while running |
| Running | Compiled to bytecode, run on the JVM | Interpreted |
| Syntax | Braces `{ }` and semicolons | Indentation |
| Speed | Usually faster for heavy computation | Slower, but quick to write |
| Structure | Everything inside classes | Scripts, functions or classes |
| In data engineering | Spark (with Scala), Kafka, ActiveMQ, Hadoop are JVM-based | PySpark, Pandas, cloud client scripts, Hugging Face |

## 9. Where this shows up on your CV

> 🧾 **On your CV:** "Languages: Python, SQL, Java" and "academic project: Online Food Ordering System in Java"

Java is your third language and the language of your MCA project. Interviewers for data roles usually ask basics (JDK vs JRE vs JVM, `==` vs `equals`, String immutability) and then your project. It also helps to know that Spark runs on the JVM: PySpark is a Python layer that talks to Spark's JVM engine. Your project is explained in [Project: Online Food Ordering System](04_Your_Project_Online_Food_Ordering_System.md).

## Quick recap

- `javac` compiles `.java` source into bytecode; the JVM runs bytecode on any OS ("write once, run anywhere").
- JDK = JRE + developer tools; JRE = JVM + libraries.
- Execution starts at `public static void main(String[] args)` inside a class.
- 8 primitive types; everything else (String, arrays, your classes) is a reference type and can be `null`.
- `int / int` drops the fraction; cast to `double` to keep it.
- Classic `switch` needs `break`; the arrow form has no fall-through.
- Strings are immutable; compare them with `.equals()`; build text with `StringBuilder`.
- Overloading = same name, different parameters; `static` = belongs to the class.

## Check yourself

**1. What is the difference between the JDK, JRE and JVM?**

<details>
<summary>Show answer</summary>

The JVM runs bytecode. The JRE is the JVM plus the standard libraries, enough to run programs. The JDK is the JRE plus developer tools like the `javac` compiler, needed to write and build programs.

</details>

**2. What does `System.out.println(7 / 2);` print, and why?**

<details>
<summary>Show answer</summary>

`3`. Both values are `int`, so Java does integer division and drops the fraction. `7.0 / 2` or `(double) 7 / 2` gives `3.5`.

</details>

**3. Why does `a == b` print `false` when both Strings contain "milk"?**

<details>
<summary>Show answer</summary>

`==` compares references: `b` was created with `new String(...)`, so it is a different object. `a.equals(b)` compares the text and returns `true`.

</details>

**4. Why use `StringBuilder` inside a loop?**

<details>
<summary>Show answer</summary>

Strings are immutable, so each `+` in a loop creates a new String object. `StringBuilder` changes one buffer in place, which is faster and uses less memory.

</details>

**5. Can two overloaded methods differ only in their return type?**

<details>
<summary>Show answer</summary>

No. Overloads must have different parameter lists (number, types or order of parameters). A different return type alone gives a compile error.

</details>

---
⬅️ Previous: [Group home](README.md) · 🏠 [Group home](README.md) · ➡️ Next: [OOP in Java](02_OOP_In_Java.md)
