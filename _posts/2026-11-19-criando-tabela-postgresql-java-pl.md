---
layout: post
title: "Tworzenie tabeli studentów w PostgreSQL"
date: 2026-12-04
lang: pl
translation_id: criando-tabela-postgresql-java
permalink: /pl/creating-the-student-table-in-postgresql/
share_text: >-
  Lokalny SQL tworzący bazę academic i tabelę student z angielskiego przykładu.
---

Angielska wersja przykładu używa PostgreSQL i bazy `academic`. Tabela `student` ma dwie wymagane kolumny: całkowitą `enrollment_number`, jednoznacznie identyfikującą studenta, oraz `name` o długości do 100 znaków. Numer jest kluczem głównym.

Połącz się z administracyjną bazą lokalnego serwera PostgreSQL i wykonaj:

```sql
CREATE DATABASE academic;
```

Następnie połącz się z `academic` i utwórz tabelę:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` zabrania pustych i powtarzających się numerów, a `NOT NULL` wymaga nazwiska lub imienia w polu nazwy. Identyfikatory SQL pozostają po angielsku, tak jak w kodzie Java. Do uruchomienia programu potrzebne są PostgreSQL pod `localhost:5432` i sterownik JDBC. Przykład używa stałego użytkownika i hasła `postgres`.

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
