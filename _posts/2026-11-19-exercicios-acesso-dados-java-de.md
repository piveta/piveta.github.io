---
layout: post
title: "Übungen zum Datenzugriff mit Java"
date: 2026-11-19
lang: de
translation_id: exercicios-acesso-dados-java
permalink: /de/java-data-access-exercises/
share_text: >-
  Zehn Aufgaben zu PostgreSQL, Suche, Löschung, Ausnahmen, Ressourcen und Programmstruktur.
---

Die Übungen gehen vom Programm `DBExample` aus. Es greift über JDBC auf `academic` und `student(enrollment_number, name)` zu und fügt Studierende ein, fragt sie ab, ändert und löscht sie. Erweitern Sie es wie folgt:

1. Installieren Sie PostgreSQL oder eine andere relationale Datenbank und setzen Sie das Beispiel einschließlich der Datenbankanlage um.
2. Suchen Sie Studierende anhand ihrer Matrikelnummer.
3. Löschen Sie gezielt einen Studierenden statt aller Datensätze.
4. Suchen Sie Studierende anhand ihres Namens.
5. Lassen Sie die Matrikelnummer automatisch erzeugen, etwa mit einer *Sequence*; lesen Sie dazu die Dokumentation des DBMS.
6. Behandeln Sie Ausnahmen in `main`, statt sie nur weiterzugeben.
7. Untersuchen Sie try-with-resources, um `Connection`, `Statement`, `PreparedStatement` und `ResultSet` nicht manuell schließen zu müssen.
8. Lagern Sie die vollständige Liste der Studierenden in eine Funktion von `DBExample` aus.
9. Lagern Sie auch die übrigen Operationen in Methoden von `DBExample` aus.
10. Erstellen Sie ein Menü für Einfügen, Ändern, Löschen, Auflisten und weitere Operationen.

Diese Aufgaben erweitern das Ausgangsprogramm; der abgedruckte Beispielcode wird dadurch nicht geändert.

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
