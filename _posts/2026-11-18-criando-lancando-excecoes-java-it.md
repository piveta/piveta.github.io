---
layout: post
title: "Creare e lanciare eccezioni in Java"
date: 2026-12-02
lang: it
translation_id: criando-lancando-excecoes-java
permalink: /it/creating-and-throwing-exceptions-in-java/
share_text: >-
  Un esempio di conto bancario crea un’eccezione controllata per i prelievi oltre un limite e illustra throw, throws e catch con valori BigDecimal.
---

Nella maggior parte dei casi usiamo eccezioni della libreria standard o create da altri, per esempio dagli sviluppatori di framework. A volte, però, dobbiamo creare e lanciare eccezioni proprie nelle classi che sviluppiamo.

Supponiamo che una classe `Account` abbia un limite per singolo prelievo, rappresentato dal campo `withdrawalLimit`. Potremmo creare una classe di eccezione da utilizzare quando si tenta un prelievo superiore a quel limite:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Questa classe può quindi lanciare un’eccezione quando un prelievo supera il limite. La classe `Account` seguente ha due campi: `withdrawalLimit`, che rappresenta il limite di prelievo (riga 4), e `balance`, che rappresenta il saldo del conto (riga 5). Ha anche un costruttore (dalla riga 6) e un metodo `withdraw` (dalla riga 11). `withdraw` può lanciare una `WithdrawalLimitExceededException`. Il metodo `main` (dalla riga 19) crea un conto con saldo di 10.000 real brasiliani e limite di 1.000 real per prelievo. Tenta poi di prelevare 1.500 real. L’eccezione viene lanciata con `throw` (riga 14) e la corrispondente clausola `catch` visualizza `Limit exceeded!`:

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

La sintassi per lanciare un’eccezione consiste nella parola riservata `throw` seguita da un oggetto eccezione (un oggetto `Throwable`):

```java
throw exceptionObject;    
```

Quindi:

- L’oggetto lanciato deve essere un’istanza di `Throwable` o di una sua sottoclasse, anche se lanciare direttamente un’istanza di `Throwable` è insolito.
- Per un’eccezione controllata, il metodo deve dichiararla con `throws` oppure lanciarla in un’istruzione `try` con una clausola `catch` che la gestisca.
- Per un’eccezione non controllata, non sono obbligatori né `throws` né un’istruzione `try`.
- Un’istruzione `throw` può apparire in qualsiasi punto del corpo di un metodo, anche in una clausola `catch` o in un blocco `finally`.

In questo esempio abbiamo creato una classe che estende `Exception`: si tratta quindi di un’eccezione controllata. Quando serve un’eccezione non controllata possiamo invece estendere `RuntimeException`. Conviene inoltre fornire i costruttori più usati se occorre estendere o modificare il comportamento della superclasse dell’eccezione.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
