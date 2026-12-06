---
layout: post
title: "Exercices sur DAO, héritage et accès aux données"
date: 2026-11-20
lang: fr
translation_id: exercicios-dao-java
permalink: /fr/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Dix exercices sur les clés générées, les exceptions, les requêtes, les interfaces DAO et de nouvelles entités.
---

Les exercices partent de `Student`, `StudentDAO`, `ConnectionData` et `DBExample`, avec `student(enrollment_number, name)` dans `academic`. Dans la version générale, `StudentDAO` hérite de `AbstractDAO<Student>`.

1. Faites générer le numéro d'inscription par la base, par exemple avec une *sequence*, et faites renvoyer par `insert` l'objet avec sa clé.
2. Étudiez le traitement d'une violation de clé primaire lorsque le numéro existe déjà.
3. Ajoutez à `DBExample` un menu pour les opérations principales de la table.
4. Écrivez des méthodes de recherche par numéro et par sous-chaîne du nom.
5. Permettez aux clients tels que `DBExample` de capturer et traiter les exceptions au lieu de seulement afficher leur trace.
6. Étudiez comment `JDBCTemplate` de Spring peut simplifier JDBC.
7. Créez avec `JdbcClient` de Spring un exemple pour la même table et comparez-le au chapitre.
8. Remplacez `AbstractDAO` par une interface DAO avec des méthodes `default`, implémentée par `StudentDAO`.
9. Étendez `AbstractDAO` aux enseignants, disciplines et groupes. Adaptez la base et représentez ces entités et les étudiants par des records.
10. Créez un menu interactif pour les opérations de l'exercice précédent.

Ces tâches prolongent le programme d'exemple sans modifier les listes de code des autres articles.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [Créer StudentDAO avec les opérations CRUD](/fr/building-studentdao-with-crud-operations/)
- [StudentDAO hérite de AbstractDAO<Student>](/fr/studentdao-extending-abstractdao-student/)
- [Références sur DAO et l'accès aux données](/fr/dao-and-data-access-references/)

En anglais: [Version anglaise](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
