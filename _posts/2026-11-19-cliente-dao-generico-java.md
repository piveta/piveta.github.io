---
layout: post
title: "O cliente continua igual após a herança no DAO"
date: 2026-11-19
lang: pt-BR
translation_id: cliente-dao-generico-java
permalink: /cliente-dao-generico-java/
share_text: >-
  DBExemplo continua usando AlunoDAO quando a implementação passa a herdar de AbstractDAO<Aluno>.
---

<!-- DAO_CONTEXT_START -->
**Contexto:** Compare o [cliente da primeira versão](/cliente-aluno-dao-java/) com o [AlunoDAO que herda de AbstractDAO](/aluno-dao-heranca-java/).
<!-- DAO_CONTEXT_END -->

O livro apresenta duas implementações de `AlunoDAO`: uma concentra toda a lógica JDBC em uma classe; a outra herda a infraestrutura comum de `AbstractDAO<Aluno>`. Para o cliente, os métodos disponíveis permanecem `buscarTodos`, `excluir`, `inserir` e `alterar`. Por isso, a classe `DBExemplo` não precisa mudar quando a implementação interna do DAO é reorganizada.

Esta é a listagem do cliente reapresentada no livro para a versão com herança:

```java
public class DBExemplo {
    public static void main(String[] args) {
        var dao = new AlunoDAO();
        println("Apagando todos os alunos...");
        for (var aluno : dao.buscarTodos())
            dao.excluir(aluno);
        println("Inserindo alunos...");
        dao.inserir(new Aluno(1, "Maria"));
        dao.inserir(new Aluno(2, "Pedro"));
        dao.inserir(new Aluno(3, "João"));
        listar("Listando os alunos...", dao.buscarTodos());
        println("Alterando um aluno...");
        dao.alterar(new Aluno(1, "Maria da Silva"));
        listar("Listando os alunos...", dao.buscarTodos());
    }
    // Método auxiliar - listar
    private static void listar(String s, Iterable<?> i) {
        println(s);
        i.forEach(IO::println);
    }
}
```

Como na versão inicial, o código exclui os alunos já cadastrados, insere Maria, Pedro e João, lista os registros, altera o nome da aluna de matrícula 1 e lista novamente. A variável `dao` tem seu tipo inferido a partir de `new AlunoDAO()`; o cliente não precisa saber que essa classe agora estende `AbstractDAO<Aluno>`.

A listagem do livro omite nesta reapresentação a importação estática de `println`, usada na primeira apresentação do cliente: `import static java.lang.IO.println;`. Os métodos e chamadas mostrados acima permanecem os do livro; `IO::println` é usado pelo método auxiliar `listar`.

Essa estabilidade do cliente é o efeito prático da separação de responsabilidades. Podemos reorganizar o código de acesso a dados para melhorar seu reuso sem espalhar detalhes de conexão, SQL ou herança pela camada que o utiliza.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [Usando AlunoDAO na classe DBExemplo](/cliente-aluno-dao-java/) — cliente da implementação inicial.
- [AlunoDAO herdando de AbstractDAO<Aluno>](/aluno-dao-heranca-java/) — DAO após a herança.
- [Exercícios sobre DAO, herança e acesso a dados](/exercicios-dao-java/) — propostas de prática.

Em outro idioma: [Versão em inglês](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
