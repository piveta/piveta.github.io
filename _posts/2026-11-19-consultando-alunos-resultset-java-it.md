---
layout: post
title: "Consultare studenti con ResultSet"
date: 2026-11-19
lang: it
translation_id: consultando-alunos-resultset-java
permalink: /it/listing-students-with-resultset-in-java/
share_text: >-
  Statement e ResultSet scorrono le righe ordinate per numero di iscrizione.
---

`Statement` rappresenta l’istruzione SQL e `ResultSet` le righe restituite da `executeQuery`. Il frammento appartiene a `DBExample`: `c` è la connessione aperta a `academic`, mentre `student` ha le colonne `enrollment_number` e `name`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

Il cursore di `ResultSet` parte prima della prima riga. `next()` avanza e restituisce `true` finché esistono altri risultati. `getInt("enrollment_number")` legge il numero di iscrizione e `getString("name")` il nome della riga corrente. `ORDER BY enrollment_number` stabilisce l’ordine. Il programma completo chiude risultato, istruzione e connessione.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
