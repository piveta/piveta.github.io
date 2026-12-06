---
layout: post
title: "Der Client bleibt nach der DAO-Vererbung gleich"
date: 2026-11-20
lang: de
translation_id: cliente-dao-generico-java
permalink: /de/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample verwendet dieselben Methoden, nachdem StudentDAO von AbstractDAO<Student> erbt.
---

Das Buch zeigt zwei Versionen von `StudentDAO`: zuerst mit sämtlicher JDBC-Logik in einer Klasse, danach mit einer gemeinsamen Superklasse `AbstractDAO<Student>`. Für den Client bleiben `findAll`, `delete`, `insert` und `update` verfügbar; `DBExample` muss daher nicht geändert werden.

Die erneut gezeigte Client-Implementierung mit englischen Namen und Meldungen lautet:

```java
public class DBExample {
    public static void main(String[] args) {
        var dao = new StudentDAO();
        println("Deleting all students...");
        for (var student : dao.findAll())
            dao.delete(student);
        println("Inserting students...");
        dao.insert(new Student(1, "Maria"));
        dao.insert(new Student(2, "Pedro"));
        dao.insert(new Student(3, "João"));
        displayList("Listing students...", dao.findAll());
        println("Updating a student...");
        dao.update(new Student(1, "Maria da Silva"));
        displayList("Listing students...", dao.findAll());
    }
    // Helper method - displayList
    private static void displayList(String message, Iterable<?> items) {
        println(message);
        items.forEach(IO::println);
    }
}
```

Wie zuvor löscht das Programm alte Datensätze, fügt Maria, Pedro und João ein, listet sie auf, ändert den Namen zur Matrikelnummer 1 und listet erneut auf. Der Typ von `dao` wird aus `new StudentDAO()` abgeleitet.

In dieser Wiederholung fehlt im Buch der zuvor gezeigte statische Import `import static java.lang.IO.println;`. Die Hilfsmethode `displayList` verwendet `IO::println`.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [StudentDAO aus DBExample verwenden](/de/using-studentdao-from-dbexample/)
- [StudentDAO erbt von AbstractDAO<Student>](/de/studentdao-extending-abstractdao-student/)
- [Übungen zu DAO, Vererbung und Datenzugriff](/de/exercises-on-dao-inheritance-and-data-access/)

Auf Englisch: [Englische Fassung](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
