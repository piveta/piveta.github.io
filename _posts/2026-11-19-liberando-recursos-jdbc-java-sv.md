---
layout: post
title: "Stänga JDBC-resurser i Java"
date: 2026-12-01
lang: sv
translation_id: liberando-recursos-jdbc-java
permalink: /sv/closing-jdbc-resources-in-java/
share_text: >-
  ResultSet, Statement, PreparedStatement och Connection stängs uttryckligen med close.
---

En JDBC-operation kan hålla anslutning, satser och resultat öppna. I slutet av `DBExample` stängs `rs`, `s`, `p` och `c` uttryckligen i denna ordning:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Gränssnitten implementerar `AutoCloseable` direkt eller indirekt. Koden behåller exemplets manuella `close()`-anrop. `main` deklarerar `throws SQLException`, och även `close()` kan kasta detta undantag. Vid normal körning blir den engelska utskriften:

```text
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student...
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
Deleting all students...    
```

Den visar de infogade studenterna, den nya listan efter Marias namnändring och meddelandet om borttagning. Boken tar upp try-with-resources som en övning.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
