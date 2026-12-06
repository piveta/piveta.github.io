---
layout: post
title: "Usare StudentDAO da DBExample"
date: 2026-11-20
lang: it
translation_id: cliente-aluno-dao-java
permalink: /it/using-studentdao-from-dbexample/
share_text: >-
  DBExample elimina le righe precedenti, inserisce tre studenti, li elenca e modifica un nome.
---

`DBExample` è client di `StudentDAO`. Chiama `findAll`, `delete`, `insert` e `update` senza eseguire SQL o aprire connessioni JDBC direttamente. Gli oggetti `Student` contengono numero di matricola e nome.

La classe del libro, con nomi e messaggi tradotti in inglese, è:

```java
import static java.lang.IO.println;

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

Il programma elimina prima i record esistenti per poter essere eseguito più volte. Inserisce quindi Maria, Pedro e João, mostra la lista, cambia in «Maria da Silva» il nome relativo al numero 1 e mostra di nuovo la lista. Il metodo ausiliario `displayList` stampa un messaggio e percorre un `Iterable<?>` tramite `IO::println`.

L'output presentato nel libro, qui tradotto in inglese, è:

```text
Deleting all students...
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
```

Il punto centrale è la dipendenza del client dai metodi pubblici del DAO anziché dall'organizzazione interna della persistenza.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [Creare StudentDAO con operazioni CRUD](/it/building-studentdao-with-crud-operations/)
- [Il client resta invariato dopo l'ereditarietà del DAO](/it/the-client-stays-the-same-after-dao-inheritance/)

In inglese: [Versione inglese](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
