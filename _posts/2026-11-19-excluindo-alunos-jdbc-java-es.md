---
layout: post
title: "Eliminar estudiantes con JDBC"
date: 2026-12-05
lang: es
translation_id: excluindo-alunos-jdbc-java
permalink: /es/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate elimina todas las filas de student en el ejemplo.
---

Después de las inserciones, consultas y modificaciones, `DBExample` elimina **todos** los registros de la tabla `student`. La variable `s` es un `Statement` creado a partir de la conexión. `executeUpdate` ejecuta el comando y devuelve el número de filas afectadas.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

El comando SQL ejecutado es:

```sql
delete from student
```

Al no tener `WHERE`, elimina todas las filas, no un solo estudiante. La definición de la tabla permanece. El libro propone como ejercicio una eliminación individual por matrícula; esa modificación no forma parte de este ejemplo.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
