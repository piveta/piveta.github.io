---
layout: post
title: "Coleções, iteradores e listas"
date: 2026-11-09
lang: pt-BR
translation_id: colecoes-iteradores-listas
permalink: /colecoes-iteradores-listas/
share_text: >-
  Iterable, Iterator, Collection, SequencedCollection e List organizam percursos e listas em Java.
---

# Coleções, iteradores e listas

Em Java, existem algumas interfaces que servem de base para as demais. Nesta seção, descrevemos algumas delas, a saber: `Iterable`, `Iterator`, `Collection` e `SequencedCollection`.

A interface `Iterable`, descrita a seguir, é a base de todas as estruturas que podem ser percorridas em um laço *for-each*, e define um único método `iterator`, que retorna um objeto do tipo `Iterator`, usado para acessar sequencialmente os elementos. Já `Iterator` permite percorrer os elementos de forma segura, com métodos como `hasNext` e `next`, e também remover elementos durante a iteração usando `remove`.

A interface `Collection` estende `Iterable` e é a raiz da hierarquia de coleções, fornecendo operações básicas como adição, remoção, obtenção do tamanho de uma coleção, verificar se um elemento está contido na coleção e conversões para *arrays*, servindo como base para interfaces mais específicas como `List`, `Set` e `Queue`. Além disso, introduzida no Java 21, a interface `SequencedCollection` estende `Collection` e representa coleções com ordem definida, oferecendo métodos adicionais como `getFirst`, `getLast` e `reversed` e iteração consistente com a ordem de inserção, sendo estendida e implementada por diversas outras interfaces. A seguir, examinamos a interface `Collection` e mostra como a interface `SequencedCollection` é usada no framework de coleções.

Além dessas interfaces base, temos ainda outra interface relacionada que é usada para representar listas: a interface `List`. Ela é amplamente usada na linguagem e permite ao programador acessar os elementos de uma lista através de seu índice. Existem diferentes implementações de tal interface, visando casos de uso distintos. Esta seção descreve o funcionamento esperado das classes que implementam esta interface.

## Iterable (e Iterator)

Objetos cujas classes implementam `Iterable`[^1] (Iterável) (ou uma de suas descendentes) podem ser usados no contexto de laços *for each* (além de vetores e matrizes, que também são permitidos). Os objetos iteráveis recebem um parâmetro de tipo (`T`), conforme mostrado na declaração da interface a seguir (corpo dos métodos `default` omitidos (substituídos por …)):


```java
public interface Iterable<T> {
    Iterator<T> iterator();
    default void forEach(Consumer<? super T> action) {...}
    default Spliterator<T> spliterator(){...}
}
```


Um objeto iterável pode ser percorrido através da obtenção de um iterador para ele. Para isso, pode ser chamado o método `iterator`, que retorna um iterador (`Iterator`[^2]). Além disso, podemos usar o método `forEach` para realizar operações em cada um dos elementos iteráveis. E, por fim, ainda há um método chamado `spliterator`, que obtém um objeto da interface `Spliterator`, um iterador voltado para o percurso e processamento paralelo de elementos de uma fonte (normalmente uma coleção), que não será discutido aqui.

Um iterador permite que uma coleção seja percorrida um elemento por vez sem expor sua estrutura interna. Em Java, iteradores implementam a interface `Iterator`, e permitem a execução de alguns métodos, dos quais os principais são: `hasNext`, `next` e `remove`. Além disso, um iterador recebe um parâmetro de tipo, conforme a definição da interface (as implementações dos métodos `default` foram omitidas, assim como dos exemplos subsequentes):


```java
public interface Iterator<E>{
    boolean hasNext();
    E next();
    default void remove() {...}
    default void forEachRemaining(Consumer<? super E> action) {...}
}
```


O exemplo a seguir mostra o uso de um iterador para percorrer uma lista de nomes:


```java
void main(){
    var nomes = new ArrayList<String>();
    nomes.add("Jorge");
    nomes.add("Maria");
    nomes.add("Pedro");
    nomes.add("Paulo");

    var iterador = nomes.iterator();
    while (iterador.hasNext()) {
        var nome = iterador.next();
        if (nome.startsWith("P"))
            iterador.remove();
    }
}
```


