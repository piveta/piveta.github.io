---
layout: post
title: "Java에서 예외 생성하고 던지기"
date: 2026-12-02
lang: ko
translation_id: criando-lancando-excecoes-java
permalink: /ko/creating-and-throwing-exceptions-in-java/
share_text: >-
  은행 계좌 예제에서 출금 한도를 넘을 때의 검사 예외를 만들고 BigDecimal 값으로 throw, throws, catch를 설명합니다.
---

대부분은 표준 라이브러리나 프레임워크 개발자 등 다른 사람이 만든 예외를 사용합니다. 하지만 직접 개발하는 클래스에서 자체 예외를 만들고 던져야 할 때도 있습니다.

`Account` 클래스에 한 번의 출금 한도를 나타내는 `withdrawalLimit` 필드가 있다고 가정해 봅시다. 한도를 넘는 출금을 시도할 때 사용할 예외 클래스를 만들 수 있습니다.

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

이 클래스를 이용하면 출금액이 한도를 넘을 때 예외를 던질 수 있습니다. 다음 `Account` 클래스에는 출금 한도를 나타내는 `withdrawalLimit`(4행)과 계좌 잔액을 나타내는 `balance`(5행)라는 두 필드가 있습니다. 생성자(6행부터)와 `withdraw` 메서드(11행부터)도 있습니다. `withdraw`는 `WithdrawalLimitExceededException`을 던질 수 있습니다. `main` 메서드(19행부터)는 잔액 10,000브라질 헤알과 건당 출금 한도 1,000헤알인 계좌를 만들고 1,500헤알을 출금하려고 합니다. 예외가 `throw`로 발생하고(14행), 해당 `catch` 절에서 `Limit exceeded!`를 표시합니다.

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

예외를 던지는 문법은 예약어 `throw` 뒤에 예외 객체(`Throwable` 객체)를 두는 방식입니다.

```java
throw exceptionObject;    
```

따라서 다음 조건이 적용됩니다.

- 던지는 객체는 `Throwable` 또는 그 하위 클래스의 인스턴스여야 합니다. 다만 `Throwable` 자체의 인스턴스를 직접 던지는 일은 드뭅니다.
- 검사 예외는 메서드가 `throws`로 선언하거나, 해당 예외를 처리하는 `catch` 절이 있는 `try` 문 안에서 던져야 합니다.
- 비검사 예외에는 `throws`나 `try` 문이 필수가 아닙니다.
- `throw` 문은 `catch` 절과 `finally` 블록을 포함하여 메서드 본문의 어느 곳에나 올 수 있습니다.

이 예에서는 `Exception`을 확장하는 클래스를 만들었으므로 검사 예외입니다. 비검사 예외가 필요하면 `RuntimeException`을 확장할 수 있습니다. 예외 상위 클래스의 동작을 확장하거나 변경해야 한다면 자주 사용하는 생성자를 제공하는 것도 좋습니다.

---

*이 글은 Eduardo Kessler Piveta의 책 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
