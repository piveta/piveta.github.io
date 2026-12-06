---
layout: post
title: "Ćwiczenia z DAO, dziedziczenia i dostępu do danych"
date: 2026-11-20
lang: pl
translation_id: exercicios-dao-java
permalink: /pl/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Dziesięć zadań o kluczach generowanych, wyjątkach, zapytaniach, interfejsach DAO i nowych encjach.
---

Ćwiczenia opierają się na `Student`, `StudentDAO`, `ConnectionData` i `DBExample` oraz tabeli `student(enrollment_number, name)` w `academic`. Wersja ogólna używa `AbstractDAO<Student>` jako nadklasy `StudentDAO`.

1. Niech baza automatycznie generuje numer albumu, np. przez *sequence*, a `insert` zwraca obiekt z wygenerowanym kluczem.
2. Zbadaj obsługę konfliktu klucza głównego, gdy taki numer już istnieje.
3. Dodaj do `DBExample` menu podstawowych operacji na tabeli studentów.
4. Napisz metody wyszukiwania według numeru oraz według fragmentu nazwy.
5. Umożliw klientom takim jak `DBExample` przechwytywanie i obsługę wyjątków zamiast tylko wyświetlania śladu stosu.
6. Sprawdź, jak Spring `JDBCTemplate` upraszcza dostęp przez JDBC.
7. Przygotuj przykład z Spring `JdbcClient` dla tej samej tabeli i porównaj go z rozdziałem.
8. Zastąp `AbstractDAO` interfejsem DAO z metodami `default`, implementowanym przez `StudentDAO`.
9. Rozszerz `AbstractDAO` o nauczycieli, przedmioty i grupy. Dostosuj bazę i użyj rekordów dla tych encji oraz studentów.
10. Utwórz interaktywne menu dla operacji z poprzedniego zadania.

Zadania rozszerzają program przykładowy, nie zmieniając kodu w pozostałych artykułach.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [Tworzenie StudentDAO z operacjami CRUD](/pl/building-studentdao-with-crud-operations/)
- [StudentDAO dziedziczy po AbstractDAO<Student>](/pl/studentdao-extending-abstractdao-student/)
- [Materiały o DAO i dostępie do danych](/pl/dao-and-data-access-references/)

Po angielsku: [Wersja angielska](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
