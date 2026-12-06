---
layout: post
title: "Filas e deques"
date: 2026-11-09
lang: pt-BR
translation_id: filas-deques-java
permalink: /filas-deques-java/
share_text: >-
  Queue e Deque modelam operações de fila e acesso às duas extremidades.
---

# Filas e deques

Em Java, filas e deques são representados pelas interfaces `Queue` e `Deque`, que fazem parte do framework de coleções. Elas são utilizadas para representar estruturas de dados baseadas em filas, com diferentes comportamentos de inserção e remoção de elementos. Ambas estendem a interface `Collection` e são projetadas para situações nas quais a ordem de processamento é importante. As filas baseadas em `Queue` seguem um modelo no qual os elementos são inseridos em seu final (*tail*) e retirados de seu início (*head*), de acordo com a política de ordenação da fila. Já os deques (*double-ended queues*) são instâncias de classes que implementam a interface `Deque` e permitem inserção e remoção de elementos em ambas as extremidades da fila, oferecendo maior flexibilidade de uso.

Esta seção descreve as principais características da interface `Queue` e suas descendentes, bem como exemplos de código. Em seguida, a parte seguinte mostra como os deques são implementados e descreve as principais classes que os implementam.

## Queue

As filas em Java são definidas pela interface `Queue`[^1], que representa uma coleção de elementos organizada para processamento ordenado, onde os elementos são adicionados e removidos segundo uma ordem lógica definida pela implementação. A interface `Queue` define a semântica dos métodos, mas não impõe a política de ordenação. Essa ordem pode ser baseada em:

- Ordem de inserção (FIFO — *First-In, First-Out*);

- Critério de prioridade;

- Tempo de espera ou atraso programado.

De qualquer forma, independentemente disso, os elementos em uma fila são inseridos ao final da fila (*tail*) e removidos do início (*head*) da fila.

A seguir, mostramos a implementação da interface em Java e discutimos alguns de seus métodos. Note que, neste caso, todos os métodos são abstratos. Eles são implementados ou por subinterfaces de `Queue` ou por classes que a implementam:


```java
public interface Queue<E> extends Collection<E>{
    boolean add(E e);
    boolean offer(E e);
    E remove();
    E poll();
    E element();
    E peek();
}
```


Os métodos `add`, `remove` e `element` lançam exceções em caso de erro. Já os métodos `offer`, `poll` e `peek` retornam `false` ou `null` ao invés de lançar exceções. Isso permite maior controle do fluxo de execução, especialmente em ambientes com filas limitadas ou concorrentes. A tabela abaixo resume o uso de tais métodos.

|          | **Lança exceção** | **Retorna valor** |
|:--------:|:-----------------:|:-----------------:|
| Inserção |    `add(E e)`     |   `offer(E e)`    |
| Remoção  |    `remove()`     |     `poll()`      |
| Obtenção |    `element()`    |     `peek()`      |

Tabela de métodos de `Queue`, conforme documentação da interface.

A seguir, temos um exemplo de uma fila (chamada `fila`), implementada como uma lista encadeada. No exemplo, no código, temos a declaração da fila, como sendo do tipo `Queue<String>` (uma fila de objetos da classe `String`), e sua inicialização, com uma instância da classe `LinkedList`. A seguir, em seguida, inserimos três elementos ao final da fila (usando o método `offer`). Como as filas baseadas em listas encadeadas seguem uma política de ordenação FIFO, a fila está ordenada como: `Ana`, `Carlos` e `Pedro`. A seguir, obtemos o primeiro da fila  através do método `peek`: `Ana`. Então, percorremos a fila, removendo seus elementos através do método `poll` (trechos seguintes).


```java
Queue<String> fila = new LinkedList<>();   
fila.offer("Ana"); 
fila.offer("Carlos"); 
fila.offer("Pedro"); 
IO.println("Primeiro da fila: " + fila.peek()); 

while (!fila.isEmpty()) 
    IO.println("Em atendimento: " + fila.poll());  
```


A saída da execução deste programa seria:


```java
Primeiro da fila: Ana
Em atendimento: Ana
Em atendimento: Carlos
Em atendimento: Pedro
```


## Deque

Deques (*Double-ended queues*) são estruturas de dados que permitem inserção ou remoção em ambas as extremidades (início e fim). Os deques são estruturas flexíveis, que podem ser usadas tanto como filas quanto como pilhas. Em Java, os deques são representados pela interface `Deque`[^2], suas subinterfaces, e as classes que a implementam. A figura abaixo mostra a hierarquia das principais interfaces relacionadas à `Deque`, incluindo suas superinterfaces `SequencedCollection` e `Queue`, bem como sua subinterface `BlockingDeque`.

<figure data-latex-placement="!htb">
<embed src="deque.pdf" style="width:55.0%" />
<figcaption>Interface <code>Deque</code> e suas superinterfaces <code>SequencedCollection</code> e <code>Queue</code>.</figcaption>
</figure>

Dado que a interface `Deque` estende a interface `SequencedCollection`, ela já possui métodos que lançam exceções quando as operações de inserção, obtenção e remoção de elementos (em qualquer uma das extremidades) falham. São eles: `addFirst`, `getFirst` e `removeFirst` para realizar as operações no início (*head*), e `addLast`, `getLast` e `removeLast` para operações no final (*tail*).

