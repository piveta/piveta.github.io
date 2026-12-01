---
layout: post
title: "Fermer les ressources JDBC en Java"
date: 2026-12-01
lang: fr
translation_id: liberando-recursos-jdbc-java
permalink: /fr/closing-jdbc-resources-in-java/
share_text: >-
  ResultSet, Statement, PreparedStatement et Connection sont fermés explicitement avec close.
---

Une opération JDBC peut garder ouverts une connexion, des instructions et un jeu de résultats. À la fin de `DBExample`, `rs`, `s`, `p` et `c` sont fermés explicitement dans cet ordre :

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Ces interfaces implémentent `AutoCloseable` directement ou indirectement. Le code conserve les appels manuels. `main` déclare `throws SQLException` ; même `close()` peut lancer cette exception. Lorsque toutes les opérations réussissent, la sortie traduite est :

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

Elle montre les étudiants insérés, la liste après le changement de nom de Maria et le message de suppression. Le livre propose try-with-resources comme exercice, sans modifier le code reproduit ici.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
