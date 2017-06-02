# Unterprogramme

## Motivation
Unterprogramme als Black Boxes

* Unterprogramme sind Instruktionsfolgen
  - lösen eine bestimmte Aufgabe
  - identifiziert unter einen bestimmten Namen
* Details der Implementierung vor äußeren Einblicken verborgen
* Interaktion des Unterprogramms mit Umgebung erfolgt mit Hilfe von Schnittstellen
  - Angabe der Eingabe und Ausgabe
* Funktionsweise des Unterprogramms angeben (Kommentar)

### Allgemeine Regeln 
1.) Schnittstelle möglichst einfach
  - klar strukturiert
  - verständlich
2.) Alles was zur Verwendung notwendig, sollte über Schnittstelle bekannt gemacht werden
3.) Entwickler sollte nichts über das größere System wissen müssen

### Schnittstelle
* Festlegung was die Black Box leistet
* wie sie durch Elemente der Schnittstelle (Parameter) gesteuert werden kann
* Vertrag des Unterprogramms: semantische/ syntaktische Definition der Schnittstelle

Beispiel:

Kommentare müssen über die Wirkung von Unterprogrammen und Benutzung von Parametern aufklären

    /** erzeugt eine zufaellige Zahl zwischen 2 und 11 (einschließlich)
      * @return eine zufaellige Zahl zwischen 2 und 11
      */
     public static int draw() {
          java.util.Random random = new java.util.Random();
          return random.nextInt(10) + 2;
     } 

## Typen von Unterprogrammen
* ohne Rückgabe
  - Prozeduren ohne Ergebniswert
* mit Rückgabe
  - Funktionen

## Definition von Unterprogrammen