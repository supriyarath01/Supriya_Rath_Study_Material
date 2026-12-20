# 11 · Java

> **Study time for this group:** about 2 hours 25 minutes · **Day:** 6–7 of the 7-day plan · **Files:** 6

## Why this matters for your interview

Java is the third language on your CV and the language of your MCA project, the Online Food Ordering System. For a data engineering role, interviewers usually check the basics (JDK vs JRE vs JVM, OOP, collections, exceptions) and then ask you to explain your project. Java also sits underneath your data tools: Spark, Kafka and ActiveMQ all run on the JVM.

## What your CV says

> - "Languages: Python, SQL, Java"
> - "2023: Master in Computer Application from NIIS Institute of Business Administration, BPUT Rourkela, CGPA-8.89; academic project: Online Food Ordering System in Java"

## Concept map

The diagram shows how the lessons build up to your project.

```mermaid
flowchart LR
    A["Java basics<br/>JVM, types, strings"] --> B["OOP<br/>four pillars"]
    B --> C["Exceptions, collections,<br/>Java 8, JDBC"]
    C --> D["Your project<br/>Online Food Ordering System"]
    C --> E["Data tools on the JVM<br/>Spark, Kafka, ActiveMQ"]
```

## Files in this group

| # | File | What you will learn | Time |
|---|---|---|---|
| 1 | [Java basics](01_Java_Basics.md) | JDK, JRE, JVM, bytecode, types, operators, switch, loops, Strings, methods | 30 min |
| 2 | [OOP in Java](02_OOP_In_Java.md) | Classes, the four pillars, overloading vs overriding, interfaces, equals and hashCode | 35 min |
| 3 | [Exceptions, collections, JDBC and Java 8](03_Exceptions_Collections_JDBC_And_Java_8.md) | Exceptions, collections, HashMap internals, streams, threads, JDBC and transactions | 35 min |
| 4 | [Project: Online Food Ordering System](04_Your_Project_Online_Food_Ordering_System.md) | Your 30-second and 2-minute answers, architecture, the order transaction, 10 questions | 25 min |
| 5 | [Cheat sheet](05_Cheat_Sheet.md) | The whole group on two pages | 5 min |
| 6 | [Interview Q&A](06_Interview_QA.md) | 30 questions with model answers | 15 min |

## How to study this group

- Day 6: lessons 1 to 3. Day 7: the project file, the cheat sheet and the Q&A.
- Run every Java example. Java 11 or later can run a single file directly: save it as `Main.java` and run `java Main.java`. Lesson 3's file example reads `sample_data/stores.csv`, so run it from the `00_Start_Here` folder.
- Practice the 30-second and 2-minute project answers out loud until they feel natural, then answer the project questions without looking.
- For every OOP question, give a definition plus one example from your project.

---
⬅️ Previous group: [10 · AI and Data Science](../10_AI_and_Data_Science/README.md) · 🏠 [Home](../README.md) · ➡️ Next group: [12 · Git, Jenkins, CI/CD, AI Tools and Agile](../12_Git_Jenkins_CICD_AI_Tools_and_Agile/README.md)
