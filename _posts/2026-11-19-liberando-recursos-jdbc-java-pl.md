---
layout: post
title: "Zamykanie zasobów JDBC w Javie"
date: 2026-12-01
lang: pl
translation_id: liberando-recursos-jdbc-java
permalink: /pl/closing-jdbc-resources-in-java/
share_text: >-
  ResultSet, Statement, PreparedStatement i Connection są jawnie zamykane przez close.
---

Operacja JDBC może pozostawić otwarte połączenie, instrukcje i wynik. Na końcu `DBExample` zmienne `rs`, `s`, `p` i `c` są jawnie zamykane w tej kolejności:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Te interfejsy implementują `AutoCloseable` bezpośrednio lub pośrednio. Kod zachowuje ręczne wywołania `close()`. `main` deklaruje `throws SQLException`; samo zamykanie również może zgłosić taki wyjątek. Po prawidłowym przebiegu angielski wynik programu jest następujący:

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

Widać wstawionych studentów, nową listę po zmianie nazwy Marii i komunikat o usuwaniu. Książka proponuje try-with-resources jako ćwiczenie.

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
