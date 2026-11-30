---
layout: post
title: "Modificare uno studente con JDBC"
date: 2026-11-19
lang: it
translation_id: alterando-alunos-jdbc-java
permalink: /it/updating-a-students-name-with-jdbc/
share_text: >-
  Un UPDATE parametrizzato cambia il nome associato al numero di iscrizione 1.
---

L’esempio modifica una riga di `student` nel database `academic`. `WHERE enrollment_number = ?` sceglie lo studente tramite la chiave primaria. `c` è la connessione JDBC e `p` la variabile `PreparedStatement` già usata in `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Gli indici seguono l’ordine dei `?`: la posizione 1 è il nuovo nome, la 2 è il numero di iscrizione. `setInt(2, 1)` individua la riga e `setString(1, "Maria da Silva")` imposta il nome. L’istruzione SQL corrispondente è:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Se esiste il numero 1, `1 - Maria` diventa `1 - Maria da Silva`. In caso contrario, nessuna riga cambia. Il programma completo elenca nuovamente gli studenti dopo la modifica.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
