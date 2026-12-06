---
layout: post
title: "Übungen zur Ausnahmebehandlung in Java"
date: 2026-11-18
lang: de
translation_id: exercicios-excecoes-java
permalink: /de/java-exception-handling-exercises/
share_text: >-
  Zehn Java-Übungen behandeln ArithmeticException, Eingabekonvertierung, FileReader, try mit Ressourcen, throws und Datenbankausnahmen.
---

Die folgenden Übungen behandeln das Abfangen, Weitergeben und Erzeugen von Ausnahmen in Java. Jede Aufgabe ist für sich verständlich; Abhängigkeiten zwischen Übungen werden ausdrücklich genannt.

1. Schreiben Sie ein Programm, das zwei ganze Zahlen einliest und die erste durch die zweite teilt. Behandeln Sie die `ArithmeticException`, die auftreten kann, wenn die zweite Zahl null ist (Division durch null).

2. Erstellen Sie eine Hilfsklasse namens `Util` mit einer statischen Methode `readInteger(String prompt)`. Die Methode zeigt die `String`-Variable `prompt` an und liest einen `String` von der Standardeingabe. Anschließend wandelt sie die Eingabe in einen `Integer` um. Falls die Umwandlung nicht möglich ist, fangen Sie die Ausnahme ab, zeigen Sie eine Fehlermeldung an und fordern Sie eine neue Zahl an. Erstellen Sie eine Beispielklasse, die `readInteger` aus `Util` verwendet.

3. Erstellen Sie in der Klasse `Util` aus der vorigen Übung eine weitere statische Methode namens `readInteger`:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Erstellen Sie eine Ausnahme namens `OutOfRangeException`. Implementieren Sie die Methode wie in der vorigen Übung und prüfen Sie zusätzlich die untere und obere Grenze. Wenn eine Grenze überschritten wird, lösen Sie eine `OutOfRangeException` aus. Erstellen Sie eine Beispielklasse, die die Methode und die vorgeschlagene Ausnahme verwendet.

4. Schreiben Sie ein Programm, das mit einem `FileReader` eine beliebige Datei liest (speichern Sie den Dateinamen in einer `String`-Variablen oder lesen Sie ihn von der Standardeingabe) und ihren Inhalt anzeigt. Fangen Sie auftretende `IOException`-Ausnahmen ab. Schließen Sie den `FileReader` in einem `finally`-Block.

5. Ändern Sie die vorige Übung so, dass statt eines `finally`-Blocks `try` mit Ressourcen verwendet wird.

6. Ändern Sie die vorige Übung so, dass `IOException` nicht mehr abgefangen wird. Fügen Sie stattdessen eine `throws`-Klausel hinzu.

7. Erklären Sie die Verwendung von `NullPointerException`: Wann tritt sie auf, wie lässt sie sich vermeiden und wie löst man eine solche Ausnahme aus? Untersuchen Sie, wie `Optional` und `@NotNull` ihr Auftreten verhindern können.

8. Jedes Datenbankmanagementsystem (DBMS) liefert eigene, meist unterschiedliche Codes für Fehler und Ausnahmen, die bei der Ausführung von SQL-Anweisungen auftreten können. Erstellen Sie ein Datenzugriffsobjekt (DAO) für eine Entität Ihrer Wahl mit einer Methode, die diese in ein beliebiges DBMS einfügt. Fangen Sie eine `SQLException` bei einer Primärschlüsselverletzung (dem Versuch, einen doppelten Schlüssel einzufügen) ab und zeigen Sie eine Fehlermeldung an.

9. Erweitern Sie die vorige Übung so, dass die Meldung sowohl für die gewählte Datenbank als auch für weitere häufig verwendete relationale Datenbanken behandelt wird (höchstens drei verschiedene Datenbanken). Beachten Sie, dass jede Datenbank eigene Fehlercodes hat. Untersuchen Sie außerdem, wie objektrelationale Mapping-Frameworks dieses Problem lösen und Entwicklern die Arbeit erleichtern.

10. Erweitern Sie die vorige Übung um eine Ausnahme namens `DuplicateKeyException`. Statt die `SQLException` nur abzufangen und eine Meldung anzuzeigen, fangen Sie die ursprüngliche Ausnahme ab und lösen bei einer Primärschlüsselverletzung eine `DuplicateKeyException` aus. Erstellen Sie eine Beispielklasse, die das DAO instanziiert, die Einfügemethode aufruft und die Ausnahme für einen doppelten Schlüssel abfängt.

---

*Dieser Artikel basiert auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
