---
layout: post
title: "Ejercicios de DAO, herencia y acceso a datos"
date: 2026-11-20
lang: es
translation_id: exercicios-dao-java
permalink: /es/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Diez ejercicios sobre claves generadas, excepciones, consultas, interfaces DAO y nuevas entidades.
---

Los ejercicios parten de `Student`, `StudentDAO`, `ConnectionData` y `DBExample`. El DAO utiliza `student(enrollment_number, name)` en la base `academic`; la versión general hace que `StudentDAO` extienda `AbstractDAO<Student>`.

1. Permita que la base genere automáticamente el número de matrícula, por ejemplo mediante una *sequence*, y haga que `insert` devuelva el objeto con la clave generada.
2. Estudie cómo tratar una infracción de clave primaria cuando ya existe ese número de matrícula.
3. Añada a `DBExample` un menú para las operaciones básicas de la tabla.
4. Cree métodos para buscar un estudiante por número y para buscar nombres que contengan una subcadena dada.
5. Modifique las clases para que clientes como `DBExample` puedan capturar y tratar excepciones en lugar de limitarse a mostrar el *stack trace*.
6. Investigue cómo `JDBCTemplate` de Spring puede simplificar JDBC.
7. Estudie `JdbcClient` de Spring y construya un ejemplo para la misma tabla; compárelo con el capítulo.
8. Sustituya `AbstractDAO` por una interfaz DAO con métodos `default` para la funcionalidad común; haga que `StudentDAO` la implemente.
9. Amplíe `AbstractDAO` para profesores, asignaturas y clases. Adapte la base y utilice records para esas entidades y los estudiantes.
10. Cree un menú interactivo para las operaciones del ejercicio anterior.

Estas tareas amplían el programa de ejemplo; no modifican las listas de código de los demás artículos.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [Crear StudentDAO con operaciones CRUD](/es/building-studentdao-with-crud-operations/)
- [StudentDAO hereda de AbstractDAO<Student>](/es/studentdao-extending-abstractdao-student/)
- [Referencias sobre DAO y acceso a datos](/es/dao-and-data-access-references/)

En inglés: [Versión en inglés](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
