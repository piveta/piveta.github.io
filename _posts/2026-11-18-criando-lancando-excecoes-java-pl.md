---
layout: post
title: "Tworzenie i zgłaszanie wyjątków w Javie"
date: 2026-12-02
lang: pl
translation_id: criando-lancando-excecoes-java
permalink: /pl/creating-and-throwing-exceptions-in-java/
share_text: >-
  Przykład konta bankowego tworzy wyjątek sprawdzany dla wypłat ponad limit i objaśnia throw, throws oraz catch z wartościami BigDecimal.
---

Najczęściej używamy wyjątków z biblioteki standardowej albo utworzonych przez innych, na przykład autorów frameworków. Czasami jednak musimy tworzyć i zgłaszać własne wyjątki w rozwijanych klasach.

Załóżmy, że klasa `Account` ma limit pojedynczej wypłaty, reprezentowany przez pole `withdrawalLimit`. Moglibyśmy utworzyć klasę wyjątku używaną, gdy ktoś próbuje wypłacić kwotę przekraczającą limit:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Taka klasa pozwala zgłosić wyjątek przy wypłacie ponad limit. Poniższa klasa `Account` ma dwa pola: `withdrawalLimit`, reprezentujące limit wypłaty (wiersz 4), oraz `balance`, reprezentujące saldo konta (wiersz 5). Ma też konstruktor (od wiersza 6) i metodę `withdraw` (od wiersza 11). Metoda `withdraw` może zgłosić `WithdrawalLimitExceededException`. Metoda `main` (od wiersza 19) tworzy konto z saldem 10 000 reali brazylijskich i limitem 1000 reali na wypłatę. Następnie próbuje wypłacić 1500 reali. Wyjątek zostaje zgłoszony za pomocą `throw` (wiersz 14), a odpowiednia klauzula `catch` wyświetla `Limit exceeded!`:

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

Składnia zgłaszania wyjątku składa się ze słowa zastrzeżonego `throw` i następującego po nim obiektu wyjątku (obiektu `Throwable`):

```java
throw exceptionObject;    
```

Zatem:

- Zgłaszany obiekt musi być instancją `Throwable` lub jego podklasy, chociaż bezpośrednie zgłaszanie instancji `Throwable` jest nietypowe.
- W przypadku wyjątku sprawdzanego metoda musi zadeklarować go przez `throws` albo zgłosić w instrukcji `try` z klauzulą `catch`, która go obsłuży.
- Dla wyjątku niesprawdzanego ani `throws`, ani instrukcja `try` nie są wymagane.
- Instrukcja `throw` może wystąpić w dowolnym miejscu ciała metody, także w klauzuli `catch` lub bloku `finally`.

W tym przykładzie utworzyliśmy klasę dziedziczącą po `Exception`, więc jest to wyjątek sprawdzany. Jeśli potrzebny jest wyjątek niesprawdzany, można zamiast tego rozszerzyć `RuntimeException`. Warto również zapewnić często używane konstruktory, jeśli trzeba rozszerzyć lub zmienić zachowanie klasy bazowej wyjątku.

---

*Artykuł opracowano na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) autorstwa Eduardo Kessler Piveta.*
