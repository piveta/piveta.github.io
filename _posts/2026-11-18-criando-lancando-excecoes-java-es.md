---
layout: post
title: "Creación y lanzamiento de excepciones en Java"
date: 2026-12-02
lang: es
translation_id: criando-lancando-excecoes-java
permalink: /es/creating-and-throwing-exceptions-in-java/
share_text: >-
  Un ejemplo de cuenta bancaria crea una excepción verificada para retiradas que superan un límite y muestra throw, throws y catch con valores BigDecimal.
---

La mayor parte del tiempo usamos excepciones de la biblioteca estándar o creadas por otras personas, como los desarrolladores de frameworks. Sin embargo, en algunos casos necesitamos crear y lanzar nuestras propias excepciones en las clases que desarrollamos.

Supongamos que una clase `Account` tiene un límite por retirada, representado por el atributo `withdrawalLimit`. Podríamos crear una clase de excepción para utilizarla cuando se intente retirar un importe superior a ese límite:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Esta clase puede lanzar una excepción cuando una retirada supere el límite. La siguiente clase `Account` tiene dos atributos: `withdrawalLimit`, que representa el límite de retirada (línea 4), y `balance`, que representa el saldo de la cuenta (línea 5). También tiene un constructor (a partir de la línea 6) y un método `withdraw` (a partir de la línea 11). El método `withdraw` puede lanzar una `WithdrawalLimitExceededException`. El método `main` (a partir de la línea 19) crea una cuenta con un saldo de 10.000 reales brasileños y un límite por retirada de 1.000 reales. Intenta retirar 1.500 reales. La excepción se lanza con `throw` (línea 14), y la cláusula `catch` correspondiente muestra `Limit exceeded!`:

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

La sintaxis para lanzar una excepción consta de la palabra reservada `throw` seguida de un objeto de excepción (algún objeto `Throwable`):

```java
throw exceptionObject;    
```

Por tanto:

- El objeto lanzado debe ser una instancia de `Throwable` o de una subclase suya, aunque no es habitual lanzar una instancia directa de `Throwable`.
- En el caso de una excepción verificada, el método debe declararla con `throws` o lanzarla dentro de una sentencia `try` con una cláusula `catch` que la trate.
- Para una excepción no verificada, no se requiere ni `throws` ni una sentencia `try`.
- Una sentencia `throw` puede aparecer en cualquier lugar del cuerpo de un método, incluso dentro de una cláusula `catch` o un bloque `finally`.

En este ejemplo creamos una clase que extiende `Exception`, por lo que se trata de una excepción verificada. Cuando se necesita una excepción no verificada, podemos extender `RuntimeException`. También conviene proporcionar los constructores de uso más frecuente si es necesario ampliar o modificar el comportamiento de la superclase de la excepción.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
