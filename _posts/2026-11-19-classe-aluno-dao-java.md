---
layout: post
title: "A classe Aluno no exemplo de DAO"
date: 2026-11-19
lang: pt-BR
translation_id: classe-aluno-dao-java
permalink: /classe-aluno-dao-java/
share_text: >-
  A classe Aluno guarda matrícula e nome, oferece métodos de acesso e define sua representação textual.
---

No exemplo de acesso a dados do livro, cada linha da tabela `aluno` corresponde a um objeto da classe `Aluno`. A tabela possui os campos `matricula`, um inteiro usado como chave primária, e `nome`, uma cadeia de caracteres. A classe representa esses mesmos dados em Java, sem incluir nela as operações JDBC.

O código da classe `Aluno` no livro é:

```java
public class Aluno {
    // Atributos
    private Integer matricula;
    private String nome;
    // Construtor
    public Aluno(Integer matricula, String nome) {
        setMatricula(matricula);
        setNome(nome);
    }
    // Métodos de leitura e escrita
    public Integer getMatricula() {
        return matricula;
    }
    public void setMatricula(Integer matricula) {
        this.matricula = matricula;
    }
    public String getNome() {
        return nome;
    }
    public void setNome(String nome) {
        this.nome = nome;
    }
    // Sobrescrita do método toString
    @Override
    public final String toString() {
        return getMatricula() + " - " + getNome();
    }
} 
```

Os atributos são privados. O construtor recebe matrícula e nome e usa os métodos de escrita para atribuí-los. Os métodos `getMatricula`, `setMatricula`, `getNome` e `setNome` permitem ler ou alterar esses dados. `toString()` devolve a representação `matrícula - nome`, útil quando um objeto é mostrado no console.

Essa classe representa a entidade da aplicação; `AlunoDAO` é responsável por inserir, recuperar, atualizar e excluir seus objetos no banco. No exemplo, o DAO usa `getMatricula()` e `getNome()` para preencher os parâmetros SQL e cria novos objetos `Aluno` ao percorrer um `ResultSet`.

O livro observa que um `record` também poderia representar os dados de um aluno de forma mais concisa. Aqui foi usada uma classe, e o código acima mantém essa escolha.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [O padrão DAO no acesso a dados com Java](/padrao-dao-java/) — visão geral do padrão DAO.
- [Criando AlunoDAO com operações CRUD](/aluno-dao-crud-java/) — implementação inicial do DAO.

Em outro idioma: [Versão em inglês](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
