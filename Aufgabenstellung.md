AP2 - Tutorium
# Aufgabe 1
## Aufgabe 1.1) 
### Aufgaben 1.1.a)
Erstellen Sie eine Datenstruktur Adresse, mit der Sie Angaben über eine Adresse speichern
können. Anforderungen:
- Die Datenstruktur muss mindestens folgende Eigenschaften besitzen:
    - `strasse`
    - `hausnummer`
    - `plz`
    - `ort`

### Aufgaben 1.1.b)
Fügen Sie folgende Methoden zur Klasse `Adresse` hinzu:
    - `static boolean istGleicherOrt(Adresse adresse1, Adresse adresse2)`
        —> _liefert true zurück, wenn Ort und PLZ gleich sind_
    - `String getBriefkopf()`
        —> _liefert die komplette Adresse als String zurück. Beispiel: "Steinmüllerallee 1, 51643 Gummersbach"_

### Aufgaben 1.1.c)
Erzeugen Sie mindestens zwei Objekte der Klasse `Adresse`. 

z.B. `Adresse a1 = new Adresse(„Martin-Straße“, 5, „51645“, „Gummersbach“);`

### Aufgaben 1.1.d)
Rufen Sie die implementierten Methoden der Klasse `Adresse` jeweils mindestens einmal auf.

## 1.2) 
### Aufgaben 1.2.a)
Erstellen Sie eine Datenstruktur Person, mit der Sie Angaben über eine Person speichern
können. Anforderungen:
- Die Datenstruktur muss mindestens folgende Eigenschaften besitzen:
    - `vorname`
    - `nachname`
    - `alter`
    - `groesse` (in cm)
    - `adresse`

Die Eigenschaften sollen soweit wie möglich durch den private Modifizikator geschützt werden.
Stellen Sie entsprechende Zugriffsmethoden bereit.

### Aufgaben 1.2.b)
Erstellen Sie einen Konstruktor in dem die Eigenschaften `vorname`, `nachname`, `alter`, `groesse` und `adresse` gesetzt werden. 

### Aufgaben 1.2.c)
Erstellen Sie zusätzlich einen weiteren Konstruktor in dem statt dem `alter` das Geburtsjahr übergeben wird. Errechnen Sie anschließend das Alter anhand des Geburtsdatum.

### Aufgaben 1.2.d)

- Fügen Sie die folgenden Methoden zur Klasse `Person` hinzu:
    - `boolean istAelterAls (Person p)` —> _liefert true, wenn Alter größer ist als Alter von p_ 
    - `String getVollenNamen()` —> _liefert den Vor- und Nachnamen in einem String zurück_
    - `double groessenunterschiedZu (Person p)` —> _liefert den absoluten Größenunterschied zwischen der Person und p_
    - `boolean wohnenImGleichenOrt (Person p)` —> _liefert true zurück, wenn die Adresse im gleichen Ort ist_

### Aufgaben 1.2.e)
Erzeugen Sie mindestens zwei Objekte dieser Klasse

z.B. `Person Paul = new Person („Paul“, „Peters“, 26, 1,80, a2);`

### Aufgaben 1.2.f)
Wenden Sie alle Methoden der Klasse `Person` einmal an. 