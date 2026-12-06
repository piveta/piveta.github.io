---
layout: post
title: "Exercícios de tratamento de exceções em Java"
date: 2026-11-18
lang: pt-BR
translation_id: exercicios-excecoes-java
permalink: /exercicios-excecoes-java/
share_text: >-
  Dez exercícios sobre ArithmeticException, conversão de entrada, FileReader, try com recursos, throws e exceções em operações de banco de dados.
---

[Ver as respostas comentadas]({{ '/respostas-exercicios-excecoes-java/' | relative_url }}).

Os exercícios a seguir abordam captura, propagação e criação de exceções em Java. Cada enunciado pode ser resolvido a partir de sua descrição; quando um exercício depende de outro, isso é indicado explicitamente.

1. Crie um programa que leia dois números inteiros e divida o primeiro pelo segundo. Trate a exceção do tipo `ArithmeticException` que pode ocorrer caso o segundo número seja igual a zero (divisão por zero).

2. Crie uma classe utilitária chamada `Util`, contendo um método estático chamado `lerInteiro(String legenda)`, que mostra a `String` chamada `legenda` na tela e lê uma `String` da entrada padrão. A seguir, converte a `String` lida para um `Integer`. Caso a conversão não seja possível, capture a exceção, mostre uma mensagem de erro, e solicite a leitura de um novo número. Crie uma classe de exemplo que use o método `lerInteiro` da classe `Util`.

3. Crie um novo método estático na classe `Util` do exercício anterior chamado `lerInteiro`:

    ```java
    public class Util{ 
        public static Integer lerInteiro(String legenda, Integer min, Integer max){
            // Forneça o código 
        }
    }
    ```

    Crie uma exceção do tipo `LimiteExtrapoladoException`. Implemente o método como no exercício anterior, adicionando uma verificação de limites inferior e superior. Caso algum dos limites seja extrapolado, lance uma exceção do tipo `LimiteExtrapoladoException`. Crie uma classe de exemplo para ilustrar o uso do método criado e da exceção proposta.

4. Monte um programa que use um `FileReader` para ler um arquivo qualquer (use uma variável do tipo `String` com o nome do arquivo ou leia o nome da entrada padrão) e mostrar seu conteúdo. Capture exceções do tipo `IOException` caso ocorram. Feche o `FileReader` em um bloco `finally`.

5. Altere o exercício anterior para usar um `try` com recursos ao invés de um bloco `finally`.

6. Altere o exercício anterior para que exceções do tipo `IOException` não sejam mais capturadas. Adicione uma cláusula `throws` para tal.

7. Explique o uso da exceção `NullPointerException`: quando ela ocorre, como evitar, como lançar exceções de tal tipo. Pesquise como usar `Optional`, e `@NotNull` para evitar ocorrências de tal exceção.

8. Cada SGBD fornece códigos próprios (e normalmente diferentes) para os diferentes erros e exceções que podem ocorrer durante a execução de suas sentenças. Crie uma classe de acesso a dados (DAO) para uma entidade de sua escolha contendo um método de inserção em um SGBD qualquer. Capture eventuais exceções do tipo `SQLException` quando ocorrer uma violação de chave primária (tentativa de inserção de chave duplicada), mostrando uma mensagem de erro.

9. Estenda o exercício anterior para tratar tal mensagem para o banco de dados de sua escolha e também para os bancos de dados relacionais mais usados atualmente (limite a três bancos distintos). Note que cada banco de dados tem seus próprios códigos de erro. Aproveite para estudar como os frameworks de mapeamento objeto-relacional tratam isso (facilitando a vida do desenvolvedor).

10. Estenda o exercício anterior através da criação de uma exceção chamada `ChaveDuplicadaException`. Ao invés de simplesmente capturar a exceção do tipo `SQLException` e mostrar uma mensagem, capture a exceção original e lance uma exceção do tipo `ChaveDuplicadaException` quando ocorrer uma violação de chave primária. Crie uma classe de exemplo que: instancie o DAO criado, chame o método de inserção e capture a exceção de chave duplicada.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
