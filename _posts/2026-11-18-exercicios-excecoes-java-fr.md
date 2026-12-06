---
layout: post
title: "Exercices sur la gestion des exceptions en Java"
date: 2026-11-18
lang: fr
translation_id: exercicios-excecoes-java
permalink: /fr/java-exception-handling-exercises/
share_text: >-
  Dix exercices Java portent sur ArithmeticException, la conversion des entrées, FileReader, try avec ressources, throws et les exceptions de base de données.
---

Les exercices suivants portent sur l’interception, la propagation et la création d’exceptions en Java. Chaque énoncé se comprend indépendamment ; les dépendances entre exercices sont précisées.

1. Écrivez un programme qui lit deux entiers et divise le premier par le second. Traitez l’`ArithmeticException` qui peut se produire si le second nombre vaut zéro (division par zéro).

2. Créez une classe utilitaire nommée `Util` avec une méthode statique `readInteger(String prompt)`. La méthode affiche la `String` nommée `prompt` et lit une `String` depuis l’entrée standard. Elle convertit ensuite cette entrée en `Integer`. Si la conversion est impossible, interceptez l’exception, affichez un message d’erreur et demandez un autre nombre. Créez une classe d’exemple qui utilise `readInteger` de `Util`.

3. Créez une autre méthode statique `readInteger` dans la classe `Util` de l’exercice précédent :

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Créez une exception nommée `OutOfRangeException`. Implémentez la méthode comme dans l’exercice précédent, en ajoutant la vérification des bornes inférieure et supérieure. Si l’une de ces bornes est dépassée, levez une `OutOfRangeException`. Créez une classe d’exemple illustrant la méthode et cette exception.

4. Écrivez un programme qui utilise un `FileReader` pour lire un fichier quelconque (conservez son nom dans une variable `String` ou lisez-le depuis l’entrée standard) et afficher son contenu. Interceptez les `IOException` éventuelles. Fermez le `FileReader` dans un bloc `finally`.

5. Modifiez l’exercice précédent afin d’utiliser `try` avec ressources plutôt qu’un bloc `finally`.

6. Modifiez l’exercice précédent pour que les `IOException` ne soient plus interceptées. Ajoutez à la place une clause `throws`.

7. Expliquez l’utilisation de `NullPointerException` : quand se produit-elle, comment l’éviter et comment lever une exception de ce type ? Étudiez l’utilisation de `Optional` et de `@NotNull` pour éviter qu’elle ne se produise.

8. Chaque système de gestion de base de données (SGBD) fournit ses propres codes, généralement différents, pour les erreurs et exceptions qui peuvent survenir lors de l’exécution d’instructions SQL. Créez un objet d’accès aux données (DAO) pour une entité de votre choix, avec une méthode qui l’insère dans n’importe quel SGBD. Interceptez une `SQLException` en cas de violation de clé primaire (tentative d’insertion d’une clé dupliquée) et affichez un message d’erreur.

9. Étendez l’exercice précédent afin de traiter le message pour la base de données choisie et pour d’autres bases de données relationnelles courantes (limitez la solution à trois bases distinctes). Chaque base possède ses propres codes d’erreur. Étudiez également la manière dont les frameworks de mappage objet-relationnel gèrent ce problème et facilitent le travail des développeurs.

10. Étendez l’exercice précédent en créant une exception `DuplicateKeyException`. Au lieu de simplement intercepter la `SQLException` et d’afficher un message, interceptez l’exception d’origine et levez une `DuplicateKeyException` lorsqu’une violation de clé primaire se produit. Créez une classe d’exemple qui instancie le DAO, appelle la méthode d’insertion et intercepte l’exception de clé dupliquée.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
