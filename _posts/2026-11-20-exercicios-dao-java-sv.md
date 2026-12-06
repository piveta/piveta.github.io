---
layout: post
title: "Övningar om DAO, arv och dataåtkomst"
date: 2026-11-20
lang: sv
translation_id: exercicios-dao-java
permalink: /sv/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Tio uppgifter om genererade nycklar, undantag, frågor, DAO-gränssnitt och nya entiteter.
---

Övningarna bygger på `Student`, `StudentDAO`, `ConnectionData` och `DBExample` samt `student(enrollment_number, name)` i `academic`. I den generella versionen ärver `StudentDAO` från `AbstractDAO<Student>`.

1. Låt databasen generera studentnumret, till exempel med en *sequence*, och låt `insert` returnera objektet med den genererade nyckeln.
2. Undersök hur en primärnyckelskonflikt ska hanteras när numret redan finns.
3. Lägg till en meny i `DBExample` för tabellens grundläggande operationer.
4. Skriv metoder som söker på studentnummer respektive på en given delsträng i namnet.
5. Låt klienter som `DBExample` fånga och hantera undantag i stället för att bara skriva ut stackspår.
6. Undersök hur Spring `JDBCTemplate` kan förenkla JDBC.
7. Skapa ett exempel med Spring `JdbcClient` för samma tabell och jämför med kapitlet.
8. Ersätt `AbstractDAO` med ett DAO-gränssnitt med `default`-metoder och låt `StudentDAO` implementera det.
9. Utöka `AbstractDAO` för lärare, ämnen och grupper. Anpassa databasen och representera dessa entiteter och studenter med records.
10. Skapa en interaktiv meny för operationerna i föregående uppgift.

Uppgifterna utökar exempelprogrammet utan att ändra kodlistningarna i de övriga artiklarna.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [Skapa StudentDAO med CRUD-operationer](/sv/building-studentdao-with-crud-operations/)
- [StudentDAO ärver från AbstractDAO<Student>](/sv/studentdao-extending-abstractdao-student/)
- [Källor om DAO och dataåtkomst](/sv/dao-and-data-access-references/)

På engelska: [Engelsk version](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
