---
layout: post
title: "Exercices d’accès aux données avec Java"
date: 2026-11-19
lang: fr
translation_id: exercicios-acesso-dados-java
permalink: /fr/java-data-access-exercises/
share_text: >-
  Dix exercices sur PostgreSQL, les recherches, suppressions, exceptions et ressources JDBC.
---

Les exercices partent de `DBExample`, programme JDBC qui accède à `academic` et à `student(enrollment_number, name)`. Il insère, consulte, modifie et supprime des étudiants. Effectuez les extensions suivantes :

1. Installez PostgreSQL ou une autre base relationnelle et réalisez l’exemple, y compris la création de la base.
2. Recherchez les étudiants par numéro d’inscription.
3. Permettez la suppression d’un étudiant précis plutôt que de tous.
4. Ajoutez une recherche par nom.
5. Faites générer le numéro automatiquement, par exemple par une *sequence* ; consultez la documentation du SGBD.
6. Faites traiter les exceptions par `main` plutôt que de simplement les propager.
7. Étudiez try-with-resources afin d’éviter la fermeture manuelle de `Connection`, `Statement`, `PreparedStatement` et `ResultSet`.
8. Placez l’affichage de tous les étudiants dans une fonction de `DBExample`.
9. Placez également les autres opérations dans des méthodes de `DBExample`.
10. Créez un menu pour choisir insertion, modification, suppression, affichage et autres opérations.

Ces exercices prolongent le programme initial ; le comportement du code présenté dans les exemples reste le même.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
