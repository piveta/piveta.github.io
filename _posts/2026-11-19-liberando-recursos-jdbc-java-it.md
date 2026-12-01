---
layout: post
title: "Chiudere le risorse JDBC in Java"
date: 2026-12-01
lang: it
translation_id: liberando-recursos-jdbc-java
permalink: /it/closing-jdbc-resources-in-java/
share_text: >-
  L’esempio chiude esplicitamente ResultSet, Statement, PreparedStatement e Connection con close.
---

Un’operazione JDBC può lasciare aperti una connessione, istruzioni e un insieme di risultati. Alla fine di `DBExample`, le variabili `rs`, `s`, `p` e `c` sono chiuse esplicitamente in quest’ordine:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Queste interfacce implementano `AutoCloseable` direttamente o tramite ereditarietà. Il codice conserva le chiamate manuali dell’esempio. `main` dichiara `throws SQLException`; anche `close()` può lanciare tale eccezione. Se tutte le operazioni terminano normalmente, l’output tradotto è:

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

Mostra gli studenti inseriti, il nuovo elenco dopo la modifica del nome di Maria e il messaggio di eliminazione. Il libro propone try-with-resources come esercizio, senza modificare il codice riprodotto qui.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
