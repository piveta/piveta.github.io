---
layout: post
title: "Esercizi di accesso ai dati con Java"
date: 2026-11-19
lang: it
translation_id: exercicios-acesso-dados-java
permalink: /it/java-data-access-exercises/
share_text: >-
  Dieci esercizi su PostgreSQL, ricerche, eliminazioni, eccezioni e risorse JDBC.
---

Gli esercizi partono da `DBExample`, che accede tramite JDBC a `academic` e a `student(enrollment_number, name)`. Il programma inserisce, consulta, modifica ed elimina studenti. Realizzare le seguenti estensioni:

1. Installare PostgreSQL o un altro database relazionale e implementare l’esempio, inclusa la creazione del database.
2. Cercare studenti tramite il numero di iscrizione.
3. Consentire l’eliminazione di uno studente specifico invece che di tutti.
4. Aggiungere la ricerca degli studenti per nome.
5. Generare automaticamente il numero di iscrizione, per esempio con una *sequence*; consultare la documentazione del DBMS.
6. Gestire le eccezioni in `main` invece di propagarle soltanto.
7. Studiare try-with-resources per evitare di chiudere manualmente `Connection`, `Statement`, `PreparedStatement` e `ResultSet`.
8. Spostare l’elenco completo degli studenti in una funzione di `DBExample`.
9. Spostare anche le altre operazioni in metodi di `DBExample`.
10. Creare un menu per inserimento, modifica, eliminazione, elenco e altre operazioni.

Gli esercizi ampliano il programma iniziale; il comportamento del codice mostrato negli esempi rimane invariato.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
