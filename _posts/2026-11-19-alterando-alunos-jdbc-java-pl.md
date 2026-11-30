---
layout: post
title: "Zmiana nazwy studenta przez JDBC"
date: 2026-11-19
lang: pl
translation_id: alterando-alunos-jdbc-java
permalink: /pl/updating-a-students-name-with-jdbc/
share_text: >-
  Parametryzowane UPDATE zmienia nazwę dla numeru 1.
---

Przykład zmienia wiersz w `student` w bazie `academic`. `WHERE enrollment_number = ?` wybiera studenta po kluczu głównym. `c` jest połączeniem JDBC, a `p` zmienną `PreparedStatement` używaną wcześniej w `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Numery parametrów wynikają z kolejności znaków `?`: pozycja 1 to nowa nazwa, pozycja 2 to numer. `setInt(2, 1)` wskazuje wiersz, a `setString(1, "Maria da Silva")` ustawia nazwę. Odpowiedni SQL wygląda tak:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Jeśli numer 1 istnieje, `1 - Maria` zmienia się na `1 - Maria da Silva`; w przeciwnym razie żaden wiersz się nie zmienia. Pełny program ponownie wyświetla studentów.

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
