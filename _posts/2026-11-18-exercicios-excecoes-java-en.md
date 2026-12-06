---
layout: post
title: "Exception Handling Exercises in Java"
date: 2026-11-18
lang: en
translation_id: exercicios-excecoes-java
permalink: /en/java-exception-handling-exercises/
share_text: >-
  Ten Java exercises cover ArithmeticException, input conversion, FileReader, try-with-resources, throws, and database exceptions.
---

The following exercises address catching, propagating, and creating exceptions in Java. Each task can be understood from its own description; dependencies between exercises are stated explicitly.

1. Write a program that reads two integers and divides the first by the second. Handle the `ArithmeticException` that may occur if the second number is zero (division by zero).

2. Create a utility class named `Util` with a static method named `readInteger(String prompt)`. The method displays the `String` named `prompt` and reads a `String` from standard input. It then converts the input to an `Integer`. If conversion is not possible, catch the exception, display an error message, and ask for another number. Create an example class that uses the `readInteger` method of `Util`.

3. Create another static method named `readInteger` in the `Util` class from the previous exercise:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Create an exception named `OutOfRangeException`. Implement the method as in the previous exercise, adding checks for lower and upper bounds. If either bound is exceeded, throw an `OutOfRangeException`. Create an example class to illustrate the method and the proposed exception.

4. Write a program that uses a `FileReader` to read any file (store the filename in a `String` variable or read it from standard input) and display its contents. Catch any `IOException` that occurs. Close the `FileReader` in a `finally` block.

5. Modify the previous exercise to use try-with-resources instead of a `finally` block.

6. Modify the previous exercise so that `IOException` is no longer caught. Add a `throws` clause instead.

7. Explain the use of `NullPointerException`: when it occurs, how to avoid it, and how to throw an exception of this type. Research the use of `Optional` and `@NotNull` to prevent occurrences of this exception.

8. Each database management system (DBMS) provides its own, usually different, codes for the errors and exceptions that can occur when SQL statements are executed. Create a data access object (DAO) for an entity of your choice, with a method that inserts it into any DBMS. Catch a `SQLException` when a primary key violation occurs (an attempt to insert a duplicate key), and display an error message.

9. Extend the previous exercise so that the message is handled for your chosen database and for other commonly used relational databases (limit the solution to three distinct databases). Note that each database has its own error codes. Also investigate how object-relational mapping frameworks handle this problem, making the developer's work easier.

10. Extend the previous exercise by creating an exception named `DuplicateKeyException`. Instead of merely catching the `SQLException` and displaying a message, catch the original exception and throw a `DuplicateKeyException` when a primary key violation occurs. Create an example class that instantiates the DAO, calls the insertion method, and catches the duplicate-key exception.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
