---
layout: post
title: "Ejercicios de tratamiento de excepciones en Java"
date: 2026-11-18
lang: es
translation_id: exercicios-excecoes-java
permalink: /es/java-exception-handling-exercises/
share_text: >-
  Diez ejercicios de Java abordan ArithmeticException, conversión de entradas, FileReader, try con recursos, throws y excepciones de base de datos.
---

Los siguientes ejercicios tratan la captura, propagación y creación de excepciones en Java. Cada enunciado puede entenderse por sí solo; las dependencias entre ejercicios se indican expresamente.

1. Escriba un programa que lea dos números enteros y divida el primero por el segundo. Trate la `ArithmeticException` que puede ocurrir si el segundo número es cero (división por cero).

2. Cree una clase utilitaria llamada `Util` con un método estático llamado `readInteger(String prompt)`. El método muestra la `String` llamada `prompt` y lee una `String` de la entrada estándar. Después convierte la entrada en un `Integer`. Si la conversión no es posible, capture la excepción, muestre un mensaje de error y solicite otro número. Cree una clase de ejemplo que utilice el método `readInteger` de `Util`.

3. Cree otro método estático llamado `readInteger` en la clase `Util` del ejercicio anterior:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Cree una excepción llamada `OutOfRangeException`. Implemente el método como en el ejercicio anterior, añadiendo comprobaciones de los límites inferior y superior. Si se supera alguno de ellos, lance una `OutOfRangeException`. Cree una clase de ejemplo que ilustre el método y la excepción propuesta.

4. Escriba un programa que utilice un `FileReader` para leer cualquier archivo (guarde el nombre en una variable `String` o léalo de la entrada estándar) y mostrar su contenido. Capture las `IOException` que se produzcan. Cierre el `FileReader` en un bloque `finally`.

5. Modifique el ejercicio anterior para utilizar `try` con recursos en lugar de un bloque `finally`.

6. Modifique el ejercicio anterior para que ya no se capturen las `IOException`. Añada una cláusula `throws` en su lugar.

7. Explique el uso de `NullPointerException`: cuándo ocurre, cómo evitarla y cómo lanzar una excepción de este tipo. Investigue el uso de `Optional` y `@NotNull` para evitar que se produzca.

8. Cada sistema gestor de bases de datos (SGBD) proporciona sus propios códigos, normalmente distintos, para los errores y excepciones que pueden ocurrir al ejecutar sentencias SQL. Cree un objeto de acceso a datos (DAO) para una entidad de su elección, con un método que la inserte en cualquier SGBD. Capture una `SQLException` cuando ocurra una infracción de clave primaria (un intento de insertar una clave duplicada) y muestre un mensaje de error.

9. Amplíe el ejercicio anterior para tratar el mensaje correspondiente a la base de datos elegida y a otras bases de datos relacionales de uso frecuente (limite la solución a tres bases de datos distintas). Recuerde que cada una tiene sus propios códigos de error. Investigue también cómo resuelven este problema los frameworks de mapeo objeto-relacional, facilitando el trabajo del desarrollador.

10. Amplíe el ejercicio anterior creando una excepción llamada `DuplicateKeyException`. En lugar de limitarse a capturar la `SQLException` y mostrar un mensaje, capture la excepción original y lance una `DuplicateKeyException` cuando se produzca una infracción de clave primaria. Cree una clase de ejemplo que instancie el DAO, llame al método de inserción y capture la excepción de clave duplicada.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
