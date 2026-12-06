---
layout: post
title: "Un record pour les données de connexion JDBC"
date: 2026-11-20
lang: fr
translation_id: dados-conexao-record-java
permalink: /fr/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData regroupe l'URL, l'utilisateur et le mot de passe fixes de l'exemple PostgreSQL.
---

Pour ouvrir une connexion JDBC, le DAO a besoin de l'adresse de la base, d'un utilisateur et d'un mot de passe. Le livre place ces valeurs dans un `record`, nommé ici `ConnectionData`. Un record fournit automatiquement ses composants, ses accesseurs ainsi que `equals`, `hashCode` et `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagramme de classes du livre avec StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagramme de classes du livre avec StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais.</figcaption>
</figure>

Le code, avec les identifiants et le nom de base traduits en anglais, est :

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

Le constructeur sans argument utilise la base `academic` sur `localhost:5432`, avec `postgres` comme utilisateur et mot de passe. Le DAO lit `server()`, `user()` et `password()` avant d'appeler `DriverManager.getConnection`. Ces valeurs fixes appartiennent à l'exemple pédagogique ; PostgreSQL doit être configuré en conséquence pour l'exécuter tel quel.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [Créer StudentDAO avec les opérations CRUD](/fr/building-studentdao-with-crud-operations/)
- [AbstractDAO : une superclasse générique d'accès aux données](/fr/abstractdao-a-generic-data-access-superclass/)

En anglais: [Version anglaise](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
