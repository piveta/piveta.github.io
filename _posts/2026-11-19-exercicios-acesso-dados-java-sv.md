---
layout: post
title: "Övningar i dataåtkomst med Java"
date: 2026-11-19
lang: sv
translation_id: exercicios-acesso-dados-java
permalink: /sv/java-data-access-exercises/
share_text: >-
  Tio uppgifter om PostgreSQL, sökning, borttagning, undantag och resurshantering.
---

Uppgifterna utgår från `DBExample`, som via JDBC använder `academic` och `student(enrollment_number, name)`. Programmet infogar, söker, ändrar och tar bort studenter.

1. Installera PostgreSQL eller en annan relationsdatabas och genomför exemplet inklusive att skapa databasen.
2. Sök studenter efter studentnummer.
3. Lägg till borttagning av en viss student i stället för alla.
4. Lägg till sökning efter namn.
5. Låt databasen generera studentnumret automatiskt, exempelvis med en *sequence*; läs dokumentationen för ditt DBMS.
6. Hantera undantag i `main` i stället för att bara vidarebefordra dem.
7. Studera try-with-resources så att `Connection`, `Statement`, `PreparedStatement` och `ResultSet` inte måste stängas manuellt.
8. Flytta listningen av alla studenter till en separat funktion i `DBExample`.
9. Flytta även övriga operationer till metoder i `DBExample`.
10. Skapa en meny för infogning, ändring, borttagning, listning och andra operationer.

Övningarna utökar utgångsprogrammet; ändringarna ingår ännu inte i den visade exempelkoden.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
