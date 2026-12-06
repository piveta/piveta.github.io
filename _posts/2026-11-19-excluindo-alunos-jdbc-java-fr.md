---
layout: post
title: "Supprimer des étudiants avec JDBC"
date: 2026-12-05
lang: fr
translation_id: excluindo-alunos-jdbc-java
permalink: /fr/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate efface toutes les lignes de student dans l’exemple.
---

Après les insertions, consultations et modifications, `DBExample` supprime **toutes** les lignes de `student`. `s` est un `Statement` issu de la connexion. `executeUpdate` exécute la commande et renvoie le nombre de lignes touchées.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

La commande SQL exécutée est :

```sql
delete from student
```

Sans clause `WHERE`, toutes les lignes sont effacées, mais la table subsiste. Le livre propose comme exercice de supprimer un seul étudiant à partir de son numéro ; ce changement n’apparaît pas dans le code ci-dessus.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
