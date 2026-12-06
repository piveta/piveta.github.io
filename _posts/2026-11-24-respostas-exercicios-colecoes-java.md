---
layout: post
title: "Respostas dos exercícios de interfaces e coleções em Java"
date: 2026-11-24
lang: pt-BR
translation_id: respostas-exercicios-colecoes-java
permalink: /respostas-exercicios-colecoes-java/
share_text: >-
  Soluções comentadas para os 8 exercícios do capítulo 4 do livro Orientação a Objetos com Java.
---

Capítulo 4 de *Orientação a Objetos com Java*.

[Ler os enunciados]({{ '/exercicios-colecoes-java/' | relative_url }}) · [Ver as respostas dos outros capítulos]({{ '/respostas-exercicios-java/' | relative_url }})

Os exemplos usam `import java.util.*;`. Em um arquivo-fonte compacto do Java 27, coloque as instruções dentro de `void main()` e os registros e métodos auxiliares fora de `main`. Para os exercícios 2, 4 e 7, chame o método mostrado a partir de `main`. No exercício 8, salve a classe completa em `Campeonato.java`.

## 1. Remover cidades com nomes de comprimento ímpar

Use o próprio iterador para remover a cidade logo após `next()`. O espaço também conta como caractere. O resultado é `[Curitiba, Manaus, Brasília]`.

~~~java
var cidades = new ArrayList<>(List.of("Curitiba", "Santa Maria", "Florianópolis",
        "Manaus", "São Paulo", "Brasília"));
for (var it = cidades.iterator(); it.hasNext();)
    if (it.next().length() % 2 != 0) it.remove();
IO.println(cidades);
~~~

## 2. Aprovados pela média de quatro notas

Leia primeiro a quantidade de alunos, depois a matrícula, o nome e quatro notas por aluno. Digite cada valor em sua própria linha, usando ponto nas notas decimais. A média `7,0` já atende ao critério.

~~~java
record Aluno(int matricula, String nome, List<Double> notas) {
    double media() {
        return notas.stream().mapToDouble(Double::doubleValue).average().orElseThrow();
    }
}

static void imprimirAprovados() {
    var quantidade = Integer.parseInt(IO.readln("Quantidade de alunos: ").strip());
    var alunos = new ArrayList<Aluno>();
    for (var i = 0; i < quantidade; i++) {
        var matricula = Integer.parseInt(IO.readln("Matrícula: ").strip());
        var nome = IO.readln("Nome: ");
        var notas = new ArrayList<Double>();
        for (var n = 1; n <= 4; n++)
            notas.add(Double.parseDouble(IO.readln("Nota " + n + ": ").strip()));
        alunos.add(new Aluno(matricula, nome, List.copyOf(notas)));
    }
    for (var aluno : alunos) {
        var media = aluno.media();
        if (media >= 7) IO.println("%d %s %.2f".formatted(aluno.matricula(), aluno.nome(), media));
    }
}
~~~

## 3. Vizinhos em um `TreeSet`

`lower` e `higher` fazem comparações estritas. `floor` e `ceiling` aceitam o próprio valor consultado.

~~~java
var numeros = new TreeSet<>(List.of(20, 10, 30, 40, 50));
IO.println(numeros.lower(30));      // 20
IO.println(numeros.higher(30));     // 40
IO.println(numeros.floor(30));      // 30
IO.println(numeros.ceiling(30));    // 30
IO.println(numeros.descendingSet()); // [50, 40, 30, 20, 10]
~~~

## 4. Atendimento por urgência

`poll()` retira o elemento de menor nível numérico. O exemplo usa o nome como desempate. Para empates por ordem de chegada, acrescente um número sequencial ao cadastro e use esse número no comparador.

~~~java
record Paciente(String nome, int nivelUrgencia) {
    Paciente {
        if (nivelUrgencia < 1 || nivelUrgencia > 5)
            throw new IllegalArgumentException("A urgência deve estar entre 1 e 5.");
    }
}

static void atender() {
    var fila = new PriorityQueue<>(Comparator.comparingInt(Paciente::nivelUrgencia)
            .thenComparing(Paciente::nome));
    fila.add(new Paciente("Rui", 4));
    fila.add(new Paciente("Lia", 1));
    fila.add(new Paciente("Bia", 2));
    for (var p = fila.poll(); p != null; p = fila.poll()) IO.println(p.nome());
}
~~~

## 5. Altura média das árvores

O `TreeMap` ordena pelas chaves. O comparador de português coloca nomes acentuados na ordem esperada no idioma.

