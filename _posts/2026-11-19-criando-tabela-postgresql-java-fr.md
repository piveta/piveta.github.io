---
layout: post
title: "Créer la table des étudiants dans PostgreSQL"
date: 2026-12-04
lang: fr
translation_id: criando-tabela-postgresql-java
permalink: /fr/creating-the-student-table-in-postgresql/
share_text: >-
  Création locale en SQL de la base academic et de la table student utilisées par l’exemple anglais.
---

La version anglaise de l’exemple utilise PostgreSQL et la base `academic`. La table `student` possède deux colonnes obligatoires : `enrollment_number`, entier qui identifie chaque étudiant, et `name`, texte d’au plus 100 caractères. Le numéro d’inscription est la clé primaire.

Connectez-vous à une base administrative du serveur PostgreSQL local et exécutez :

```sql
CREATE DATABASE academic;
```

Connectez-vous ensuite à `academic` et créez la table :

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` interdit les numéros nuls ou répétés ; `NOT NULL` impose un nom. Les identifiants SQL restent en anglais comme dans le code Java. Pour exécuter le programme, PostgreSQL doit fonctionner sur `localhost:5432` et le projet doit disposer du pilote JDBC PostgreSQL. Le nom d’utilisateur et le mot de passe de cet exemple sont tous deux `postgres`.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
