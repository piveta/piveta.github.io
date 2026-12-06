---
layout: post
title: "Esercizi su DAO, ereditarietà e accesso ai dati"
date: 2026-11-20
lang: it
translation_id: exercicios-dao-java
permalink: /it/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Dieci esercizi su chiavi generate, eccezioni, query, interfacce DAO e nuove entità.
---

Gli esercizi partono da `Student`, `StudentDAO`, `ConnectionData` e `DBExample`, con `student(enrollment_number, name)` nel database `academic`. La versione generale fa ereditare `StudentDAO` da `AbstractDAO<Student>`.

1. Fate generare automaticamente il numero di matricola, per esempio tramite una *sequence*, e fate restituire a `insert` l'oggetto con la chiave generata.
2. Studiate come gestire una violazione della chiave primaria quando il numero esiste già.
3. Aggiungete a `DBExample` un menu per le operazioni di base della tabella.
4. Scrivete metodi per cercare uno studente per numero e tutti i nomi contenenti una sottostringa indicata.
5. Consentite ai client come `DBExample` di catturare e gestire le eccezioni anziché mostrare soltanto lo stack trace.
6. Studiate come `JDBCTemplate` di Spring possa semplificare JDBC.
7. Create un esempio con `JdbcClient` di Spring per la stessa tabella e confrontatelo con il capitolo.
8. Sostituite `AbstractDAO` con un'interfaccia DAO dotata di metodi `default` e fatela implementare da `StudentDAO`.
9. Estendete `AbstractDAO` a docenti, materie e classi. Adattate il database e rappresentate queste entità e gli studenti con record.
10. Create un menu interattivo per le operazioni dell'esercizio precedente.

Queste attività estendono il programma di esempio senza cambiare i listati degli altri articoli.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [Creare StudentDAO con operazioni CRUD](/it/building-studentdao-with-crud-operations/)
- [StudentDAO eredita da AbstractDAO<Student>](/it/studentdao-extending-abstractdao-student/)
- [Riferimenti su DAO e accesso ai dati](/it/dao-and-data-access-references/)

In inglese: [Versione inglese](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
