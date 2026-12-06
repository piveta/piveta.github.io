---
layout: post
title: "Ćwiczenia z obsługi wyjątków w Javie"
date: 2026-11-18
lang: pl
translation_id: exercicios-excecoes-java
permalink: /pl/java-exception-handling-exercises/
share_text: >-
  Dziesięć ćwiczeń obejmuje ArithmeticException, konwersję danych wejściowych, FileReader, try z zasobami, throws oraz wyjątki baz danych.
---

Poniższe ćwiczenia dotyczą przechwytywania, propagowania i tworzenia wyjątków w Javie. Każde zadanie można zrozumieć na podstawie jego opisu; zależności między ćwiczeniami są wskazane wprost.

1. Napisz program, który wczytuje dwie liczby całkowite i dzieli pierwszą przez drugą. Obsłuż `ArithmeticException`, który może wystąpić, gdy druga liczba jest równa zeru (dzielenie przez zero).

2. Utwórz klasę pomocniczą `Util` ze statyczną metodą `readInteger(String prompt)`. Metoda wyświetla `String` o nazwie `prompt` i wczytuje `String` ze standardowego wejścia. Następnie konwertuje go na `Integer`. Jeśli konwersja się nie powiedzie, przechwyć wyjątek, wyświetl komunikat o błędzie i poproś o kolejną liczbę. Utwórz klasę przykładową korzystającą z `Util.readInteger`.

3. W klasie `Util` z poprzedniego ćwiczenia utwórz kolejną statyczną metodę `readInteger`:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Utwórz wyjątek `OutOfRangeException`. Zaimplementuj metodę jak w poprzednim ćwiczeniu i dodaj sprawdzanie dolnej oraz górnej granicy. Jeśli któraś granica zostanie przekroczona, zgłoś `OutOfRangeException`. Utwórz klasę pokazującą użycie metody i proponowanego wyjątku.

4. Napisz program, który używa `FileReader` do odczytu dowolnego pliku (przechowuj nazwę w zmiennej `String` albo wczytaj ją ze standardowego wejścia) i wyświetla jego zawartość. Przechwytuj występujące `IOException`. Zamknij `FileReader` w bloku `finally`.

5. Zmień poprzednie ćwiczenie tak, aby zamiast bloku `finally` używać instrukcji `try` z zasobami.

6. Zmień poprzednie ćwiczenie tak, aby nie przechwytywać już `IOException`. Dodaj zamiast tego klauzulę `throws`.

7. Wyjaśnij użycie `NullPointerException`: kiedy występuje, jak go unikać i jak zgłosić wyjątek tego typu. Sprawdź, jak `Optional` i `@NotNull` pomagają zapobiegać jego występowaniu.

8. Każdy system zarządzania bazą danych (DBMS) udostępnia własne, zwykle odmienne kody błędów i wyjątków występujących podczas wykonywania instrukcji SQL. Utwórz obiekt dostępu do danych (DAO) dla wybranej encji z metodą wstawiającą ją do dowolnego DBMS. Przechwyć `SQLException` w przypadku naruszenia klucza głównego (próby wstawienia zduplikowanego klucza) i wyświetl komunikat o błędzie.

9. Rozszerz poprzednie ćwiczenie, aby obsługiwało komunikat dla wybranej bazy oraz innych popularnych relacyjnych baz danych (maksymalnie trzy różne bazy). Pamiętaj, że każda baza ma własne kody błędów. Zbadaj także, jak frameworki mapowania obiektowo-relacyjnego rozwiązują ten problem, ułatwiając pracę programisty.

10. Rozszerz poprzednie ćwiczenie, tworząc wyjątek `DuplicateKeyException`. Zamiast jedynie przechwytywać `SQLException` i wyświetlać komunikat, przechwyć pierwotny wyjątek i zgłoś `DuplicateKeyException`, gdy nastąpi naruszenie klucza głównego. Utwórz klasę przykładową, która tworzy DAO, wywołuje metodę wstawiania i przechwytuje wyjątek zduplikowanego klucza.

---

*Artykuł opracowano na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) autorstwa Eduardo Kessler Piveta.*
