---
layout: post
title: "Modificar un estudiante con JDBC"
date: 2026-11-19
lang: es
translation_id: alterando-alunos-jdbc-java
permalink: /es/updating-a-students-name-with-jdbc/
share_text: >-
  Un UPDATE parametrizado cambia el nombre del estudiante con matrícula 1.
---

El ejemplo modifica una fila de `student` en la base `academic`. La condición `WHERE enrollment_number = ?` selecciona al estudiante por su clave primaria. Aquí `c` es una conexión JDBC y `p` es la variable `PreparedStatement` usada antes en `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Los índices siguen el orden de los signos `?`: la posición 1 es el nombre nuevo y la 2 es la matrícula. Por ello `setInt(2, 1)` identifica la fila y `setString(1, "Maria da Silva")` establece el nombre. La SQL equivalente es:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Si existe la matrícula 1, el registro pasa de `1 - Maria` a `1 - Maria da Silva`. Si no existe, ninguna fila cambia. El programa completo vuelve a listar los estudiantes después de la modificación.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
