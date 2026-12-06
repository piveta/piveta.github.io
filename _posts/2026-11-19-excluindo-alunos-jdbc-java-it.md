---
layout: post
title: "Eliminare studenti con JDBC"
date: 2026-12-05
lang: it
translation_id: excluindo-alunos-jdbc-java
permalink: /it/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate cancella tutte le righe di student nell’esempio.
---

Dopo inserimenti, consultazioni e modifiche, `DBExample` elimina **tutti** i record di `student`. `s` è uno `Statement` creato dalla connessione. `executeUpdate` esegue il comando e restituisce il numero di righe interessate.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

Il comando SQL eseguito è:

```sql
delete from student
```

Senza `WHERE`, vengono cancellate tutte le righe, ma la tabella rimane. Il libro propone come esercizio l’eliminazione di un solo studente tramite il numero di iscrizione; tale modifica non compare nel codice qui riportato.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