Primeiro, é criada uma lista de nomes contendo quatro elementos. Então, é chamado o método `iterator` através do objeto que representa a lista (`nomes`). Com isso, temos um `iterador` (do tipo `Iterator<String>` - neste caso, o tipo é inferido através do uso de `var`).

A partir do iterador, podemos usar o método `next` para passarmos de um elemento para o outro da lista, o método `remove` para remover da lista os nomes que iniciam com a letra `P`, e o método `hasNext` para determinar se já chegamos ao final da lista (e podemos encerrar o percurso).

Em resumo, os iteradores normalmente são usados quando precisamos remover objetos de uma coleção durante uma iteração; estamos trabalhando com APIs legadas que fornecem iteradores; precisamos de um controle explícito ou fino no percurso da coleção; ou quando estamos em um ambiente de múltiplas *threads* e precisamos evitar exceções de modificações concorrentes em uma coleção.

Em versões mais recentes da linguagem, podemos usar o método `removeIf` juntamente com uma expressão lambda ao invés do `while` com `if`. Neste livro, não discutiremos expressões lambda em detalhes, apenas as usaremos quando conveniente ou necessário. A seguir, temos o exemplo anterior adaptado para usar `removeIf` em conjunto com uma expressão lambda que define o predicado da remoção (nomes que começam com a letra `P̈̈`).


```java
void main(){
    var nomes = new ArrayList<String>();
    nomes.add("Jorge");
    nomes.add("Maria");
    nomes.add("Pedro");
    nomes.add("Paulo");
    nomes.removeIf(nome -> nome.startsWith("P"));
}
```


## Collection (e SequencedCollection)

A interface `Collection`[^3] é considerada a raiz da hierarquia de coleções em Java (embora ela ainda estenda a interface `Iterable`) e representa um grupo de objetos, denominados de elementos da coleção. Tal interface comumente não tem classes concretas que a implementam diretamente. Normalmente, desejamos instâncias de classes que implementam uma de suas subinterfaces, tais como `List` e `Set`. No entanto, `Collection` é comumente usada em declarações de variáveis, parâmetros e retornos de métodos e atributos de classes quando deseja-se prover o máximo de generalidade em se tratando de uma coleção.

`Collection` possui um parâmetro de tipo `E` que determina o tipo dos elementos que podem ser armazenados e manipulados na coleção. Isso permite um polimorfismo paramétrico, no qual as classes que implementam tal interface terão suas características e/ou funcionalidades modificadas de acordo com o parâmetro de tipo fornecido. Note, no entanto, que não é possível criar instâncias diretas de `Collection`, dado que interfaces não são instanciáveis. Deve ser criado, portanto, um objeto de uma das classes concretas que implementam tal interface.

Por exemplo, poderíamos inicializar uma lista de inteiros usando uma das classes que implementam a interface `Collection`, tais como `ArrayList` ou `LinkedList`, que representam listas implementadas como vetores ou listas (duplamente) encadeadas, respectivamente. No exemplo a seguir, é declarada uma variável `lista`, do tipo `Collection<Integer>`, é criado um objeto da classe `ArrayList` (o parâmetro de tipo é inferido), e são adicionados três inteiros à coleção ($`10`$, $`20`$ e $`30`$) usando o método `add`, que adiciona um elemento a uma coleção. E poderíamos percorrer essa coleção, por exemplo, usando um *for each*, mostrando cada elemento da coleção:


```java
void main(){
    Collection<Integer> lista = new ArrayList<>();
    lista.add(10);
    lista.add(20);
    lista.add(30);
    for (Integer i: lista)
        IO.println(i);
}
```


A saída seria:


```java
10
20
30
```


Dentre as principais descendentes de `Collection` estão: `Set`, `List`, `Queue` e `Deque`. A interface `Set` é usada para especificar um conjunto, que é uma coleção que não contém elementos repetidos. Já a interface `List` é usada para representar sequências de elementos ordenados e que podem ser acessados através de um índice inteiro. Uma fila em Java (`Queue`) tipicamente obedece a uma política FIFO (*First In, First Out*) de ordenação. Ou seja, os elementos são inseridos ao final da fila e removidos de seu início (salvo raras exceções, como no caso das filas de prioridade). Para representar filas duplas (deques), é usada a interface `Deque`, que permite a manipulação de elementos em ambas as extremidades de uma fila, permitindo políticas FIFO ou LIFO (*Last In, First Out*, onde o último elemento inserido é o primeiro a ser removido).

