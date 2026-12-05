---
layout: post
title: "Eine Studierendentabelle in PostgreSQL anlegen"
date: 2026-12-04
lang: de
translation_id: criando-tabela-postgresql-java
permalink: /de/creating-the-student-table-in-postgresql/
share_text: >-
  Die Datenbank academic und die Tabelle student des englischen Beispiels mit lokalem SQL anlegen.
---

Die englische Fassung des Beispiels verwendet PostgreSQL und die Datenbank `academic`. Die Tabelle `student` enthält die Pflichtspalten `enrollment_number` (eindeutige Matrikelnummer) und `name` (Text mit höchstens 100 Zeichen). Die Matrikelnummer ist der Primärschlüssel.

Verbinden Sie sich zunächst mit einer administrativen Datenbank des lokalen PostgreSQL-Servers und führen Sie aus:

```sql
CREATE DATABASE academic;
```

Verbinden Sie sich anschließend mit `academic` und legen Sie die Tabelle an:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` verhindert leere oder doppelte Matrikelnummern; `NOT NULL` verlangt einen Namen. Die SQL-Bezeichner bleiben wie im englischen Java-Code. Für das Programm müssen PostgreSQL unter `localhost:5432` und der PostgreSQL-JDBC-Treiber verfügbar sein. Das Lehrbeispiel verwendet für Benutzer und Passwort jeweils `postgres`.

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
