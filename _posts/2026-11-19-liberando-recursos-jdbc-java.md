---
layout: post
title: "Fechando os recursos JDBC em Java"
date: 2026-12-01
lang: pt-BR
translation_id: liberando-recursos-jdbc-java
permalink: /liberando-recursos-jdbc-java/
share_text: >-
  O exemplo do livro fecha ResultSet, Statement, PreparedStatement e Connection por chamadas explícitas a close.
---

O programa de acesso a dados do livro abre uma conexão (`Connection`), uma sentença comum (`Statement`), uma sentença parametrizada (`PreparedStatement`) e um conjunto de resultados (`ResultSet`). Esses objetos usam recursos do programa e do banco e devem ser liberados quando não forem mais necessários.

No fim do método `main` de `DBExemplo`, as variáveis `rs`, `s`, `p` e `c` são fechadas explicitamente, nesta ordem, pelo método `close()`:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

As interfaces citadas implementam `AutoCloseable`, diretamente ou por herança. O código do livro mostra as chamadas manuais porque, nesse ponto do exemplo, as exceções JDBC são propagadas por `throws SQLException`, sem tratamento no próprio `main`. As chamadas a `close()` também podem lançar `SQLException`.

Se todas as operações terminarem normalmente, a saída completa mostrada no livro é:

```text
Inserindo alunos...
Listando os alunos...
1 - Maria
2 - Pedro
3 - João
Alterando um aluno...
Listando os alunos...
1 - Maria da Silva
2 - Pedro
3 - João
Apagando todos os alunos...    
```

O resultado inclui os três alunos após a inserção, a nova listagem depois da alteração de Maria e a mensagem da exclusão geral. O livro também propõe, como exercício, estudar `try` com recursos para evitar as chamadas manuais a `close()`. Esse exercício **não altera o código reproduzido neste artigo**.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
