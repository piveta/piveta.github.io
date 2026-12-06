---
layout: post
title: "Record z danymi połączenia JDBC"
date: 2026-11-20
lang: pl
translation_id: dados-conexao-record-java
permalink: /pl/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData zawiera stały adres PostgreSQL, użytkownika i hasło z przykładu.
---

Do otwarcia połączenia JDBC potrzebne są adres bazy, użytkownik i hasło. Książka gromadzi te wartości w `record`, nazwanym tutaj `ConnectionData`. Record automatycznie zapewnia komponenty, akcesory oraz `equals`, `hashCode` i `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagram klas z książki przedstawiający StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagram klas z książki przedstawiający StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu.</figcaption>
</figure>

Kod z angielskimi identyfikatorami i nazwą bazy wygląda tak:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

Konstruktor bezargumentowy wskazuje bazę `academic` na `localhost:5432` oraz użytkownika i hasło `postgres`. DAO odczytuje `server()`, `user()` i `password()`, aby wywołać `DriverManager.getConnection`. Są to stałe wartości przykładu dydaktycznego; lokalna konfiguracja PostgreSQL musi im odpowiadać.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [Tworzenie StudentDAO z operacjami CRUD](/pl/building-studentdao-with-crud-operations/)
- [AbstractDAO jako generyczna nadklasa dostępu do danych](/pl/abstractdao-a-generic-data-access-superclass/)

Po angielsku: [Wersja angielska](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
