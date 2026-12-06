---
layout: post
title: "El cliente permanece igual después de la herencia del DAO"
date: 2026-11-20
lang: es
translation_id: cliente-dao-generico-java
permalink: /es/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample conserva sus llamadas cuando StudentDAO pasa a heredar de AbstractDAO<Student>.
---

El libro presenta dos versiones de `StudentDAO`: la primera contiene toda la lógica JDBC; la segunda hereda la infraestructura común de `AbstractDAO<Student>`. Los métodos públicos `findAll`, `delete`, `insert` y `update` siguen disponibles, de modo que `DBExample` no necesita cambiar.

La lista del cliente repetida para la versión con herencia, con los nombres en inglés, es:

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

Como antes, el programa elimina los registros previos, inserta a Maria, Pedro y João, enumera los estudiantes, cambia el nombre del número 1 y vuelve a enumerarlos. El tipo de `dao` se infiere de `new StudentDAO()`; el cliente no depende de la jerarquía interna.

En esta repetición, el libro omite la importación estática `import static java.lang.IO.println;` que sí aparece en la primera lista. El método auxiliar `displayList` utiliza `IO::println`.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [Usar StudentDAO desde DBExample](/es/using-studentdao-from-dbexample/)
- [StudentDAO hereda de AbstractDAO<Student>](/es/studentdao-extending-abstractdao-student/)
- [Ejercicios de DAO, herencia y acceso a datos](/es/exercises-on-dao-inheritance-and-data-access/)

En inglés: [Versión en inglés](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
