---
layout: post
title: "Criando e lançando exceções em Java"
date: 2026-12-02
lang: pt-BR
translation_id: criando-lancando-excecoes-java
permalink: /criando-lancando-excecoes-java/
share_text: >-
  O artigo cria uma exceção de limite de saque e usa throw, throws e catch em uma classe Conta com valores BigDecimal.
---

Na maior parte do tempo, usamos exceções da biblioteca de classes ou criadas por terceiros (desenvolvedores de frameworks, por exemplo). No entanto, em alguns casos, pode ser necessário criarmos e lançarmos nossas próprias exceções nas classes que estamos desenvolvendo.

Considere, nesse contexto, que uma classe `Conta` possua um limite unitário de saque (denotado por um atributo chamado `limiteUnitario`). Poderíamos, por exemplo, criar uma classe de exceção que seria usada sempre que tentássemos sacar valores acima do limite permitido:

```java
public class LimiteUnitarioExcedidoException extends 
             Exception {
   public LimiteUnitarioExcedidoException(String mensagem) {
       super(mensagem);
   }
}
```

Esta classe, então, poderia ser usada para lançar uma exceção ao tentarmos sacar acima do limite. Por exemplo, a seguir temos uma classe chamada `Conta` com dois atributos: um deles representando um `limiteUnitario` de saque (linha 4) e outro representando o `saldo` da conta (linha 5). Temos também um construtor (iniciando na linha 7) e um método `sacar` (iniciando na linha 11). O método `sacar` pode lançar uma exceção do tipo `LimiteUnitarioExcedidoException`. O método `main` (início na linha 19) da classe `Conta` exemplifica a criação de uma conta com saldo de R$ 10.000,00 e limite unitário de saque de R$ 1.000,00. Tenta-se fazer um saque de R$ 1.500,00. No entanto, a exceção é lançada (usando `throw`, linha 14) e a cláusula `catch` correspondente é acionada, mostrando a mensagem `Limite Excedido!`:

```java
import java.math.BigDecimal;

public class Conta {
    private BigDecimal limiteUnitario; 
    private BigDecimal saldo;
    public Conta(BigDecimal saldo, 
                 BigDecimal limiteUnitario){
        this.saldo = saldo;
        this.limiteUnitario = limiteUnitario;
    }
    public void sacar(BigDecimal valor)
            throws LimiteUnitarioExcedidoException {
        if (valor.compareTo(limiteUnitario) > 0)
            throw new LimiteUnitarioExcedidoException 
                    ("Limite excedido: " + valor);
        saldo = saldo.subtract(valor);
    }

    public static void main() { 
        Conta c = new Conta(new BigDecimal(10000), 
                            new BigDecimal(1000));
        try {
            c.sacar(new BigDecimal(1500));
        } catch (LimiteUnitarioExcedidoException e) {
            IO.println("Limite Excedido!");
        }
    }
}
```

A sintaxe para o lançamento de uma exceção é composta da palavra reservada `throw` seguida de um objeto de exceção (algum objeto `Throwable`):

```java
throw objetoExcecao;    
```

Para isso:

- O objeto lançado deve ser uma instância de `Throwable` ou de uma classe que a estenda (embora não seja usual lançar exceções que são instâncias diretas de `Throwable`).
- No caso de exceções verificadas, o método precisa ou ser declarado com `throws` ou o lançamento da exceção deve ocorrer dentro de uma sentença `try` que contenha cláusula `catch` que a trate.
- Para exceções não verificadas não há obrigatoriedade de `throws` ou de sentença `try`.
- A sentença `throw` pode estar em qualquer local dentro do corpo de um método, inclusive dentro de cláusulas `catch` ou blocos `finally`.

Note que, neste caso, criamos uma classe que estende `Exception`. Isso significa que é uma exceção verificada. Quando precisarmos de uma exceção não verificada, podemos estender `RuntimeException`. É interessante também fornecer os construtores mais usados para a exceção, caso precisem estender ou modificar o comportamento da superclasse de exceção.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
