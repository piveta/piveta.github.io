---
layout: post
title: "Un record para la conexión JDBC"
date: 2026-11-20
lang: es
translation_id: dados-conexao-record-java
permalink: /es/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData reúne la URL, el usuario y la contraseña fijos del ejemplo PostgreSQL.
---

Para abrir una conexión JDBC se necesitan la dirección de la base, un usuario y una contraseña. El libro reúne esos valores en el `record` llamado aquí `ConnectionData`. Un record proporciona automáticamente componentes privados, accesores y las implementaciones de `equals`, `hashCode` y `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagrama de clases del libro con StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagrama de clases del libro con StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés.</figcaption>
</figure>

El código, con el nombre de la base y los identificadores traducidos al inglés, es:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

El constructor sin argumentos utiliza la base `academic` en `localhost:5432`, con usuario y contraseña `postgres`. El DAO llama a `server()`, `user()` y `password()` antes de `DriverManager.getConnection`. Son valores fijos del ejemplo didáctico; la instalación local debe aceptarlos para ejecutar el programa sin cambios.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [Crear StudentDAO con operaciones CRUD](/es/building-studentdao-with-crud-operations/)
- [AbstractDAO: una superclase genérica de acceso a datos](/es/abstractdao-a-generic-data-access-superclass/)

En inglés: [Versión en inglés](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
