---
layout: post
title: "La classe Student nell'esempio DAO"
date: 2026-11-20
lang: it
translation_id: classe-aluno-dao-java
permalink: /it/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student conserva numero di matricola e nome; StudentDAO gestisce la persistenza.
---

Ogni riga di `student(enrollment_number, name)` corrisponde a un oggetto `Student`. Il numero di matricola è la chiave primaria. La classe Java rappresenta quei valori senza svolgere operazioni JDBC.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagramma delle classi del libro con StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagramma delle classi del libro con StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese.</figcaption>
</figure>

La classe del libro, con identificatori e commenti adattati all'inglese, è:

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

Il costruttore riceve numero e nome e li assegna tramite i setter. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName` e `setName` leggono o modificano i campi. `toString()` restituisce «numero - nome». `StudentDAO` usa i getter per i parametri SQL e costruisce oggetti `Student` dalle righe di `ResultSet`. Il libro osserva che si potrebbe usare anche un `record`, ma qui mantiene una classe.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [Il pattern DAO per l'accesso ai dati in Java](/it/the-dao-pattern-for-data-access-in-java/)
- [Creare StudentDAO con operazioni CRUD](/it/building-studentdao-with-crud-operations/)

In inglese: [Versione inglese](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