~~~java
var ordem = java.text.Collator.getInstance(Locale.forLanguageTag("pt-BR"));
var alturas = new TreeMap<String, Double>(ordem);
alturas.put("Ipê", 12.0);
alturas.put("Araucária", 30.0);
alturas.put("Paineira", 18.5);
alturas.forEach((arvore, altura) -> IO.println("%s: %.1f m".formatted(arvore, altura)));
~~~

## 6. Contagem de avistamentos

`merge` insere 1 na primeira ocorrência e soma 1 às seguintes. Uma consulta sem registro devolve zero.

~~~java
var contagem = new HashMap<String, Integer>();
for (var animal : List.of("Onça", "Tucano", "Onça", "Capivara"))
    contagem.merge(animal, 1, Integer::sum);
IO.println(contagem.getOrDefault("Onça", 0)); // 2
~~~

## 7. Listas com acesso concorrente

O iterador da `CopyOnWriteArrayList` captura a versão do vetor na criação. Mesmo após a thread escritora terminar, ele percorre a versão que contém apenas “Ana”. No OpenJDK, `add` adquire o bloqueio de escrita, copia o vetor com espaço extra e publica o novo vetor. `remove(Object)` procura o elemento, confirma a posição sob o bloqueio quando necessário, copia os trechos em torno do removido e publica o resultado. Se o elemento estiver ausente, a lista permanece como estava.

~~~java
static void mostrarConcorrencia() throws InterruptedException {
    var nomes = new java.util.concurrent.CopyOnWriteArrayList<>(List.of("Ana"));
    var iterador = nomes.iterator();
    var escritora = new Thread(() -> nomes.add("Bia"));
    escritora.start();
    escritora.join();
    iterador.forEachRemaining(IO::println); // Ana
    IO.println(nomes);                     // [Ana, Bia]

    var sincronizada = Collections.synchronizedList(new ArrayList<>(nomes));
    synchronized (sincronizada) {
        for (var nome : sincronizada) IO.println(nome);
    }
}
~~~

A cópia favorece listas muito lidas e pouco alteradas. Com `synchronizedList`, os métodos individuais são sincronizados no invólucro e a iteração exige manter esse mesmo bloqueio durante toda a travessia. [Implementação no OpenJDK](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/concurrent/CopyOnWriteArrayList.java) · [Documentação de `synchronizedList`](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/Collections.html#synchronizedList(java.util.List)).

## 8. Cadastro de times e jogadores

IDs identificam times e jogadores, pois nomes podem se repetir e o número da camiseta só distingue atletas dentro de um time. Cada time mantém sua lista. O menu recebe uma informação por linha, inclusive nomes com espaços.

~~~java
import java.util.*;

public class Campeonato {
    record Jogador(int camiseta, String nome, int idade) { }
    record Time(String nome, String cidade, String estado, List<Jogador> jogadores) { }

    static String ler(String legenda) {
        var linha = IO.readln(legenda + ": ");
        if (linha == null) throw new NoSuchElementException("Fim da entrada");
        return linha.strip();
    }

    static int inteiro(String legenda) {
        return Integer.parseInt(ler(legenda));
    }

    public static void main(String[] args) {
        var times = new HashMap<Integer, Time>();
        var jogadores = new HashMap<Integer, Jogador>();
        while (true) {
            IO.println("1 Time | 2 Jogador | 3 Associar | 4 Listar | 0 Sair");
            try {
                var opcao = ler("Opção");
                if (opcao.equals("0")) return;
                switch (opcao) {
                    case "1" -> {
                        var id = inteiro("ID");
                        var time = new Time(ler("Nome"), ler("Cidade"), ler("Estado"), new ArrayList<>());
                        if (times.putIfAbsent(id, time) != null) IO.println("ID já cadastrado.");
                    }
                    case "2" -> {
                        var id = inteiro("ID");
                        var jogador = new Jogador(inteiro("Camiseta"), ler("Nome"), inteiro("Idade"));
                        if (jogadores.putIfAbsent(id, jogador) != null)
                            IO.println("ID já cadastrado.");
                    }
                    case "3" -> {
                        var time = times.get(inteiro("ID do time"));
                        var jogador = jogadores.get(inteiro("ID do jogador"));
                        if (time == null || jogador == null)
                            IO.println("Cadastre o time e o jogador primeiro.");
                        else if (time.jogadores().stream().anyMatch(j -> j.camiseta() == jogador.camiseta()))
                            IO.println("Camiseta já usada no time.");
                        else
                            time.jogadores().add(jogador);
                    }
                    case "4" -> times.forEach((id, time) -> IO.println(id + " " + time));
                    default -> IO.println("Opção inválida.");
                }
            } catch (NumberFormatException e) {
                IO.println("Informe os campos numéricos como inteiros.");
            } catch (NoSuchElementException e) {
                return;
            }
        }
    }
}
~~~
