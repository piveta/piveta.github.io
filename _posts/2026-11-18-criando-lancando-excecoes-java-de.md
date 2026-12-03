---
layout: post
title: "Ausnahmen in Java erstellen und auslösen"
date: 2026-12-02
lang: de
translation_id: criando-lancando-excecoes-java
permalink: /de/creating-and-throwing-exceptions-in-java/
share_text: >-
  Ein Bankkonto-Beispiel erstellt eine geprüfte Ausnahme für Abhebungen über einem Grenzwert und zeigt throw, throws und catch mit BigDecimal-Werten.
---

Meist verwenden wir Ausnahmen aus der Standardbibliothek oder solche, die andere, etwa Framework-Entwickler, erstellt haben. In manchen Fällen müssen wir jedoch in unseren eigenen Klassen Ausnahmen erstellen und auslösen.

Angenommen, eine Klasse `Account` besitzt einen Höchstbetrag pro Abhebung, dargestellt durch das Feld `withdrawalLimit`. Für den Versuch, einen höheren Betrag abzuheben, könnten wir eine eigene Ausnahmeklasse erstellen:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Diese Klasse kann eine Ausnahme auslösen, wenn eine Abhebung den Grenzwert überschreitet. Die folgende Klasse `Account` besitzt zwei Felder: `withdrawalLimit` für den Abhebungsgrenzwert (Zeile 4) und `balance` für den Kontostand (Zeile 5). Sie hat außerdem einen Konstruktor (ab Zeile 6) und eine Methode `withdraw` (ab Zeile 11). `withdraw` kann eine `WithdrawalLimitExceededException` auslösen. Die Methode `main` (ab Zeile 19) erstellt ein Konto mit 10.000 brasilianischen Real Guthaben und einem Grenzwert von 1.000 Real pro Abhebung. Sie versucht, 1.500 Real abzuheben. Die Ausnahme wird mit `throw` ausgelöst (Zeile 14), und die zugehörige `catch`-Klausel zeigt `Limit exceeded!` an:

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

Die Syntax zum Auslösen einer Ausnahme besteht aus dem reservierten Wort `throw`, gefolgt von einem Ausnahmeobjekt (einem `Throwable`-Objekt):

```java
throw exceptionObject;    
```

Daraus folgt:

- Das ausgelöste Objekt muss eine Instanz von `Throwable` oder einer Unterklasse sein; eine direkte `Throwable`-Instanz auszulösen ist jedoch unüblich.
- Bei einer geprüften Ausnahme muss die Methode sie entweder mit `throws` deklarieren oder sie innerhalb einer `try`-Anweisung mit einer passenden `catch`-Klausel auslösen.
- Bei ungeprüften Ausnahmen sind weder `throws` noch eine `try`-Anweisung vorgeschrieben.
- Eine `throw`-Anweisung kann an jeder Stelle eines Methodenrumpfs stehen, auch in einer `catch`-Klausel oder einem `finally`-Block.

Im Beispiel haben wir eine Klasse erstellt, die `Exception` erweitert. Damit ist sie eine geprüfte Ausnahme. Für eine ungeprüfte Ausnahme können wir stattdessen `RuntimeException` erweitern. Außerdem ist es sinnvoll, häufig benötigte Konstruktoren bereitzustellen, wenn das Verhalten der Ausnahme-Oberklasse erweitert oder verändert werden soll.

---

*Dieser Artikel basiert auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
