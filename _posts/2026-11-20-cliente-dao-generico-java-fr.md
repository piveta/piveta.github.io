---
layout: post
title: "Le client reste inchangé après l'héritage du DAO"
date: 2026-11-20
lang: fr
translation_id: cliente-dao-generico-java
permalink: /fr/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample utilise les mêmes méthodes lorsque StudentDAO hérite de AbstractDAO<Student>.
---

Le livre montre deux versions de `StudentDAO` : la première rassemble tout le JDBC, la seconde hérite de l'infrastructure commune de `AbstractDAO<Student>`. Les méthodes `findAll`, `delete`, `insert` et `update` restent disponibles. `DBExample` n'a donc pas besoin de changer.

Voici la liste du client reproduite pour la version avec héritage, avec noms et messages anglais :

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

Comme auparavant, le programme supprime les enregistrements existants, insère Maria, Pedro et João, liste les lignes, modifie le nom du numéro 1 et liste à nouveau. Le type de `dao` est déduit de `new StudentDAO()`.

Dans cette seconde présentation, le livre omet l'importation statique `import static java.lang.IO.println;`, présente dans la première. La méthode auxiliaire `displayList` utilise `IO::println`.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [Utiliser StudentDAO depuis DBExample](/fr/using-studentdao-from-dbexample/)
- [StudentDAO hérite de AbstractDAO<Student>](/fr/studentdao-extending-abstractdao-student/)
- [Exercices sur DAO, héritage et accès aux données](/fr/exercises-on-dao-inheritance-and-data-access/)

En anglais: [Version anglaise](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
