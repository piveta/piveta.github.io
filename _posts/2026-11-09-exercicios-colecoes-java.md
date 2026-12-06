---
layout: post
title: "Exercícios"
date: 2026-11-09
lang: pt-BR
translation_id: exercicios-colecoes-java
permalink: /exercicios-colecoes-java/
share_text: >-
  Exercícios do capítulo sobre interfaces e a API de coleções de Java.
---

[Ver as respostas comentadas]({{ '/respostas-exercicios-colecoes-java/' | relative_url }}).

# Exercícios

- Considere a seguinte coleção:


```java
var l = new ArrayList<String>();
l.add("Curitiba");
l.add("Santa Maria");
l.add("Florianópolis");
l.add("Manaus");
l.add("São Paulo");
l.add("Brasília");
```


Itere sobre esta coleção utilizando um iterador. Remova todas as cidades cujos nomes contêm um número ímpar de caracteres.

- Crie um programa que leia uma lista de alunos (dados: matrícula, nome) e uma lista de quatro notas (N1, N2, N3 e N4) para cada um deles. Calcule a média aritmética entre as notas e mostre quais alunos foram aprovados (considerando uma nota $`7`$ ou superior para a aprovação em uma disciplina).

- Utilize um `TreeSet` para armazenar os seguintes valores: 20, 10, 30, 40, 50. Use os métodos `lower`, `higher`, `floor`, e `ceiling` para consultar os elementos vizinhos ao número 30. Mostre também os elementos em ordem decrescente.

- Crie uma classe `Paciente` com `nome` e `nivelUrgencia` (1 é mais urgente, 5 menos urgente). Adicione alguns pacientes a uma `PriorityQueue` e atenda na ordem de urgência (removendo da fila).

- Crie um programa que use `TreeMap` para armazenar o nome de espécies de árvores e sua altura média em metros. Depois, imprima todas as árvores em ordem alfabética, com seus respectivos valores.

- Crie um programa que armazene os nomes de animais e a quantidade de vezes que eles foram vistos por um biólogo em uma expedição. Depois, imprima a quantidade de vezes que um animal específico foi visto (ex: `Önçä`). Use um objeto da classe `HashMap` para tal.

- Mostre como `CopyOnWriteArrayList` pode ser usada para acesso concorrente e *thread-safe* em Java e compare o uso desta classe com o uso de `Collections.synchronizedList()` como alternativa. Inspecione a implementação dos métodos `add` e `remove` de `CopyOnWriteArrayList` e descreva como eles funcionam.

- Em um campeonato de futebol, existem vários times cadastrados. E cada time possui diversos jogadores inscritos. Crie uma classe que represente um time (dados: nome, cidade, estado, jogadores) e uma classe para representar um jogador (dados: número da camiseta, nome, idade). Escreva um programa que permita ao usuário cadastrar times, cadastrar jogadores, e associar jogadores a times (ambos cadastrados previamente). Utilize um `Map` para armazenar todos os times e outro para armazenar todos os jogadores. Use uma lista para armazenar os jogadores de um determinado time.

## Referências cruzadas

- [Interfaces e o framework de coleções](/interfaces-framework-colecoes/)
- [Coleções, iteradores e listas](/colecoes-iteradores-listas/)
- [Filas e deques](/filas-deques-java/)
- [Conjuntos](/conjuntos-java/)
- [Links](/links-colecoes-java/)
- [Mapas](/mapas-em-java/)

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
