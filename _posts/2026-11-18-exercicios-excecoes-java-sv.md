---
layout: post
title: "Övningar i undantagshantering i Java"
date: 2026-11-18
lang: sv
translation_id: exercicios-excecoes-java
permalink: /sv/java-exception-handling-exercises/
share_text: >-
  Tio Javaövningar behandlar ArithmeticException, inmatningskonvertering, FileReader, try-with-resources, throws och databasundantag.
---

Följande övningar handlar om att fånga, vidarebefordra och skapa undantag i Java. Varje uppgift kan förstås utifrån sin egen beskrivning; beroenden mellan övningarna anges uttryckligen.

1. Skriv ett program som läser två heltal och dividerar det första med det andra. Hantera det `ArithmeticException` som kan uppstå om det andra talet är noll (division med noll).

2. Skapa en hjälpklass `Util` med en statisk metod `readInteger(String prompt)`. Metoden visar strängen `prompt` och läser en `String` från standardinmatningen. Därefter omvandlas inmatningen till en `Integer`. Om omvandlingen misslyckas ska undantaget fångas, ett felmeddelande visas och ett nytt tal begäras. Skapa en exempelklass som använder metoden `readInteger` i `Util`.

3. Skapa ytterligare en statisk metod `readInteger` i klassen `Util` från föregående övning:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Skapa ett undantag med namnet `OutOfRangeException`. Implementera metoden som i föregående övning, men kontrollera även den nedre och övre gränsen. Kasta `OutOfRangeException` om någon gräns överskrids. Skapa en exempelklass som visar metoden och undantaget.

4. Skriv ett program som använder `FileReader` för att läsa en valfri fil (lagra filnamnet i en `String`-variabel eller läs det från standardinmatningen) och visar innehållet. Fånga eventuella `IOException`. Stäng `FileReader` i ett `finally`-block.

5. Ändra föregående övning så att try-with-resources används i stället för ett `finally`-block.

6. Ändra föregående övning så att `IOException` inte längre fångas. Lägg i stället till en `throws`-sats.

7. Förklara användningen av `NullPointerException`: när det uppstår, hur det kan undvikas och hur ett sådant undantag kastas. Undersök hur `Optional` och `@NotNull` kan bidra till att förhindra det.

8. Varje databashanteringssystem (DBMS) har egna, vanligen olika felkoder för problem som kan uppstå vid körning av SQL-satser. Skapa ett dataåtkomstobjekt (DAO) för en valfri entitet, med en metod som infogar den i ett valfritt DBMS. Fånga ett `SQLException` vid en överträdelse av primärnyckeln (försök att infoga en dubblett) och visa ett felmeddelande.

9. Utöka föregående övning så att meddelandet hanteras både för den valda databasen och för andra vanliga relationsdatabaser (högst tre olika databaser). Varje databas har egna felkoder. Undersök också hur ramverk för objektrelationell mappning hanterar problemet och underlättar utvecklarens arbete.

10. Utöka föregående övning genom att skapa ett undantag `DuplicateKeyException`. Fånga det ursprungliga `SQLException` och kasta ett `DuplicateKeyException` vid en primärnyckelöverträdelse i stället för att bara visa ett meddelande. Skapa en exempelklass som instansierar DAO-objektet, anropar infogningsmetoden och fångar undantaget för dubblettnyckeln.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
