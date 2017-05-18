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
* <Array-Variable>: Zeigervariable
* <Laenge>: kann auch komplexer Ausdruck sein mit Ergebnis: ganze Zahl
  - Arrays mit Länge 0 sind möglich

Beispiel:

    int laenge = 10;
    int[]    a;
    String[] s;

    a = new int[5];
    s = new String[laenge * 5 + 1];

Hinweis: Typen müssen paarweise übereinstimmen!
    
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

fehlerhafter Zugriff:
* zulässiger ganzzahliger Index: 0 <= Index-Wert < Array-Länge
* bei Zugriff auf unzulässigem Index -> Programmabbruch mit Fehlermeldung

### Länge eines Arrays
gespeichert in Instanzvariable length

Beispiel:

    int[] a = new int[5];    // Array mit Länge 5 angelegt
    int laenge = a.length;

    a[laenge - 1] = 2;      // OK
    a[laenge]     = 15;     // liefert Laufzeitfehler
