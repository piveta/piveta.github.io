---
layout: post
title: "Interfaces e o framework de coleções"
date: 2026-11-09
lang: pt-BR
translation_id: interfaces-framework-colecoes
permalink: /interfaces-framework-colecoes/
share_text: >-
  Interfaces, contratos e a organização do framework de coleções de Java.
---

# Interfaces e o framework de coleções

Interfaces fornecem um contrato entre uma determinada classe (ou conjunto de classes) e os clientes desta classe. Elas foram propostas de forma a definir, de maneira abstrata, o que um objeto deve ser capaz de fazer. De maneira similar às classes abstratas, as interfaces não podem ser instanciadas. Elas podem ser estendidas por outras interfaces, através de herança (da mesma forma que as classes), e elas podem ser implementadas (realizadas) por classes. As classes que implementam uma interface devem fornecer uma implementação para os métodos declarados na interface. É utilizada a palavra reservada `implements` para implementar uma interface. Em Java, as interfaces possuem herança múltipla, podendo herdar de mais de uma superinterface.

Em suas versões iniciais, antes da versão 8, a linguagem Java permitia apenas a declaração de assinaturas de métodos públicos de instância em uma interface (métodos abstratos), bem como a definição de constantes (quaisquer atributos eram implicitamente `public static final`) e tipos aninhados. Posteriormente, a versão 8 possibilitou a definição de métodos `default` e métodos estáticos, que são os únicos métodos em interfaces que podem conter implementação. Da versão 9 em diante, permite-se também a definição de métodos privados (`private`).

Já o framework de coleções em Java é um conjunto de interfaces, classes e algoritmos que fornece estruturas de dados padronizadas e eficientes para armazenar, organizar e manipular grupos de objetos. Ele inclui interfaces principais como `Collection`, `List`, `Set`, `Queue` e `Map`, que definem o comportamento esperado das coleções, e uma variedade de implementações concretas como `ArrayList`, `HashSet`, `TreeMap` e `LinkedList`, cada uma com características próprias de desempenho e ordenação.

O framework também oferece ferramentas como iteradores para percorrer elementos, e a classe utilitária `Collections` com métodos estáticos que facilitam operações como ordenação, busca, cópia e sincronização. Sua padronização permite que desenvolvedores troquem de implementação sem alterar o restante do código, promovendo a reutilização e facilitando a manutenção.

As interfaces mais comumente usadas no framework de coleções derivam de duas interfaces básicas: `Collection` e `Map`. A figura abaixo mostra as interfaces `Collection` e `Map`, bem como suas descendentes diretas mais conhecidas[^1][^2].

\![Figura do capítulo\](/images/colecoes/interfacesJava.png)

Uma coleção (`Collection`) representa um grupo de elementos, que podem ou não ser ordenados ou duplicados. As especificidades de cada tipo de coleção são determinadas nas interfaces que estendem `Collection`, tais como `Set`, `List`, `Deque` e `Queue` (Conjunto, Lista, Deque e Fila, respectivamente). As interfaces restantes (`Map` (Mapa) e suas descendentes) fornecem mecanismos para operações de visualização de coleções, as quais permitem que objetos dessas interfaces possam ser manipulados como coleções.

[^1]: Para fins de simplificação (visual), as interfaces mostradas nas figuras deste capítulo podem ter o estereótipo `<<interface>>` omitido no diagrama de classes.

[^2]: Algumas ligações redundantes foram omitidas (como, por exemplo, `SortedSet`, que implementa `Set` indiretamente (via `SequencedSet`) e diretamente (omitido no gráfico aqui)).

## Referências cruzadas

- [Coleções, iteradores e listas](/colecoes-iteradores-listas/)
- [Filas e deques](/filas-deques-java/)
- [Conjuntos](/conjuntos-java/)
- [Links](/links-colecoes-java/)
- [Exercícios](/exercicios-colecoes-java/)
- [Mapas](/mapas-em-java/)

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
