---
layout: post
title: "Cerrar recursos JDBC en Java"
date: 2026-12-01
lang: es
translation_id: liberando-recursos-jdbc-java
permalink: /es/closing-jdbc-resources-in-java/
share_text: >-
  El ejemplo cierra ResultSet, Statement, PreparedStatement y Connection mediante close.
---

Una operación JDBC puede mantener abiertos una conexión, sentencias y un conjunto de resultados. Al final de `DBExample`, las variables `rs`, `s`, `p` y `c` se cierran explícitamente, en ese orden:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Estas interfaces implementan `AutoCloseable`, directamente o por herencia. El código conserva las llamadas manuales del ejemplo. `main` declara `throws SQLException`; incluso `close()` puede lanzar esa excepción. Si todas las operaciones se completan normalmente, la salida traducida es:

```text
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student...
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
Deleting all students...    
```

La salida muestra los estudiantes insertados, la nueva lista tras cambiar el nombre de Maria y el mensaje de eliminación. El libro propone estudiar try-with-resources como ejercicio, sin cambiar el código reproducido aquí.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
