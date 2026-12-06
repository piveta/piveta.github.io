---
layout: post
title: "Ein record für JDBC-Verbindungsdaten"
date: 2026-11-20
lang: de
translation_id: dados-conexao-record-java
permalink: /de/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData bündelt die festen PostgreSQL-Werte für URL, Benutzer und Passwort.
---

Für eine JDBC-Verbindung braucht das DAO Datenbankadresse, Benutzernamen und Passwort. Im Buch stehen diese Werte in einem `record`, hier `ConnectionData`. Ein Record stellt Komponenten, Zugriffsmethoden sowie `equals`, `hashCode` und `toString` automatisch bereit.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Klassendiagramm aus dem Buch mit StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassendiagramm aus dem Buch mit StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code.</figcaption>
</figure>

Der Code mit englischen Bezeichnern und Datenbanknamen lautet:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

Der parameterlose Konstruktor verwendet die Datenbank `academic` auf `localhost:5432` sowie `postgres` als Benutzer und Passwort. Das DAO liest die Werte mit `server()`, `user()` und `password()` für `DriverManager.getConnection`. Diese festen Lehrbeispielwerte müssen zur lokalen PostgreSQL-Konfiguration passen.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [StudentDAO mit CRUD-Operationen erstellen](/de/building-studentdao-with-crud-operations/)
- [AbstractDAO als generische Datenzugriffs-Superklasse](/de/abstractdao-a-generic-data-access-superclass/)

Auf Englisch: [Englische Fassung](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
