---
layout: post
title: "JDBC-Ressourcen in Java schließen"
date: 2026-12-01
lang: de
translation_id: liberando-recursos-jdbc-java
permalink: /de/closing-jdbc-resources-in-java/
share_text: >-
  Das Beispiel schließt ResultSet, Statement, PreparedStatement und Connection ausdrücklich mit close.
---

Eine JDBC-Operation kann eine Verbindung, Anweisungen und eine Ergebnismenge offen halten. Am Ende von `DBExample` werden die Variablen `rs`, `s`, `p` und `c` in dieser Reihenfolge ausdrücklich geschlossen:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Diese Schnittstellen implementieren `AutoCloseable` direkt oder indirekt. Der Code behält die manuellen Aufrufe des Beispiels bei. `main` deklariert `throws SQLException`; auch `close()` kann eine solche Ausnahme auslösen. Wenn alle Operationen normal ablaufen, lautet die übersetzte Ausgabe:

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

Sie zeigt die eingefügten Studierenden, die neue Liste nach Marias Namensänderung und die Meldung zur Löschung. Das Buch behandelt try-with-resources als Übung; der hier wiedergegebene Code bleibt dabei unverändert.

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
