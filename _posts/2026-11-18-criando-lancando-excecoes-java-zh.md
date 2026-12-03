---
layout: post
title: "在 Java 中创建并抛出异常"
date: 2026-12-02
lang: zh
translation_id: criando-lancando-excecoes-java
permalink: /zh/creating-and-throwing-exceptions-in-java/
share_text: >-
  银行账户示例为超出单次取款限额的情况创建受检异常，并用 BigDecimal 展示 throw、throws 和 catch。
---

大多数时候，我们使用标准库或其他人（如框架开发者）创建的异常。不过，有时也需要在自己开发的类中创建并抛出自定义异常。

假设 `Account` 类有一个表示单次取款限额的字段 `withdrawalLimit`。当尝试提取超过该限额的金额时，可以使用自定义异常类：

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

这样，当取款金额超出限额时，就可以抛出该异常。下面的 `Account` 类有两个字段：表示取款限额的 `withdrawalLimit`（第 4 行），以及表示账户余额的 `balance`（第 5 行）。它还有构造函数（从第 6 行开始）和 `withdraw` 方法（从第 11 行开始）。`withdraw` 可能抛出 `WithdrawalLimitExceededException`。`main` 方法（从第 19 行开始）创建一个余额为 10,000 巴西雷亚尔、单次取款限额为 1,000 雷亚尔的账户，并尝试取出 1,500 雷亚尔。异常通过 `throw` 抛出（第 14 行），相应的 `catch` 子句显示 `Limit exceeded!`：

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

抛出异常的语法由保留字 `throw` 和后面的异常对象（某个 `Throwable` 对象）组成：

```java
throw exceptionObject;    
```

因此：

- 被抛出的对象必须是 `Throwable` 或其子类的实例，尽管通常不会直接抛出 `Throwable` 实例。
- 对于受检异常，方法必须用 `throws` 声明它，或者在带有相应 `catch` 子句的 `try` 语句中抛出它。
- 对于非受检异常，`throws` 和 `try` 语句都不是必需的。
- `throw` 语句可以出现在方法体的任何位置，包括 `catch` 子句或 `finally` 块中。

在这个例子中，我们创建的类继承 `Exception`，因此它是受检异常。如果需要非受检异常，可以改为继承 `RuntimeException`。如果需要扩展或修改异常父类的行为，提供常用构造函数也很有帮助。

---

*本文改编自 Eduardo Kessler Piveta 的著作 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
