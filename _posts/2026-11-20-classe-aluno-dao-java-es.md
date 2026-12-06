---
layout: post
title: "La clase Student en el ejemplo DAO"
date: 2026-11-20
lang: es
translation_id: classe-aluno-dao-java
permalink: /es/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student conserva el número de matrícula y el nombre; StudentDAO se ocupa de la persistencia.
---

Cada fila de `student(enrollment_number, name)` corresponde a un objeto `Student`. El número de matrícula es la clave primaria. La clase Java representa esos datos sin incluir operaciones JDBC.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagrama de clases del libro con StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagrama de clases del libro con StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés.</figcaption>
</figure>

El código del libro, con identificadores y comentarios adaptados al inglés, es:

```java
public class Student {
    // Attributes
    private Integer enrollmentNumber;
    private String name;
    // Constructor
    public Student(Integer enrollmentNumber, String name) {
        setEnrollmentNumber(enrollmentNumber);
        setName(name);
    }
    // Accessor and mutator methods
    public Integer getEnrollmentNumber() {
        return enrollmentNumber;
    }
    public void setEnrollmentNumber(Integer enrollmentNumber) {
        this.enrollmentNumber = enrollmentNumber;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    // Override of toString
    @Override
    public final String toString() {
        return getEnrollmentNumber() + " - " + getName();
    }
} 
```

El constructor recibe número y nombre y los asigna mediante los métodos de escritura. Los métodos `getEnrollmentNumber`, `setEnrollmentNumber`, `getName` y `setName` permiten consultar o cambiar los campos. `toString()` devuelve la forma «número - nombre». `StudentDAO` usa esos métodos al preparar parámetros SQL y crea objetos `Student` a partir de `ResultSet`. El libro señala que también podría utilizarse un `record`, aunque este ejemplo conserva la clase.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [El patrón DAO para acceder a datos con Java](/es/the-dao-pattern-for-data-access-in-java/)
- [Crear StudentDAO con operaciones CRUD](/es/building-studentdao-with-crud-operations/)

En inglés: [Versión en inglés](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
