---
layout: post
title: "Consulter les étudiants avec ResultSet"
date: 2026-11-19
lang: fr
translation_id: consultando-alunos-resultset-java
permalink: /fr/listing-students-with-resultset-in-java/
share_text: >-
  Statement et ResultSet parcourent les étudiants triés par numéro d’inscription.
---

`Statement` représente la requête SQL et `ResultSet` les lignes renvoyées par `executeQuery`. Cet extrait de `DBExample` utilise `c`, connexion ouverte à `academic`, et la table `student(enrollment_number, name)`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

Le curseur du `ResultSet` se trouve d’abord avant la première ligne. `next()` avance d’une ligne et renvoie `true` tant qu’il reste des résultats. `getInt("enrollment_number")` lit le numéro et `getString("name")` le nom de la ligne courante. `ORDER BY enrollment_number` fixe l’ordre. Le programme complet ferme le résultat, l’instruction et la connexion.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
