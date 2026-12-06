---
layout: post
title: "Respostas dos exercícios de tipos genéricos em Java"
date: 2026-11-24
lang: pt-BR
translation_id: respostas-exercicios-tipos-genericos-java
permalink: /respostas-exercicios-tipos-genericos-java/
share_text: >-
  Soluções comentadas para os 10 exercícios do capítulo 5 do livro Orientação a Objetos com Java.
---

Capítulo 5 de *Orientação a Objetos com Java*.

[Ler os enunciados]({{ '/exercicios-tipos-genericos-java/' | relative_url }}) · [Ver as respostas dos outros capítulos]({{ '/respostas-exercicios-java/' | relative_url }})

Os métodos dos exemplos podem ser colocados em uma classe de teste com `import java.util.*;`. Chame-os no `main` para verificar os resultados.

## 1. Interfaces genéricas de coleções

`Iterable<T>` fornece um `Iterator<T>`. `Collection<E>` define operações comuns de grupos de elementos. `List<E>` inclui acesso por índice, `Set<E>` representa elementos sem repetição, `Queue<E>` organiza o processamento segundo a política da implementação e `Deque<E>` opera nas duas pontas. `Map<K,V>` associa chaves a valores e pertence ao mesmo framework. Com `Map<Integer, String>`, por exemplo, `get` retorna uma `String` e `put` recebe uma chave `Integer`.

## 2. O maior de dois objetos comparáveis

`Comparable<? super T>` aceita um tipo que herde a comparação de um ancestral. Em caso de empate, o método devolve o primeiro argumento.

~~~java
static <T extends Comparable<? super T>> T maior(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
~~~

`maior("Ana", "Lia")` retorna `"Lia"` pela ordem natural de `String`.

## 3. Impressão de uma lista de qualquer tipo

`List<?>` permite ler cada elemento como `Object`.

~~~java
static void imprimir(List<?> lista) {
    lista.forEach(IO::println);
}
~~~

## 4. Soma de uma lista numérica

O limite superior permite chamar os métodos de `Number` nos elementos. A conversão para `double` é apropriada para este exemplo e pode arredondar números de alta precisão.

~~~java
static double somar(List<? extends Number> numeros) {
    return numeros.stream().mapToDouble(Number::doubleValue).sum();
}
~~~

`somar(List.of(2, 3, 5))` devolve `10.0`. Uma lista vazia devolve `0.0`.

## 5. Violões e flautas com coringa limitado

O compilador conhece o limite superior do tipo dos elementos. Dentro do método, adicionar `new Violao()` seria incompatível com uma possível `List<Flauta>`.

~~~java
static class Instrumento { }
static class Cordas extends Instrumento { }
static class Percussao extends Instrumento { }
static class Sopro extends Instrumento { }
static class Violao extends Cordas { }
static class Bateria extends Percussao { }
static class Flauta extends Sopro { }

static void tocar(List<? extends Instrumento> instrumentos) {
    for (var instrumento : instrumentos)
        IO.println("Tocando " + instrumento.getClass().getSimpleName());
    // instrumentos.add(new Violao()); // erro de compilação
}

static void testarInstrumentos() {
    var violoes = List.of(new Violao());
    var flautas = List.of(new Flauta());
    tocar(violoes);
    tocar(flautas);
}
~~~

## 6. Maior número de uma lista

`Number` fica primeiro no limite de interseção por ser uma classe. A comparação usa a ordem natural do tipo, preservando sua precisão.

~~~java
static <T extends Number & Comparable<? super T>> T maiorNumero(List<T> numeros) {
    return java.util.Collections.max(numeros);
}
~~~

`maiorNumero(List.of(2, 9, 3))` devolve `9`. Uma lista vazia provoca `NoSuchElementException`.

## 7. Invariância, covariância e contravariância

O primeiro método aceita `List<Veiculo>`. O segundo também aceita `List<Carro>` e `List<Moto>`. O terceiro aceita `List<Veiculo>` ou uma lista de um supertipo, como `List<Object>`. Nele, cada elemento lido tem tipo estático `Object`.

~~~java
static class Veiculo { }
static class Carro extends Veiculo { }
static class Moto extends Veiculo { }

static void imprimirInvariante(List<Veiculo> lista) {
    for (var v : lista) IO.println(v.getClass().getSimpleName());
}
static void imprimirCovariante(List<? extends Veiculo> lista) {
    for (var v : lista) IO.println(v.getClass().getSimpleName());
}
static void imprimirContravariante(List<? super Veiculo> lista) {
    for (var valor : lista) IO.println(valor);
}
static void testarVeiculos() {
    var veiculos = List.of(new Veiculo());
    var carros = List.of(new Carro());
    var motos = List.of(new Moto());
    imprimirInvariante(veiculos);
    imprimirCovariante(veiculos);
    imprimirCovariante(carros);
    imprimirCovariante(motos);
    imprimirContravariante(veiculos);
    imprimirContravariante(List.<Object>of(new Carro(), "garagem"));
    // imprimirInvariante(carros); imprimirContravariante(motos); // erros
}
~~~

## 8. Verificação de uma lista em tempo de execução

O apagamento de tipos impede `obj instanceof List<String>` quando `obj` foi declarado como `Object`. A alternativa verifica o conteúdo atual. Uma lista vazia satisfaz a verificação e `null` é rejeitado como elemento.

~~~java
static boolean verificaLista(Object obj) {
    return obj instanceof List<?> lista
            && lista.stream().allMatch(String.class::isInstance);
}
~~~

Uma `List<Object>` que naquele instante armazena apenas strings também passa. O resultado descreve os elementos observados.

## 9. Impressão de um `Optional<T>`

`ifPresentOrElse` escolhe uma ação conforme a presença do valor.

~~~java
static <T> void imprimirOpcional(Optional<T> opt) {
    opt.ifPresentOrElse(IO::println, () -> IO.println("vazio"));
}
static void testarOpcionais() {
    imprimirOpcional(Optional.of("Java"));
    imprimirOpcional(Optional.of(25));
    imprimirOpcional(Optional.<Integer>empty());
}
~~~

## 10. Caixa genérica e comparação entre caixas

`comparar` usa a ordem natural. Como `Integer` e `Double` comparam naturalmente apenas com seu próprio tipo, `compararComHeranca` usa `Number` como ancestral comum e converte os números decimais finitos para `BigDecimal` a partir de sua representação textual.

~~~java
static final class Caixa<T> {
    private T item;

    public void guardar(T item) {
        this.item = java.util.Objects.requireNonNull(item);
    }
    public T pegar() {
        if (item == null) throw new IllegalStateException("Caixa vazia");
        return item;
    }
    public static <T extends Comparable<T>> boolean comparar(Caixa<T> a, Caixa<T> b) {
        return a.pegar().compareTo(b.pegar()) > 0;
    }
    public static boolean compararComHeranca(
            Caixa<? extends Number> a, Caixa<? extends Number> b) {
        var x = new java.math.BigDecimal(a.pegar().toString());
        var y = new java.math.BigDecimal(b.pegar().toString());
        return x.compareTo(y) > 0;
    }
}

static void testarCaixas() {
    var a = new Caixa<Integer>();
    var b = new Caixa<Integer>();
    var c = new Caixa<Double>();
    a.guardar(10);
    b.guardar(5);
    c.guardar(7.5);
    IO.println(Caixa.comparar(a, b));             // true
    IO.println(Caixa.compararComHeranca(c, b));   // true
}
~~~

A comparação numérica entre caixas pressupõe valores finitos e uma representação decimal utilizável. `NaN` e infinitos são rejeitados pelo construtor de `BigDecimal`.
