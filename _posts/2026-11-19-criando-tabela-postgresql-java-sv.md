---
layout: post
title: "Skapa studenttabellen i PostgreSQL"
date: 2026-12-04
lang: sv
translation_id: criando-tabela-postgresql-java
permalink: /sv/creating-the-student-table-in-postgresql/
share_text: >-
  Skapa databasen academic och tabellen student från det engelska exemplet med lokal SQL.
---

Den engelska versionen använder PostgreSQL och databasen `academic`. Tabellen `student` har två obligatoriska kolumner: heltalet `enrollment_number`, som identifierar varje student entydigt, och texten `name` med högst 100 tecken. Studentnumret är primärnyckel.

Anslut först till en administrativ databas på den lokala PostgreSQL-servern och kör:

```sql
CREATE DATABASE academic;
```

Anslut sedan till `academic` och skapa tabellen:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` förbjuder tomma eller dubbla studentnummer; `NOT NULL` kräver ett namn. SQL-identifierarna är på engelska, liksom i Java-koden. Programmet kräver PostgreSQL på `localhost:5432` och PostgreSQLs JDBC-drivrutin. Exemplet använder `postgres` som både användarnamn och lösenord.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
