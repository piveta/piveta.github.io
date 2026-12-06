---
layout: post
title: "Utiliser StudentDAO depuis DBExample"
date: 2026-11-20
lang: fr
translation_id: cliente-aluno-dao-java
permalink: /fr/using-studentdao-from-dbexample/
share_text: >-
  DBExample supprime les anciennes lignes, insère trois étudiants, les liste et change un nom.
---

`DBExample` est client de `StudentDAO`. Il appelle `findAll`, `delete`, `insert` et `update` sans exécuter directement du SQL ni ouvrir de connexion JDBC. Les objets `Student` contiennent numéro d'inscription et nom.

Voici la classe du livre avec noms et messages adaptés en anglais :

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

Le programme efface d'abord les enregistrements existants pour pouvoir être relancé. Il insère ensuite Maria, Pedro et João, affiche la liste, change le nom associé au numéro 1 en « Maria da Silva » et affiche de nouveau la liste. La méthode auxiliaire `displayList` affiche un message et parcourt un `Iterable<?>` avec `IO::println`.

La sortie présentée par le livre, traduite ici en anglais, est :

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

L'essentiel est que le client dépende des méthodes publiques du DAO, et non de l'organisation interne de la persistance.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [Créer StudentDAO avec les opérations CRUD](/fr/building-studentdao-with-crud-operations/)
- [Le client reste inchangé après l'héritage du DAO](/fr/the-client-stays-the-same-after-dao-inheritance/)

En anglais: [Version anglaise](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
