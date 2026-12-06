---
layout: post
title: "Usando AlunoDAO na classe DBExemplo"
date: 2026-11-19
lang: pt-BR
translation_id: cliente-aluno-dao-java
permalink: /cliente-aluno-dao-java/
share_text: >-
  DBExemplo usa AlunoDAO para remover registros antigos, inserir três alunos, listar e alterar um nome.
---

<!-- DAO_CONTEXT_START -->
**Contexto:** Este cliente usa a [primeira implementação de AlunoDAO](/aluno-dao-crud-java/).
<!-- DAO_CONTEXT_END -->

No exemplo do livro, a classe `DBExemplo` usa `AlunoDAO` como cliente. O DAO oferece `buscarTodos`, `excluir`, `inserir` e `alterar`, e recebe ou devolve objetos `Aluno`, que guardam matrícula e nome. O cliente não executa SQL diretamente nem abre conexões JDBC.

O código da classe no livro é:

```java
import static java.lang.IO.println;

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

Antes das inserções, `buscarTodos()` retorna os alunos existentes e o laço chama `excluir` para cada um. Isso permite executar o exemplo várias vezes sem repetir as matrículas 1, 2 e 3. Em seguida, três objetos `Aluno` são inseridos, uma lista é mostrada, o nome da aluna de matrícula 1 passa a ser `Maria da Silva`, e a lista é mostrada novamente.

O método auxiliar `listar` recebe uma mensagem e um `Iterable<?>`; percorre os elementos e usa `IO::println` para exibi-los. O código importa estaticamente `println` de `java.lang.IO`.

Se todas as operações forem concluídas, a saída apresentada no livro é:

```text
Apagando todos os alunos...
Inserindo alunos...
Listando os alunos...
1 - Maria
2 - Pedro
3 - João
Alterando um aluno
Listando os alunos...
1 - Maria da Silva
2 - Pedro
3 - João
```

Nesse pequeno exemplo, apresentação e regras de negócio estão na mesma classe. Em um sistema maior, essas responsabilidades poderiam ser separadas. O ponto essencial é que o cliente depende dos métodos do DAO, não da organização interna da persistência.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [Criando AlunoDAO com operações CRUD](/aluno-dao-crud-java/) — implementação inicial do DAO.
- [O cliente continua igual após a herança no DAO](/cliente-dao-generico-java/) — cliente após a refatoração.

Em outro idioma: [Versão em inglês](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
