---
layout: post
title: "Créer et lever des exceptions en Java"
date: 2026-12-02
lang: fr
translation_id: criando-lancando-excecoes-java
permalink: /fr/creating-and-throwing-exceptions-in-java/
share_text: >-
  Un exemple de compte bancaire crée une exception vérifiée pour les retraits au-delà d’une limite et illustre throw, throws et catch avec BigDecimal.
---

Le plus souvent, nous utilisons des exceptions de la bibliothèque standard ou créées par d’autres personnes, par exemple les développeurs de frameworks. Dans certains cas, nous devons toutefois créer et lever nos propres exceptions dans les classes que nous développons.

Supposons qu’une classe `Account` comporte une limite par retrait, représentée par l’attribut `withdrawalLimit`. Nous pourrions créer une classe d’exception à utiliser lorsqu’un retrait dépasse cette limite :

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Cette classe peut alors servir à lever une exception lorsqu’un retrait dépasse la limite. La classe `Account` suivante possède deux attributs : `withdrawalLimit`, qui représente la limite de retrait (ligne 4), et `balance`, qui représente le solde du compte (ligne 5). Elle comporte également un constructeur (à partir de la ligne 6) et une méthode `withdraw` (à partir de la ligne 11). `withdraw` peut lever une `WithdrawalLimitExceededException`. La méthode `main` (à partir de la ligne 19) crée un compte dont le solde est de 10 000 réaux brésiliens et dont la limite par retrait est de 1 000 réaux. Elle tente de retirer 1 500 réaux. L’exception est levée avec `throw` (ligne 14), et la clause `catch` correspondante affiche `Limit exceeded!` :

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

La syntaxe permettant de lever une exception se compose du mot réservé `throw` suivi d’un objet exception (un objet `Throwable`) :

```java
throw exceptionObject;    
```

Par conséquent :

- L’objet levé doit être une instance de `Throwable` ou d’une de ses sous-classes, même s’il est inhabituel de lever directement une instance de `Throwable`.
- Pour une exception vérifiée, la méthode doit soit la déclarer avec `throws`, soit la lever dans une instruction `try` munie d’une clause `catch` qui la traite.
- Pour une exception non vérifiée, ni `throws` ni une instruction `try` ne sont obligatoires.
- Une instruction `throw` peut apparaître n’importe où dans le corps d’une méthode, y compris dans une clause `catch` ou un bloc `finally`.

Dans cet exemple, nous avons créé une classe qui étend `Exception` : il s’agit donc d’une exception vérifiée. Pour une exception non vérifiée, nous pouvons plutôt étendre `RuntimeException`. Il est également utile de fournir les constructeurs couramment employés si le comportement de la superclasse de l’exception doit être étendu ou modifié.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
