---
layout: post
title: "Crear la tabla de estudiantes en PostgreSQL"
date: 2026-12-04
lang: es
translation_id: criando-tabela-postgresql-java
permalink: /es/creating-the-student-table-in-postgresql/
share_text: >-
  SQL local para crear la base academic y la tabla student del ejemplo en inglés.
---

La versión inglesa del ejemplo utiliza PostgreSQL y una base de datos llamada `academic`. La tabla `student` tiene dos columnas obligatorias: `enrollment_number`, un entero que identifica de forma única a cada estudiante, y `name`, una cadena de hasta 100 caracteres. El número de matrícula es la clave primaria.

Para preparar la base en un servidor PostgreSQL local, conéctese primero a una base administrativa y ejecute:

```sql
CREATE DATABASE academic;
```

Después conéctese a `academic` y cree la tabla:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` impide matrículas nulas o repetidas y `NOT NULL` exige un nombre. Los identificadores SQL permanecen en inglés, igual que en el código Java que acompaña a esta versión. Para ejecutar el programa, PostgreSQL debe estar disponible en `localhost:5432` y el proyecto debe incluir su controlador JDBC. El ejemplo utiliza el usuario y la contraseña fijos `postgres` y `postgres`.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
