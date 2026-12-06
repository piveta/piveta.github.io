---
layout: post
title: "Esercizi sulla gestione delle eccezioni in Java"
date: 2026-11-18
lang: it
translation_id: exercicios-excecoes-java
permalink: /it/java-exception-handling-exercises/
share_text: >-
  Dieci esercizi Java trattano ArithmeticException, conversione dell’input, FileReader, try con risorse, throws ed eccezioni di database.
---

Gli esercizi seguenti riguardano l’intercettazione, la propagazione e la creazione di eccezioni in Java. Ogni consegna è comprensibile da sola; le dipendenze tra esercizi sono indicate esplicitamente.

1. Scrivete un programma che legga due numeri interi e divida il primo per il secondo. Gestite l’`ArithmeticException` che può verificarsi se il secondo numero è zero (divisione per zero).

2. Create una classe di utilità chiamata `Util` con un metodo statico `readInteger(String prompt)`. Il metodo visualizza la `String` chiamata `prompt` e legge una `String` dall’input standard. Quindi converte l’input in un `Integer`. Se la conversione non è possibile, intercettate l’eccezione, visualizzate un messaggio di errore e chiedete un altro numero. Create una classe di esempio che utilizzi `readInteger` di `Util`.

3. Create un altro metodo statico `readInteger` nella classe `Util` dell’esercizio precedente:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Create un’eccezione chiamata `OutOfRangeException`. Implementate il metodo come nell’esercizio precedente, aggiungendo i controlli dei limiti inferiore e superiore. Se uno dei limiti viene superato, lanciate una `OutOfRangeException`. Create una classe di esempio che illustri il metodo e l’eccezione proposta.

4. Scrivete un programma che utilizzi un `FileReader` per leggere un file qualsiasi (conservate il nome del file in una variabile `String` oppure leggetelo dall’input standard) e visualizzarne il contenuto. Intercettate le eventuali `IOException`. Chiudete il `FileReader` in un blocco `finally`.

5. Modificate l’esercizio precedente per usare `try` con risorse anziché un blocco `finally`.

6. Modificate l’esercizio precedente in modo che le `IOException` non vengano più intercettate. Aggiungete invece una clausola `throws`.

7. Spiegate l’uso di `NullPointerException`: quando si verifica, come evitarla e come lanciare un’eccezione di questo tipo. Studiate l’uso di `Optional` e `@NotNull` per prevenirla.

8. Ogni sistema di gestione di database (DBMS) fornisce codici propri, di solito diversi, per gli errori e le eccezioni che possono verificarsi durante l’esecuzione di istruzioni SQL. Create un oggetto di accesso ai dati (DAO) per un’entità a vostra scelta, con un metodo che la inserisca in un DBMS qualsiasi. Intercettate una `SQLException` in caso di violazione della chiave primaria (tentativo di inserire una chiave duplicata) e visualizzate un messaggio di errore.

9. Estendete l’esercizio precedente in modo da gestire il messaggio per il database scelto e per altri database relazionali diffusi (limitatevi a tre database distinti). Ricordate che ciascuno possiede codici di errore propri. Studiate inoltre come i framework di mappatura oggetto-relazionale risolvono il problema, facilitando il lavoro degli sviluppatori.

10. Estendete l’esercizio precedente creando un’eccezione chiamata `DuplicateKeyException`. Invece di limitarvi a intercettare la `SQLException` e visualizzare un messaggio, intercettate l’eccezione originale e lanciate una `DuplicateKeyException` quando si verifica una violazione della chiave primaria. Create una classe di esempio che istanzi il DAO, chiami il metodo di inserimento e intercetti l’eccezione di chiave duplicata.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
