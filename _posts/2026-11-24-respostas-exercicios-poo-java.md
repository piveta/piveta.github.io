---
layout: post
title: "Respostas dos exercícios de orientação a objetos"
date: 2026-11-24
lang: pt-BR
translation_id: respostas-exercicios-poo-java
permalink: /respostas-exercicios-poo-java/
share_text: >-
  Soluções comentadas para os 10 exercícios do capítulo 2 do livro Orientação a Objetos com Java.
---

Capítulo 2 de *Orientação a Objetos com Java*.

[Ler os enunciados]({{ '/exercicios-poo-java/' | relative_url }}) · [Ver as respostas dos outros capítulos]({{ '/respostas-exercicios-java/' | relative_url }})

## 1. Conceitos de orientação a objetos em Python

Uma classe define estado e operações. Este exemplo usa uma classe abstrata, um construtor e duas subclasses. A função `total` aceita qualquer coleção de objetos com o comportamento de `Forma`. O sublinhado de `_raio` indica um atributo de uso interno por convenção da linguagem.

~~~python
from abc import ABC, abstractmethod
from math import pi

class Forma(ABC):
    @abstractmethod
    def area(self):
        pass

class Circulo(Forma):
    def __init__(self, raio):
        self._raio = raio

    def area(self):
        return pi * self._raio ** 2

class Retangulo(Forma):
    def __init__(self, largura, altura):
        self._largura = largura
        self._altura = altura

    def area(self):
        return self._largura * self._altura

def total(formas):
    return sum(forma.area() for forma in formas)

print(f"{total([Circulo(2), Retangulo(3, 4)]):.2f}")  # 24.57
~~~

## 2. Polimorfismo

Uma referência de tipo `Forma` pode apontar para um círculo ou um retângulo. A chamada de um método de instância sobrescrito executa a implementação do objeto em tempo de execução. O cliente pode receber novos tipos sem ganhar um `if` por classe. A contrapartida é que descobrir qual implementação será chamada exige conhecer os objetos fornecidos em execução. Todos precisam respeitar o contrato de `area`.

~~~java
interface Forma { double area(); }
record Circulo(double raio) implements Forma {
    public double area() { return Math.PI * raio * raio; }
}
record Retangulo(double largura, double altura) implements Forma {
    public double area() { return largura * altura; }
}
~~~

Com `Forma forma = new Retangulo(3, 4);`, `forma.area()` retorna `12.0`.

## 3. Sobrescrita e sobrecarga

`detalhe()` é sobrescrito com a mesma assinatura. Os dois métodos `enviar` têm parâmetros distintos e o compilador escolhe a sobrecarga a partir dos tipos disponíveis na chamada. Mudar somente o tipo de retorno não cria sobrecarga.

~~~java
class Mensagem {
    String detalhe() { return "Mensagem"; }
    void enviar(String texto) { IO.println(texto); }
    void enviar(String texto, int copias) {
        for (var i = 0; i < copias; i++) enviar(texto);
    }
}
class Alerta extends Mensagem {
    @Override String detalhe() { return "Alerta"; }
}
~~~

## 4. Três usos de herança

Use herança quando o subtipo puder assumir o papel da superclasse. Exemplos incluem um círculo que respeita o contrato de uma figura, um professor que preserva os dados e as operações comuns de uma pessoa cadastrada e uma exceção de formato que pode ser tratada como erro de leitura. Neste último caso, o cliente pode capturar `ErroFormato` ou a superclasse `IOException`.

~~~java
class ErroFormato extends java.io.IOException {
    ErroFormato(String mensagem) {
        super(mensagem);
    }
}
~~~

## 5. Três usos de classes abstratas

Uma classe abstrata oferece estado e operações compartilhadas e pode deixar etapas dependentes do subtipo como métodos abstratos.

1. Uma `Conta` controla saldo e bloqueio. Cada modalidade pode definir sua tarifa.
2. Um `Relatorio` mantém título e período. Cada relatório produz suas linhas a partir da fonte pertinente.
3. Um `AbstractDAO<T>` reutiliza a execução de consultas. Cada DAO converte uma linha do banco em um objeto específico.

## 6. Três usos de tipos genéricos

O mesmo código funciona com tipos diferentes, com verificação do compilador e sem conversões explícitas na leitura. Exemplos incluem `List<Aluno>` para manter alunos em ordem, `Map<Integer, Aluno>` para consultar por matrícula e `Optional<Aluno>` para representar o resultado possivelmente ausente de uma busca.

## 7. Afirmações sobre POO

**Quinta alternativa (“Nenhuma está incorreta”).** Métodos definem operações, classes abstraem conceitos e instâncias de classes costumam ser inicializadas por construtores. Em Java, a expressão `new` cria a instância e o construtor a inicializa.

## 8. Alternativa correta sobre herança