Já a interface `SequencedCollection`[^4] é uma coleção cujos elementos mantêm sua ordem de encontro[^5] durante o processamento da coleção. Embora algumas interfaces de coleções já tivessem esse conceito implementado, tais como `List` e `Deque`, não existia uma interface em comum entre elas, por exemplo, que mantivesse essa ordem.

Usar `Collection`, por exemplo, para um parâmetro ou variável, poderia fazer com que a ordem de encontro fosse perdida. E usar `List` poderia ser muito específico, excluindo descendentes de `Set` que mantêm a ordem, por exemplo. Além disso, a forma para a obtenção do primeiro e do último elemento de uma coleção contendo uma ordem varia de interface para interface, bem como os mecanismos para percorrê-la na ordem reversa, tornando a API inconsistente muitas vezes.

Desta forma, a interface `SequencedCollection` foi adicionada na versão $`21`$ da linguagem, visando suprir essas necessidades existentes em versões anteriores. São descendentes diretas de `SequencedCollection` as interfaces `Deque`, `List` e `SequencedSet`.

Ela fornece métodos para adicionar e remover no início da coleção (`addFirst` e `removeFirst`), bem como obter o primeiro elemento da coleção (`getFirst`). De maneira análoga, temos os métodos `addLast`, `removeLast` e `getLast` para realizar essas operações no final da coleção.

A seguir, temos um exemplo de uso de uma coleção sequencial:


```java
void main(){
    SequencedCollection<String> planetas = 
        new LinkedList<>();
    planetas.add("Terra"); 
    planetas.add("Marte");
    planetas.addFirst("Mercúrio");
    planetas.addLast("Júpiter");
    IO.println("Primeiro planeta: " + planetas.getFirst());
    IO.println("Último planeta: " + planetas.getLast());
    IO.println("Ordem direta:");
    for (var planeta : planetas)
        IO.println(planeta);
    IO.println("Ordem inversa:");
    for (var planeta : planetas.reversed())
        IO.println(planeta);
}
```


Neste exemplo, usamos uso da interface `SequencedCollection`. O foco está na manipulação de uma lista de nomes de planetas, preservando a ordem de inserção e utilizando operações específicas oferecidas pela interface. A coleção é declarada como `SequencedCollection<String>`, e a implementação concreta utilizada é uma lista encadeada (`LinkedList`) , que agora implementa a interface `SequencedCollection`.

A sequência de operações começa com a adição de alguns planetas à coleção (trechos seguintes). Os planetas `Terra` e `Marte` são adicionados de forma convencional, indo diretamente para o fim da lista. Em seguida, o planeta `Mercúrio` é inserido no início da sequência por meio do método `addFirst` , e `Júpiter` é adicionado ao final usando `addLast` . Ao final dessas operações, a ordem dos elementos na coleção reflete a sequência de inserção: `Mercúrio`, `Terra`, `Marte` e `Júpiter`.

Podemos então acessar diretamente o primeiro e o último elementos da lista com os métodos `getFirst` e `getLast` (trechos seguintes, respectivamente), o que não é possível com uma coleção (`Collection`) tradicional. A seguir, percorremos a coleção de duas formas: na ordem direta (do primeiro ao último elemento) e na ordem inversa, utilizando o método `reversed` , que retorna uma visão reversa da mesma coleção.

A saída da execução do programa seria a seguinte:


```java
Primeiro planeta: Mercúrio
Último planeta: Júpiter
Ordem direta:
Mercúrio
Terra
Marte
Júpiter
Ordem inversa:
Júpiter
Marte
Terra
Mercúrio
```


## Listas

Listas em Java são derivadas da interface `List`[^6] e fornecem coleções ordenadas, nas quais o usuário pode escolher onde os elementos serão inseridos, removidos ou obter elementos a partir de um índice inteiro (a posição do elemento na lista), bem como realizar buscas. É permitida a ocorrência de elementos duplicados, diferentemente dos conjuntos. É possível também a inserção de elementos nulos nas listas (`null`) - ou evitá-los (dependendo da implementação da interface).

