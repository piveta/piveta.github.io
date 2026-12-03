---
layout: post
title: "Creating and Throwing Exceptions in Java"
date: 2026-12-02
lang: en
translation_id: criando-lancando-excecoes-java
permalink: /en/creating-and-throwing-exceptions-in-java/
share_text: >-
  A bank account example creates a checked exception for withdrawals above a limit and illustrates throw, throws, and catch with BigDecimal values.
---

Most of the time, we use exceptions from the standard library or created by others, such as framework developers. In some cases, however, we may need to create and throw our own exceptions in the classes we develop.

Suppose an `Account` class has a per-withdrawal limit, represented by a field named `withdrawalLimit`. We could create an exception class to use whenever an attempted withdrawal exceeds that limit:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

This class could then be used to throw an exception when a withdrawal exceeds the limit. The following `Account` class has two fields: `withdrawalLimit`, which represents the withdrawal limit (line 4), and `balance`, which represents the account balance (line 5). It also has a constructor (starting at line 6) and a `withdraw` method (starting at line 11). The `withdraw` method may throw a `WithdrawalLimitExceededException`. The `main` method (starting at line 19) creates an account with a balance of 10,000 Brazilian reais and a per-withdrawal limit of 1,000 reais. It attempts to withdraw 1,500 reais. The exception is thrown with `throw` (line 14), and the corresponding `catch` clause displays `Limit exceeded!`:

```java
import java.math.BigDecimal;

public class Account {
    private BigDecimal withdrawalLimit; 
    private BigDecimal balance;
    public Account(BigDecimal balance, 
                   BigDecimal withdrawalLimit){
        this.balance = balance;
        this.withdrawalLimit = withdrawalLimit;
    }
    public void withdraw(BigDecimal amount)
            throws WithdrawalLimitExceededException {
        if (amount.compareTo(withdrawalLimit) > 0)
            throw new WithdrawalLimitExceededException 
                    ("Limit exceeded: " + amount);
        balance = balance.subtract(amount);
    }

    public static void main() { 
        Account account = new Account(new BigDecimal(10000), 
                                      new BigDecimal(1000));
        try {
            account.withdraw(new BigDecimal(1500));
        } catch (WithdrawalLimitExceededException e) {
            IO.println("Limit exceeded!");
        }
    }
}
```

The syntax for throwing an exception consists of the reserved word `throw` followed by an exception object (some `Throwable` object):

```java
throw exceptionObject;    
```

Therefore:

- The thrown object must be an instance of `Throwable` or a subclass of it, although throwing a direct instance of `Throwable` is unusual.
- For a checked exception, the method must either declare it with `throws` or throw it inside a `try` statement with a `catch` clause that handles it.
- For an unchecked exception, neither `throws` nor a `try` statement is required.
- A `throw` statement can occur anywhere in a method body, including a `catch` clause or a `finally` block.

In this example, we created a class that extends `Exception`, so it is a checked exception. When an unchecked exception is needed, we can extend `RuntimeException` instead. It is also useful to provide the exception's commonly used constructors if the superclass behavior needs to be extended or modified.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