**Quinta alternativa, com uma ressalva de visibilidade.** A subclasse pode acrescentar membros e herda os membros acessíveis conforme as regras da linguagem. Um membro com acesso de pacote em uma superclasse de outro pacote, por exemplo, fica fora da herança. Sobrescrever um método elegível permite substituir seu comportamento por inteiro.

## 9. Contas corrente e poupança

O exemplo usa centavos inteiros. Consultar e modificar o saldo são permitidos mesmo com a conta bloqueada. A transferência valida as duas contas e calcula o novo saldo do destino antes de debitar a origem.

~~~java
abstract class Conta {
    private long saldo;
    private boolean bloqueada;

    long saldo() { return saldo; }
    void modificarSaldo(long valor) {
        if (valor < 0) throw new IllegalArgumentException("Saldo negativo");
        saldo = valor;
    }
    void bloquear() { bloqueada = true; }
    void liberar() { bloqueada = false; }

    private void validarOperacao(long valor) {
        if (bloqueada) throw new IllegalStateException("Conta bloqueada");
        if (valor <= 0) throw new IllegalArgumentException("Valor deve ser positivo");
    }
    private void validarSaque(long valor) {
        validarOperacao(valor);
        if (valor > saldo) throw new IllegalStateException("Saldo insuficiente");
    }
    void sacar(long valor) {
        validarSaque(valor);
        saldo -= valor;
    }
    void depositar(long valor) {
        validarOperacao(valor);
        saldo = Math.addExact(saldo, valor);
    }
    void transferir(long valor, Conta destino) {
        if (destino == this) throw new IllegalArgumentException("Mesma conta");
        validarSaque(valor);
        destino.validarOperacao(valor);
        var novoSaldo = Math.addExact(destino.saldo, valor);
        saldo -= valor;
        destino.saldo = novoSaldo;
    }
}
final class ContaCorrente extends Conta { }
final class Poupanca extends Conta { }
~~~

Com `1000` centavos na corrente, uma transferência de `300` para uma poupança vazia produz saldos `700` e `300`. Repita com o destino bloqueado e confirme que os saldos se mantêm após a exceção.

## 10. Campo minado no terminal

O programa sorteia oito minas em 36 casas. Cada jogada revela uma casa e o número de minas vizinhas, contando também as diagonais. A partida termina quando uma mina é revelada ou todas as casas livres são abertas.

~~~java
import java.util.Random;

public class CampoTerminal {
    static final int TAM = 6;
    static final int MINAS = 8;
    final boolean[][] mina = new boolean[TAM][TAM];
    final boolean[][] aberta = new boolean[TAM][TAM];
    int restantes = TAM * TAM - MINAS;

    CampoTerminal() {
        var sorteio = new Random();
        for (var colocadas = 0; colocadas < MINAS;) {
            var l = sorteio.nextInt(TAM);
            var c = sorteio.nextInt(TAM);
            if (!mina[l][c]) {
                mina[l][c] = true;
                colocadas++;
            }
        }
    }

    boolean dentro(int l, int c) {
        return l >= 0 && l < TAM && c >= 0 && c < TAM;
    }

    int vizinhas(int l, int c) {
        var total = 0;
        for (var i = l - 1; i <= l + 1; i++)
            for (var j = c - 1; j <= c + 1; j++)
                if ((i != l || j != c) && dentro(i, j) && mina[i][j]) total++;
        return total;
    }

    void mostrar(boolean fim) {
        IO.print("  ");
        for (var c = 0; c < TAM; c++) IO.print((c + 1) + " ");
        IO.println();
        for (var l = 0; l < TAM; l++) {
            IO.print((l + 1) + " ");
            for (var c = 0; c < TAM; c++) {
                if (fim && mina[l][c]) IO.print("* ");
                else if (aberta[l][c]) IO.print(vizinhas(l, c) + " ");
                else IO.print(". ");
            }
            IO.println();
        }
    }

    void jogar() {
        while (restantes > 0) {
            mostrar(false);
            var linha = IO.readln("Linha e coluna de 1 a " + TAM + ": ");
            if (linha == null) return;
            var campos = linha.strip().split("\\s+");
            if (campos.length != 2) continue;
            try {
                var l = Integer.parseInt(campos[0]) - 1;
                var c = Integer.parseInt(campos[1]) - 1;
                if (!dentro(l, c) || aberta[l][c]) {
                    IO.println("Escolha uma casa fechada do tabuleiro.");
                    continue;
                }
                if (mina[l][c]) {
                    mostrar(true);
                    IO.println("Você encontrou uma mina.");
                    return;
                }
                aberta[l][c] = true;
                restantes--;
            } catch (NumberFormatException e) {
                IO.println("Informe dois números inteiros.");
            }
        }
        mostrar(true);
        IO.println("Você abriu todas as casas livres.");
    }

    public static void main(String[] args) {
        new CampoTerminal().jogar();
    }
}
~~~
