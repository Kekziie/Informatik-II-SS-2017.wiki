### Wortlängen und Speicherung von Variablen
Speicherplatz für eine Variable wird **vor** der Ausführung der ersten Anweisung reserviert

**Wichtig**: Der Compiler muss wissen, wie viel Speicherplatz reserviert werden muss!

Konsequenz: Jede Variable hat eine feste Anzahl von Speicherstellen, die durch den ihren Typ festgelegt wird.

## Ganze Zahlen
Wertebereich für ganze Zahlen
* byte [-128 ... 127]
* short [-32768 ... 32767]
* int [-2.147.483.648 ... 2.147.483.647]
* long [-2^63 ... 2^63 -1]

## Arithmetische Operationen und Wertebereiche
**Vorsicht**: Arithmetische Operationen dürfen den Wertebereich des Datentyps nicht überschreiten

Konsequenzen:
* Programmabbruch
* Variable enthält falschen Wert

Folgerung: Datentyp entsprechend wählen und Formeln eventuell umformen

### Negative Zahlen
Anzahl darstellbarer Zahlen beschränkt (abhängig von Wortlänge)

Vorzeichenbit: 
* erstes Bit ("most significant bit") als Vorzeichen 
  - 0 -> positiv
  - 1 -> negativ
* Probleme:
  - es existieren 2 Darstellungen für Null, also 2 unterschiedliche Bitfolgen als Code für eine Zahl
  - Addier-/ Subtrahierwerk notwendig -> kein Algorithmus zur Darstellung einer Subtraktion per Addition
  - Logik erforderlich zur Erkennung von Addition oder Subtraktion

Einer-Komplement:
* komplementäre Darstellung
  - einzelne Bits werden invertiert: 0->1; 1->0
* Problem: 
  - 2 Repräsentanten für Null

Zweier-Komplement:
* Konvertierung und Addition mit 1
* Eigenschaften:
  - eindeutige Repräsentation von Null

## Gleitkommazahlen

