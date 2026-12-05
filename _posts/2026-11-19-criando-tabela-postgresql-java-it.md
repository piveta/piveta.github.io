---
layout: post
title: "Creare la tabella degli studenti in PostgreSQL"
date: 2026-12-04
lang: it
translation_id: criando-tabela-postgresql-java
permalink: /it/creating-the-student-table-in-postgresql/
share_text: >-
  SQL locale per creare il database academic e la tabella student dell’esempio inglese.
---

La versione inglese dell’esempio usa PostgreSQL e il database `academic`. La tabella `student` ha due colonne obbligatorie: `enrollment_number`, un intero che identifica univocamente lo studente, e `name`, un testo di massimo 100 caratteri. Il numero di iscrizione è la chiave primaria.

Collegarsi a un database amministrativo del server PostgreSQL locale ed eseguire:

```sql
CREATE DATABASE academic;
```

Collegarsi quindi a `academic` e creare la tabella:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` impedisce numeri nulli o duplicati; `NOT NULL` richiede un nome. Gli identificatori SQL rimangono in inglese, come nel codice Java. Per eseguire il programma servono PostgreSQL su `localhost:5432` e il driver JDBC PostgreSQL nel progetto. L’esempio usa `postgres` sia come utente sia come password.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
