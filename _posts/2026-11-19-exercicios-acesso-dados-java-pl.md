---
layout: post
title: "Ćwiczenia z dostępu do danych w Javie"
date: 2026-11-19
lang: pl
translation_id: exercicios-acesso-dados-java
permalink: /pl/java-data-access-exercises/
share_text: >-
  Dziesięć zadań o PostgreSQL, wyszukiwaniu, usuwaniu, wyjątkach i zasobach.
---

Zadania rozwijają `DBExample`, który przez JDBC korzysta z `academic` i `student(enrollment_number, name)`. Program wstawia, wyszukuje, zmienia i usuwa studentów.

1. Zainstaluj PostgreSQL lub inną bazę relacyjną i zaimplementuj przykład wraz z utworzeniem bazy.
2. Wyszukuj studentów według numeru.
3. Umożliwiaj usunięcie jednego studenta zamiast wszystkich.
4. Dodaj wyszukiwanie według nazwy.
5. Generuj numer automatycznie, np. za pomocą *sequence*; sprawdź dokumentację wybranego DBMS.
6. Obsługuj wyjątki w `main`, zamiast tylko przekazywać je dalej.
7. Poznaj try-with-resources, aby nie zamykać ręcznie `Connection`, `Statement`, `PreparedStatement` i `ResultSet`.
8. Wydziel listę wszystkich studentów do osobnej funkcji `DBExample`.
9. Wydziel też pozostałe operacje do metod `DBExample`.
10. Utwórz menu pozwalające wybrać wstawianie, zmianę, usuwanie, wyświetlanie i inne działania.

Ćwiczenia rozszerzają program wyjściowy; przedstawiony kod przykładu nie zawiera jeszcze tych zmian.

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