São fornecidos, adicionalmente, métodos abstratos para realizar tais operações retornando um valor especial (`null` ou `false`, dependendo da operação). São eles: `offerFirst`, `peekFirst` e `pollFirst` para inserção, obtenção e remoção no início, respectivamente, e os métodos análogos para operações no final: `offerLast`, `peekLast` e `pollLast`.

Além disso, são fornecidos métodos para a remoção em outros locais, além das extremidades, usando os métodos `removeFirstOccurrence` e `removeLastOccurrence`, que, respectivamente, removem a primeira e a última ocorrência de um objeto e também métodos de pilha como `push` (para adicionar elementos no início) e `pop` para remover e retornar o primeiro elemento.

Por fim, temos os métodos para percurso em ordem inversa: `descendingIterator` (mais antigo) retorna um iterador para percurso em ordem inversa do deque, e `reversed` (herdado de `SequencedCollection`, interface definida no Java 21) retorna uma visualização em ordem inversa do deque. O método `reversed` possui uma implementação `default` fornecida.

A seguir temos uma definição parcial da interface, mostrando os métodos discutidos:


```java
public interface Deque<E> extends Queue<E>, SequencedCollection<E> {
    // Retornam false se o elemento não for inserido
    boolean offerFirst(E e); 
    boolean offerLast(E e);
    // Métodos poll e peek retornam null se deque vazio
    E pollFirst(); 
    E pollLast();
    E peekFirst();
    E peekLast();
    boolean removeFirstOccurrence(Object o);
    boolean removeLastOccurrence(Object o);
    // Métodos de pilha
    void push(E e);
    E pop();
    // Ordem inversa
    Iterator<E> descendingIterator();
    default Deque<E> reversed() {
        return ReverseOrderDequeView.of(this);
    }
}
```


A implementação de `Deque` mais usada é `ArrayDeque`. A seguir, temos um exemplo mostrando algumas operações em um deque:


```java
void main() {
    Deque<String> d = new ArrayDeque<>();  
    d.addFirst("Primeiro");                
    d.addLast("Meio");                     
    d.addLast("Último"); 
    IO.println("\nElementos:"); 
    d.forEach(IO::println); 
    IO.println("\nRemovendo: "+ d.removeFirst()); 
    IO.println("Removendo: "+ d.removeLast()); 
    IO.println("\nElementos:");   
    d.forEach(IO::println);  
}
```


No código declaramos uma variável do tipo `Deque<String>` e a inicializamos com um objeto da classe `ArrayDeque`. A seguir, no código, adicionamos um elemento no início do deque. Na sequência, em seguida, adicionamos dois elementos no final do deque. Então, mostramos os elementos do deque (trechos seguintes), removemos dois elementos (um do início e outro do fim - trechos seguintes) e mostramos novamente os elementos do deque (trechos seguintes). A saída esperada da execução deste trecho de código é a seguinte:


```java
Elementos:
Primeiro
Meio
Último

Removendo: Primeiro
Removendo: Último

Elementos:
Meio
```


Podemos também usar a interface `Deque` como uma pilha. No exemplo a seguir, temos um método estático, chamado `balanceada`, que recebe uma expressão (na forma de uma `String`) e retorna um valor booleano que informa se os parênteses da expressão estão balanceados (há um número igual de parênteses de abertura e de fechamento e a ordem em que eles aparecem está correta).


```java
public static boolean balanceada(String expressao) {
    Deque<Character> pilha = new ArrayDeque<>(); 
    for (char c : expressao.toCharArray()) 
        if (c == '(')
            pilha.push(c); 
        else if (c == ')') {
            if (pilha.isEmpty())
                return false; 
            pilha.pop(); 
        }	
    return pilha.isEmpty(); 
}

void main() { 
    var a = "((a + (b)) * c)";
    var b = "((a - b)";
    IO.println("Expressão: " + a + "\nBalanceada: " 
        + (balanceada(a) ? "Sim" : "Não"));
    IO.println("\nExpressão: " + b + "\nBalanceada: " 
        + (balanceada(b) ? "Sim" : "Não"));
}
```


No código é declarada uma variável, chamada `pilha`, que é um `Deque<Character>`, inicializado com um objeto da classe `ArrayDeque`. Ela é usada para percorrer os caracteres da expressão, empilhando os parênteses de abertura e desempilhando os parênteses de fechamento. Caso ao final do processo a pilha esteja vazia, a expressão está balanceada (em relação aos parênteses).

No código temos um método `main` que exemplifica o uso do método `balanceada` com duas expressões (chamadas `a` e `b`). A saída esperada da execução deste método é mostrada a seguir:

    Expressão: ((a + (b)) * c)
    Balanceada: Sim

    Expressão: ((a - b)
    Balanceada: Não   

[^1]: <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Queue.html>

[^2]: Para a documentação da interface `Deque`:\
    <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html>

## Referências cruzadas

- [Interfaces e o framework de coleções](/interfaces-framework-colecoes/)
- [Coleções, iteradores e listas](/colecoes-iteradores-listas/)
- [Conjuntos](/conjuntos-java/)
- [Links](/links-colecoes-java/)
- [Exercícios](/exercicios-colecoes-java/)
- [Mapas](/mapas-em-java/)

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
