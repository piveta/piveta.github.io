---
layout: post
title: "Modifier un étudiant avec JDBC"
date: 2026-11-19
lang: fr
translation_id: alterando-alunos-jdbc-java
permalink: /fr/updating-a-students-name-with-jdbc/
share_text: >-
  Un UPDATE paramétré change le nom associé au numéro d’inscription 1.
---

L’exemple modifie une ligne de `student` dans `academic`. `WHERE enrollment_number = ?` choisit l’étudiant par sa clé primaire. `c` est la connexion et `p` la variable `PreparedStatement` déjà utilisée dans `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Les positions suivent l’ordre des `?` : 1 pour le nouveau nom, 2 pour le numéro d’inscription. `setInt(2, 1)` choisit la ligne et `setString(1, "Maria da Silva")` définit le nom. L’instruction SQL correspondante est :

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Si le numéro 1 existe, `1 - Maria` devient `1 - Maria da Silva`. Sinon, aucune ligne n’est modifiée. Le programme complet affiche de nouveau les étudiants après cette opération.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
