---
layout: post
title: "Usar StudentDAO desde DBExample"
date: 2026-11-20
lang: es
translation_id: cliente-aluno-dao-java
permalink: /es/using-studentdao-from-dbexample/
share_text: >-
  DBExample elimina registros anteriores, inserta tres estudiantes, los enumera y cambia un nombre.
---

`DBExample` utiliza `StudentDAO` como cliente. Llama a `findAll`, `delete`, `insert` y `update` sin ejecutar SQL ni abrir conexiones. Los objetos `Student` contienen número de matrícula y nombre.

La clase del libro, con nombres y mensajes traducidos al inglés, es:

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

Primero elimina los alumnos existentes para poder repetir el ejemplo. Después inserta a Maria, Pedro y João, muestra la lista, cambia a «Maria da Silva» el nombre asociado al número 1 y vuelve a mostrarla. El método auxiliar `displayList` imprime un mensaje y recorre un `Iterable<?>` con `IO::println`.

El libro presenta esta salida, traducida al inglés:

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

En este ejemplo pequeño, presentación y reglas de negocio permanecen en el cliente. Lo esencial es que el cliente depende de los métodos públicos del DAO, no de los detalles de la persistencia.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [Crear StudentDAO con operaciones CRUD](/es/building-studentdao-with-crud-operations/)
- [El cliente permanece igual después de la herencia del DAO](/es/the-client-stays-the-same-after-dao-inheritance/)

En inglés: [Versión en inglés](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
