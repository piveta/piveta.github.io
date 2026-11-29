---
layout: post
title: "Consultar estudiantes con ResultSet"
date: 2026-11-19
lang: es
translation_id: consultando-alunos-resultset-java
permalink: /es/listing-students-with-resultset-in-java/
share_text: >-
  Statement y ResultSet recorren los estudiantes ordenados por número de matrícula.
---

En la consulta JDBC, `Statement` representa la sentencia SQL y `ResultSet` contiene las filas devueltas por `executeQuery`. El fragmento forma parte de `DBExample`; `c` es la conexión abierta a la base `academic` y `student` tiene las columnas `enrollment_number` y `name`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

El cursor del `ResultSet` comienza antes de la primera fila. Cada llamada a `next()` avanza y devuelve `true` mientras haya resultados. `getInt("enrollment_number")` lee la matrícula y `getString("name")` lee el nombre de la fila actual. `ORDER BY enrollment_number` determina el orden; el programa completo cierra el resultado, la sentencia y la conexión.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