O tipo `List` possui um parâmetro de tipo `E`, que representa o tipo dos elementos manipulados pela lista em questão. A interface fornece quatro métodos para acesso através de índices: `get`, `set`, `add` e `remove`, que são iniciados em zero, como os *arrays*. Pode-se também iterar em uma lista através de um iterador específico de listas, denominado `ListIterator`, o qual permite a inserção e substituição de elementos, bem como acesso bidirecional aos elementos da lista. É possível também buscar por elementos através dos métodos `indexOf` e `lastIndexOf`.

O exemplo a seguir mostra uma lista de alunos  chamada `alunos`. Usamos a classe `ArrayList` para criar um objeto compatível com `List` (dado que `ArrayList` implementa `List`, pois herda da classe `AbstractList` que implementa `List`[^7]). O parâmetro de tipo de `ArrayList` é omitido, pois é inferido pelo compilador[^8].

A seguir, são feitas diversas operações, detalhadas após o código.


```java
void main() {
    // Criando a lista original
    List<Aluno> alunos = new ArrayList<>(); 
    alunos.add(new Aluno("Alex", 1));       
    alunos.add(new Aluno("Bianca", 2));
    alunos.add(new Aluno("Juliana", 3));    
    imprimir("Lista original", alunos);     

    // Adicionando um aluno na posição 1
    alunos.add(1, new Aluno("Carla", 4));   
    imprimir("Lista após adição", alunos);

    // Obtendo o aluno na posição 1
    IO.println("\nAluno na posição 1: " + alunos.get(1)); 

    // Substituindo o aluno da posição 2
    IO.println("\nAlterando o aluno da posição 2:");
    Aluno anterior = alunos.set(2, new Aluno("Daniel", 5));
    IO.println("\tAnterior: " + anterior);       
    IO.println("\tAtual: " + alunos.get(2));
    imprimir("Lista após alteração", alunos); 

    // Removendo o aluno da posição 0
    IO.println("\nAluno removido: " + alunos.remove(0)); 
    imprimir("Lista final", alunos);

}
```


Inicialmente, em seguida, são adicionados três alunos através de chamadas ao método `add`, que recebe um aluno como parâmetro e retorna um valor booleano caso a lista seja alterada com essa adição (normalmente, o retorno é ignorado). No código, é impressa a lista original:


```java
Lista original:
--------------------
Alex (matricula: 1)
Bianca (matricula: 2)
Juliana (matricula: 3)
```


A seguir, no código, é adicionado um novo aluno na posição 1, usando o método sobrecarregado `add` contendo dois parâmetros: o primeiro sendo a posição na qual adicionaremos o elemento, e o segundo, o elemento a ser adicionado. Os elementos subsequentes assumem novas posições na lista. Tal método não retorna nada (`void`). Após, a lista é impressa novamente:


```java
Lista após adição:
--------------------
Alex (matricula: 1)
Carla (matricula: 4)
Bianca (matricula: 2)
Juliana (matricula: 3)
```


O próximo passo do exemplo é ilustrar o uso do método `get`, que recebe uma posição da lista como parâmetro e retorna o objeto contido na posição. Desta forma, no código, é obtido o aluno na posição 1 (e tal aluno é mostrado na tela).


```java
Aluno na posição 1: Carla (matricula:4)
```


Na sequência, no código, alteramos um aluno através do método `set`, que recebe a posição que receberá o novo elemento como primeiro parâmetro, e o novo elemento como segundo parâmetro. Além disso, o método retorna o elemento que estava anteriormente na posição. Em seguida são mostrados os dados do aluno anterior, do aluno atual, e da listagem atual dos alunos, como segue:


```java
Alterando o aluno da posição 2:
	Anterior: Bianca (matricula: 2)
	Atual: Daniel (matricula: 5)

Lista após alteração:
--------------------
Alex (matricula: 1)
Carla (matricula: 4)
Daniel (matricula: 5)
Juliana (matricula: 3)
```


Por fim, no código, é removido o aluno da posição 0 através de uma chamada ao método `remove`, que recebe a posição do elemento a ser removido como parâmetro e retorna o elemento removido (que é mostrado na tela). Por fim, é impressa a listagem final de alunos.


```java
Aluno removido: Alex (matricula:1)

Lista final:
--------------------
Carla (matricula: 4)
Daniel (matricula: 5)
Juliana (matricula: 3)
```


