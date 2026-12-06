---
layout: post
title: "Ett record för JDBC-anslutningsuppgifter"
date: 2026-11-20
lang: sv
translation_id: dados-conexao-record-java
permalink: /sv/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData samlar exemplets fasta PostgreSQL-URL, användare och lösenord.
---

För en JDBC-anslutning behövs databasadress, användarnamn och lösenord. Boken samlar dem i ett `record`, här kallat `ConnectionData`. Ett record tillhandahåller automatiskt komponenter, åtkomstmetoder samt `equals`, `hashCode` och `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Klassdiagram från boken med StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassdiagram från boken med StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden.</figcaption>
</figure>

Koden med engelska identifierare och databasnamn är:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

Konstruktorn utan argument använder databasen `academic` på `localhost:5432` samt `postgres` som både användare och lösenord. DAO:t läser `server()`, `user()` och `password()` före `DriverManager.getConnection`. Detta är fasta värden i undervisningsexemplet; den lokala PostgreSQL-konfigurationen måste stämma för att koden ska köras oförändrad.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [Skapa StudentDAO med CRUD-operationer](/sv/building-studentdao-with-crud-operations/)
- [AbstractDAO som generisk superklass för dataåtkomst](/sv/abstractdao-a-generic-data-access-superclass/)

På engelska: [Engelsk version](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
