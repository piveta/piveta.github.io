---
layout: post
title: "Skapa och kasta undantag i Java"
date: 2026-12-02
lang: sv
translation_id: criando-lancando-excecoes-java
permalink: /sv/creating-and-throwing-exceptions-in-java/
share_text: >-
  Ett bankkontoexempel skapar ett kontrollerat undantag för uttag över en gräns och visar throw, throws och catch med BigDecimal-värden.
---

Oftast använder vi undantag från standardbiblioteket eller sådana som andra har skapat, till exempel ramverksutvecklare. I vissa fall behöver vi ändå skapa och kasta egna undantag i de klasser vi utvecklar.

Anta att klassen `Account` har en gräns för varje uttag, representerad av fältet `withdrawalLimit`. Vi kan skapa en undantagsklass som används när ett försök till uttag överskrider gränsen:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Klassen kan sedan användas för att kasta ett undantag när uttaget överskrider gränsen. Följande `Account`-klass har två fält: `withdrawalLimit`, som anger uttagsgränsen (rad 4), och `balance`, som anger saldot (rad 5). Den har också en konstruktor (från rad 6) och metoden `withdraw` (från rad 11). Metoden `withdraw` kan kasta ett `WithdrawalLimitExceededException`. Metoden `main` (från rad 19) skapar ett konto med saldot 10 000 brasilianska real och en uttagsgräns på 1 000 real. Den försöker ta ut 1 500 real. Undantaget kastas med `throw` (rad 14), och motsvarande `catch`-sats visar `Limit exceeded!`:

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

Syntaxen för att kasta ett undantag består av det reserverade ordet `throw` följt av ett undantagsobjekt (ett `Throwable`-objekt):

```java
throw exceptionObject;    
```

Alltså gäller följande:

- Objektet som kastas måste vara en instans av `Throwable` eller en underklass, även om det är ovanligt att kasta en instans av `Throwable` direkt.
- För ett kontrollerat undantag måste metoden antingen deklarera det med `throws` eller kasta det i en `try`-sats med en `catch`-sats som hanterar det.
- För ett okontrollerat undantag krävs varken `throws` eller en `try`-sats.
- En `throw`-sats kan förekomma var som helst i metodkroppen, även i en `catch`-sats eller ett `finally`-block.

I exemplet skapade vi en klass som ärver från `Exception`, så undantaget är kontrollerat. Om ett okontrollerat undantag behövs kan klassen i stället ärva från `RuntimeException`. Det är också användbart att tillhandahålla de vanliga konstruktorerna för undantaget om superklassens beteende behöver utökas eller ändras.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
