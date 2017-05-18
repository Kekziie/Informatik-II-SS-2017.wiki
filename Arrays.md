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
### Deklaration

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

### Erzeugung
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
    
### Zugriff auf Elemente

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

### Varianten für Generierung/ Initialisierung
* bei Erzeugung wird den einzelnen Elementen der Standardwert des Datentyps zugewiesen
* verschiedene Formen der Generierung möglich

Beispiel:

    String[] s = new String[5];  // Erzeugung eines Arrays bei der Deklaration der Array Variable

    int[] primes = { 2, 3, 5, 7, 11};  // Erzeugung durch Angabe der Elementenmenge in geschweiften Klammern {}
                                       // Werte können beliebige Konstanten, Variablen oder beliebige Ausdrücke sein
                                       // Länge wird automatisch ermittelt
    int[] prime = new int[] { 2, 3, 5, 7, 11}; 

### Referenz-/ Zeigervariable
* bei Deklaration einer Variable vom Array Typ wird nur eine Referenz auf das Datenobjekt festgelegt
* durch Operator new wird Speicherplatz für das Feld angefordert/ reserviert
  - Element erhalten zunächst einen Initialwert (wenn keine Werte explizit durch eine Initialisierung zugewiesen wurden)
* mit einer expliziten Initialisierung werden Werte an Feldelemente zugewiesen
* Initialisierung müssen gleichzeitig mit Deklaration oder Generierung durch den Konstruktor erfolgen

Beispiel:

    int[] binom;
    binom = new int[] {1, 4, 6, 4, 1};

oder

    int[] binom = {1, 4, 6, 4, 1};

Verhalten der Referenz für Array und für normale Variablen identisch:

 -> Sie sind nach der ersten Zuweisung verwendbar

Beispiel:

    int[] list;
    int arg,
        len;

    len = list.length;  // ergibt Compiler-Fehler: list existiert nicht

    list = new int[3]
    list[0] = arg;      // ergibt Compiler-Fehler: arg besitzt keinen Wert
                          
Verweis auf Speicherstellen
* eine Array-Variable enthält nicht das Array selbst, sondern nur einen Verweis auf eine Stelle im Speicher, an der sich das eigentliche Array befindet
  - Array-Variable hat immer eine feste Größe
  - Array selbst kann mit beliebiger Größe angelegt werden
  - Arrays können nicht dynamisch wachsen
* Referenzvariablen: Variablen, die einen Zeiger auf ein Objekt enthalten

### Zuweisungen

    int[] list = new int[7];

    list [5] = 12;
------
    int[] list;
    int[] b = new int[12];

    list = b; 

Erläuterung:
* mit Array-Variable list existiert ein Zeiger auf ein Array mit 7 Elementen
* an das 6. Element des Arrays wird der Wert 12 zugewiesen
---------
* Zuweisung einer Array Variable an eine andere Array-Variable
 -> beide Variablen verweisen auf dasselbe Array Objekt

## Arrays mit Schleifen
### Arrays und for-Schleife

    <Datentyp>[] arr = new <Datentyp>[<Integer-Ausdruck>];

    ...          // notwendige Initialisierung
    for (int i = 0; i < arr.length; i++) { 
    ...         // Verarbeitung des Elements arr[i]
    }

schematischer Ablauf:
* Index-Variable wird mit 0 initialisiert
  - Arrays beginnen stets mit Index 0
  - Array-Variable wird hier mit arr bezeichnet
* Array hat feste Länge
  - mit Instanzvariable .length abgelesen
* letztes Element des Array steht an Position arr.length - 1
* Elemente des Arrays werden nacheinander sequentiell durchlaufen

### Standardberechnungen von Arrays
Summation von Elementen (Addition aller Werte in einem Array)

    double sum = 0;
    for (int i = 0; i < arr.length; i++) { 
       sum = sum + arr[i];
    }

Zählen von Elementen (zählen aller Elemente mit negativen Wert -> wenn neg. Wert auf Null setzen)

    int count = 0;
    for (int i = 0; i < arr.length; i++) { 
       if (arr[i] < 0.0) {
          arr[i] = 0.0;
          count++;
       }
    }

Zählen von Elementen (zählen aller Paare benachbarter Elemente mit gleichem Wert)

    int count = 0;
    for (int i = 0; i < arr.length; i++) { 
        if (arr[i] == arr[i+1]) {
           count++;
        }
    }

Finden des größten Elements

    double maxVal = arr[0];
    for (int i = 0; i < arr.length; i++) { 
       if (arr[i] > maxVal)
          maxVal = arr[i];
    }

Kopieren eines Arrays

    double[] B = new double[arr.length];
    for (int i = 0; i < arr.length; i++) { 
        B[i] = arr[i];
    }
-----------------------------
    double[] B = new double[arr.length];
    System.arraycopy(arr, 0, B, 0, arr.length);

Hinweis: Java biete eine vordefinierte Funktion, die in der Klasse System deklariert ist und für beliebigen Objekte deren Element kopiert.

    public static void arraycopy (Object sourceArray, int SourceStartIndex, 
                                  Object destArray, int destStartIndex, int count)

### for-each Schleifen für Arrays