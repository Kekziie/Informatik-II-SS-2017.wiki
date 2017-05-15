# Bewachte Anweisungen - switch-Anweisungen
    switch (<Ausdruck>) {
       case <Konstante-1>:
          <Anweisungen-1>
          break;
       case <Konstante-2>:
          <Anweisungen-2>
          break;
       ...    // weitere case-Marken
       case <Konstante-N>:
          <Anweisungen-N>
          break;

     [optional: 
        default:
          <Anweisungen - (N+1)>]
    }

* bewachte Anweisungen ermöglichen die Auswahl von Anweisungsfolgen aus einer Menge von Alternativen

### Ausführung
* Wert von <Ausdruck>: 
  - ganzzahliger Typ (int short byte)
  - char String
  - darf keine reelle Zahl sein (real double)
* Marke case <Konstante>:
  - Sprungposition, an der die Ausführung der Auswahlalternative beginnt (wenn Ergebnis der Auswertung des Ausdrucks Wert der Konstanten liefert)
* letzte Alternative default: (Verwendung optional)
  - wenn Ergebnis der Auswertung nicht in der Liste der case-labels 
* break:
  - beendet die Ausführung der switch-Anweisung
  - setzt Programm nach der }-Klammer fort
  - Angabe optional 

Abfolge:
1. Auswertung des Ausdrucks
2. Auswahl des dem Wert des Ausdrucks entsprechenden Zweiges
3. Bearbeitung der nachfolgenden Anweisungen bis zum nächsten break (oder bis zum Ende der switch-Anweisungen)
4. falls kein Zweig passt:
   - default-Zweig
   - switch-Anweisung beendet 