A saída completa da execução do programa de exemplo de uso de listas seria:


```java
Lista original:
--------------------
Alex (matricula: 1)
Bianca (matricula: 2)
Juliana (matricula: 3)

Lista após adição:
--------------------
Alex (matricula: 1)
Carla (matricula: 4)
Bianca (matricula: 2)
Juliana (matricula: 3)

Aluno na posição 1: Carla (matricula: 4)

Alterando o aluno da posição 2:
	Anterior: Bianca (matricula: 2)
	Atual: Daniel (matricula: 5)

Lista após alteração:
--------------------
Alex (matricula: 1)
Carla (matricula: 4)
Daniel (matricula: 5)
Juliana (matricula: 3)

Aluno removido: Alex (matricula: 1)

Lista final:
--------------------
Carla (matricula: 4)
Daniel (matricula: 5)
Juliana (matricula: 3)
```


Para a impressão, usamos o método estático auxiliar `imprimir`, implementado como segue (note que usamos uma referência ao método `println` como parâmetro para o método `forEach`, uma alternativa ao uso do *for each* convencional):


```java
public static void imprimir(String msg, Iterable<?> it){
    IO.println("\n"+msg+":\n"+"-".repeat(20));
    it.forEach(IO::println);
}
```


E uma classe auxiliar `Aluno`, contendo os campos `matricula` e `nome`, bem como um construtor com esses dois parâmetros e um método `toString` para mostrar os dados dos alunos, como segue:


```java
public class Aluno {
    private final Integer matricula;
    private final String nome;
    public Aluno(String nome, int matricula) {
        this.matricula = matricula;
        this.nome = nome;
    }
    @Override
    public String toString() {
        return nome + " (matricula: " + matricula + ")";
    }
}
```


Além disso, são fornecidos diversos métodos fábrica estáticos (`List.of` e `List.copyOf`) para a criação de listas imutáveis (cujos elementos não podem inseridos, substituídos ou removidos). A interface `List` implementa também diversos métodos de `SequencedCollection`, incluindo: `addFirst`, `addLast`, `getFirst`, `getLast`, `removeFirst`, `removeLast` e `reversed`.

`List` fornece também uma implementação padrão para a ordenação de seus elementos baseada em um algoritmo *mergesort* iterativo. A implementação, segundo a documentação da linguagem, é baseada no algoritmo de ordenação de listas de Tim Peters (chamado *TimSort*[^9]), com otimizações[^10].

Note, no entanto, que as classes que implementam a interface podem sobrescrever esta implementação. A classe `ArrayList`, por exemplo, sobrescreve, chamando o algoritmo de ordenação de *arrays* diretamente, sem conversões. A classe `LinkedList`, por exemplo, que implementa a interface `List` e representa uma lista encadeada, não sobrescreve `sort`.

[^1]: Para a documentação da interface `Iterable`:\
    <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterable.html>

[^2]: Para a documentação da interface `Iterator`:\
    <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html>

[^3]: Para a documentação da interface `Collection`:\
    <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html>

[^4]: Para a documentação da interface `SequencedCollection`:\
    <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/SequencedCollection.html>

[^5]: Do inglês: *encounter order*.

[^6]: Para a documentação da interface `List`:\
    <https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html>

[^7]: Na verdade, no código fonte da versão 25, `ArrayList` também implementa `List` diretamente (através da palavra reservada `implements`), de forma redundante (mas sem efeitos práticos - apenas para ênfase).

[^8]: No código, caso usássemos `var` ao invés de `List<Aluno>` teríamos de informar o tipo no construtor de `ArrayList`, no caso `var alunos = new ArrayList<Aluno>();`

[^9]: <http://svn.python.org/projects/python/trunk/Objects/listsort.txt>

[^10]: O algoritmo usa técnicas de otimização descritas no artigo *Optimistic Sorting and Information Theoretic Complexity*. Disponível em: <https://dl.acm.org/doi/10.5555/313559.313859>

## Referências cruzadas

- [Interfaces e o framework de coleções](/interfaces-framework-colecoes/)
- [Filas e deques](/filas-deques-java/)
- [Conjuntos](/conjuntos-java/)
- [Links](/links-colecoes-java/)
- [Exercícios](/exercicios-colecoes-java/)
- [Mapas](/mapas-em-java/)

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
