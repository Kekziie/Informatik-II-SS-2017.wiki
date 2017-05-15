## Bezeichner
### Namen (identifier) für Datenobjekte
* frei gewählte (sinnvolle) Bezeichnungen für Elemente/ Dinge (Variablennamen, Namen für Konstanten Klassen, Methoden, ...)
* Zugriff auf Elemente erfolgt durch ihre Namen
* Java-Bezeichner bestehen aus:
  - Buchstaben
  - Ziffern
  - Sonderzeichen _ und $
  - Beispiele: Person, $3, _1, meineVariable, ergebnis_wert, z55, ...
  - Gegenbeispiel: 3_i, 12_buch, class, ...
  - einige reservierte Wörter die nicht als Bezeichner verwendet werden können (z.B. if, while, do, ...)

## Daten und Variablen
* Variablen sind Behälter für Werte
  - können im Verlauf eines Programmes enstehen/ verschwinden
* Behälter dienen zur Ablage von Daten eines bestimmten Typs
* Variablen müssen stets deklariert werden
  - es ensteht ein "Behälter" mit Name und Typ

### Verwendung/ Zuweisung von Daten
* (Programm-) Variablen besitzen stets einen Wert
* Zuweisung: <Variable> = <Ausdruck>;
* Bedeutung von =: Ausdruck auf der rechten Seite wird der Variablen auf der linken Seite zugewiesen

### Beispiele

    int i;
    i = 8;
    i = 15;
    i = i + 3;

Deklaration von Variablen

    int     index;
    String  name;
    boolean isGreen;
    double  price;

Wertzuweisungen

    index   = 5;
    name    = "Peter";
    isGreen = false;
    price   = 3.5;

## Typen
* Datentypen legen mögliche Werte einer Variablen fest
* Variablen müssen deklariert werden: 
  - Namen
  - Datentyp

### Festlegung der Variablen
    <Datentyp> <Variablen-Name>;

<Datentyp>: Einschränkung einer Variable durch ihren Wertebereich, sowie der möglichen Operationen

<Variablen-Namen>: bestehen aus Folge von Buchstaben,Ziffern und Sonderzeichen (siehe: Java Erste Schritte - Programme)

Beispiele:

    int     meineZahl;
    String  Nachname;
    boolean isRed;

### Typisierung
* Variablen in Java können nur Daten eines bestimmten Typs speichern
  - strenge Typisierung der Sprache
* Java kennt so genannte einfache Typen (primitve types):
  - byte, short, int, long: für ganze Zahlen
  - float, double: für Gleitkommazahlen
  - char: Zeichen aus einem Zeichensatz (unicode)
  - boolean: logische Werte (true, false)
* unterschiedliche Datentypen legen Operationen fest
* verschieden (Unter-)Typen legen fest, wie viel Speicher für eine Variable reserviert wird

### Deklaration
einzelne oder auch mehrere Variablen vom selben Typ deklariert:

    <Datentyp> variable1;
    <Datentyp> variable2;

    <Datentyp> variable1, variable2;

Deklarationen können sich über mehrere Zeilen erstrecken (können auch Kommentare enthalten)

    <Datentyp> variable1, // Funktion der Variable1
               variable2; // Funktion der Variable2

**Variablen müssen initialisiert werden -> Anfangswert zugewiesen bekommen**









