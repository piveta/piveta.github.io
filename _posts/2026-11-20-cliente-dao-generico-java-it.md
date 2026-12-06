---
layout: post
title: "Il client resta invariato dopo l'ereditarietà del DAO"
date: 2026-11-20
lang: it
translation_id: cliente-dao-generico-java
permalink: /it/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample conserva le stesse chiamate quando StudentDAO eredita da AbstractDAO<Student>.
---

Il libro presenta due versioni di `StudentDAO`: la prima include tutta la logica JDBC, mentre la seconda eredita l'infrastruttura comune da `AbstractDAO<Student>`. I metodi `findAll`, `delete`, `insert` e `update` rimangono disponibili; `DBExample` non deve cambiare.

Questo è il client ripresentato per la versione con ereditarietà, con nomi e messaggi inglesi:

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

Come prima, il programma elimina i record già presenti, inserisce Maria, Pedro e João, elenca le righe, modifica il nome del numero 1 e le elenca di nuovo. Il tipo di `dao` è dedotto da `new StudentDAO()`.

In questa seconda presentazione il libro omette l'import statico `import static java.lang.IO.println;`, presente nella prima. Il metodo ausiliario `displayList` usa `IO::println`.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [Usare StudentDAO da DBExample](/it/using-studentdao-from-dbexample/)
- [StudentDAO eredita da AbstractDAO<Student>](/it/studentdao-extending-abstractdao-student/)
- [Esercizi su DAO, ereditarietà e accesso ai dati](/it/exercises-on-dao-inheritance-and-data-access/)

In inglese: [Versione inglese](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
