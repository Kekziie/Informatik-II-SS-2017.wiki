# Arrays
* Felder (arrays) sind Beispiele für Datenstrukturen
* ein Array ist ein Container; enthält
  - festgelegte Anzahl von Werten
  - eines definierten Typs
* Elemente sind durchnummeriert
* Arrays dienen zur Darstellung/ Verarbeitung z.B. von Listen

### Struktur
* nummerierte Liste fester Größe bestehend aus Elementen gleichen Typs
* Zugriff durch ganzzahligen Indizes beginnend bei 0
* Index implizit -> braucht keinen Speicher

## Deklaration, Erzeugung und Initialisierung
### 1. Deklaration

    <datentyp>[] <Variable-Name>;

Erläuterung:
* deklariert mit eckigen Klammern nach dem Datentyp
* Array-Deklaration bestehend aus 2 Teilen:
  - Datentyp
  - Name des Arrays
* unmittelbar nach der Deklaration kann noch nicht auf die Array-Variable zugegriffen werden
  -> Datenfeld mit fester Länge muss noch im Speicher erzeugt werden

Beispiel:
    
    int[]    arrayOfInt;
    String[] wordList;
    float[]  prices; 

### 2. Erzeugung
Reservieren des notwendigen Speichers (Festlegen der Länge)

    <Array-Variable> = new <Datentyp>[<Laenge>];

Erläuterung:
* Erzeugung mittels Operator new

    
### 3. Zugriff auf Elemente

    <Variablen-Name> [<Indes-Wert>]

Erläuterung:
* Nummerierung der Elemente:
  - beginnt bei 0
  - endet bei Array-Länge -1
* <Indes-Wert: kann auch komplexer Ausdruck sein (Ergebnis davon muss ganzzahliger Wert sein)

Beispiel:

    float[] prices;

    ...
    float price = prices[3]    // lesender Zugriff

    int a = 2;
    price = prices[4 * a +7];  // komplexer Ausdruck als Index

    prices[5] = 2.3f           // Zuweisung eines Wertes