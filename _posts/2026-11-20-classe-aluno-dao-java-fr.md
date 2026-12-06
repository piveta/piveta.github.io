---
layout: post
title: "La classe Student dans l'exemple DAO"
date: 2026-11-20
lang: fr
translation_id: classe-aluno-dao-java
permalink: /fr/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student conserve le numéro d'inscription et le nom ; StudentDAO gère la persistance.
---

Chaque ligne de `student(enrollment_number, name)` correspond à un objet `Student`. Le numéro d'inscription est la clé primaire. La classe Java représente ces valeurs sans effectuer elle-même les opérations JDBC.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagramme de classes du livre avec StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagramme de classes du livre avec StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais.</figcaption>
</figure>

Voici la classe du livre, dont les identifiants et commentaires sont adaptés en anglais :

```java
public class Student {
    // Attributes
    private Integer enrollmentNumber;
    private String name;
    // Constructor
    public Student(Integer enrollmentNumber, String name) {
        setEnrollmentNumber(enrollmentNumber);
        setName(name);
    }
    // Accessor and mutator methods
    public Integer getEnrollmentNumber() {
        return enrollmentNumber;
    }
    public void setEnrollmentNumber(Integer enrollmentNumber) {
        this.enrollmentNumber = enrollmentNumber;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    // Override of toString
    @Override
    public final String toString() {
        return getEnrollmentNumber() + " - " + getName();
    }
} 
```

Le constructeur reçoit le numéro et le nom et les affecte par les méthodes d'écriture. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName` et `setName` lisent ou modifient les champs. `toString()` renvoie « numéro - nom ». `StudentDAO` utilise les accesseurs pour renseigner le SQL et construit des objets `Student` à partir des lignes de `ResultSet`. Le livre évoque aussi la possibilité d'un `record`, mais conserve ici une classe.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [Le patron DAO pour accéder aux données en Java](/fr/the-dao-pattern-for-data-access-in-java/)
- [Créer StudentDAO avec les opérations CRUD](/fr/building-studentdao-with-crud-operations/)

En anglais: [Version anglaise](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
