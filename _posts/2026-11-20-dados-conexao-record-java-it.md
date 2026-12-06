---
layout: post
title: "Un record per i dati di connessione JDBC"
date: 2026-11-20
lang: it
translation_id: dados-conexao-record-java
permalink: /it/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData raccoglie URL, utente e password fissi dell'esempio PostgreSQL.
---

Per aprire una connessione JDBC servono indirizzo del database, utente e password. Il libro riunisce i tre valori in un `record`, qui chiamato `ConnectionData`. Un record fornisce automaticamente componenti, metodi di accesso e implementazioni di `equals`, `hashCode` e `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagramma delle classi del libro con StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagramma delle classi del libro con StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese.</figcaption>
</figure>

Il codice con identificatori e nome del database in inglese è:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

Il costruttore senza argomenti usa il database `academic` su `localhost:5432`, con utente e password `postgres`. Il DAO legge `server()`, `user()` e `password()` per chiamare `DriverManager.getConnection`. Sono valori fissi dell'esempio didattico e devono corrispondere alla configurazione PostgreSQL locale.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [Creare StudentDAO con operazioni CRUD](/it/building-studentdao-with-crud-operations/)
- [AbstractDAO come superclasse generica di accesso ai dati](/it/abstractdao-a-generic-data-access-superclass/)

In inglese: [Versione inglese](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
