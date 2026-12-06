---
layout: post
title: "Ejercicios de acceso a datos con Java"
date: 2026-11-19
lang: es
translation_id: exercicios-acesso-dados-java
permalink: /es/java-data-access-exercises/
share_text: >-
  Diez ejercicios sobre PostgreSQL, búsqueda, eliminación, excepciones, recursos y organización del programa.
---

Estos ejercicios parten del programa `DBExample`, que accede por JDBC a la base `academic` y a la tabla `student(enrollment_number, name)`. El programa inserta, consulta, modifica y elimina estudiantes. Realice las siguientes ampliaciones:

1. Instale PostgreSQL u otra base relacional e implemente el ejemplo, incluida la creación de la base.
2. Busque estudiantes por número de matrícula.
3. Permita eliminar un estudiante específico en vez de todos.
4. Permita buscar estudiantes por nombre.
5. Genere automáticamente la matrícula, por ejemplo mediante una *sequence*; consulte la documentación del SGBD.
6. Haga que `main` trate las excepciones en lugar de propagarlas.
7. Estudie try-with-resources para no cerrar manualmente `Connection`, `Statement`, `PreparedStatement` y `ResultSet`.
8. Separe la lista completa de estudiantes en una función de `DBExample`.
9. Separe también las demás operaciones en métodos de `DBExample`.
10. Cree un menú para seleccionar inserción, modificación, eliminación, listado y otras operaciones.

Los ejercicios modifican el programa usado como punto de partida; el código mostrado en los ejemplos conserva su comportamiento.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
