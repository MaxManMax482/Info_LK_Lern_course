---
id: f5
num: F5
part: F
title: Probeklausur 3
short: Probeklausur 3
lead: Eine Probeklausur im Format der echten ersten Klausur. 40 BE, 60 Minuten Bearbeitungszeit plus 20 Minuten zum Einlesen und Überarbeiten, alle Kapitel. Die Aufteilung folgt dem, was deine Lehrkraft angekündigt hat, nämlich ein eigener Rekursionsblock, Listen mit dem Schwerpunkt auf dem Warum, Bäume, Quadtree und eine Anwendungsaufgabe zur Softwareentwicklung. Etwa 60 % der Punkte sind Text- und Diagrammaufgaben, je 20 % Python und Pseudocode.
minutes: 90
uses: [f1, f2, d5, e1]
goals:
  - eine Klausur im echten Format (40 BE, 60 + 20 Minuten) über alle Kapitel lösen
  - die eigene Lösung anhand von Musterlösungen mit Punkteverteilung bewerten
  - erkennen, welche Kapitel du noch wiederholen musst
---

## [intro] So schreibst du diese Klausur

1. Papier und Stift, Unterlagen weg. Stell einen Timer auf **80 Minuten** (60 Minuten Bearbeitung plus 20 Minuten Einlese- und Überarbeitungszeit).
2. Antworte in **vollständigen Sätzen**, zeichne Diagramme sauber und mit Multiplizitäten; die äußere Form zählt mit. Code darfst du in Python oder in Python-artigem Pseudocode schreiben, außer eine Aufgabe verlangt ausdrücklich eins von beiden.
3. Danach Musterlösungen aufdecken, Punkte vergeben, Tabelle am Ende ausfüllen. Den Code kannst du unten in den Python-Blöcken prüfen.

| Aufgabe | Thema | BE | davon Text / Python / Pseudocode |
|---|---|---|---|
| 1 | Rekursion | 8 | 5 / 3 / 0 |
| 2 | Softwareentwicklung | 5 | 5 / 0 / 0 |
| 3 | Liste mit Kompositum | 9 | 5 / 0 / 4 |
| 4 | Geordneter Binärbaum | 13 | 4 / 5 / 4 |
| 5 | Datenkomprimierung | 5 | 5 / 0 / 0 |
| | **gesamt** | **40** | **24 / 8 / 8** |

## [exam] Aufgabe 1: Rekursion

Die folgende Funktion berechnet die Quersumme einer natürlichen Zahl:

```python
def quersumme(n):
    s = 0
    while n > 0:
        s = s + n % 10
        n = n // 10
    return s
```

:::exam title="1 a) Rekursiv formulieren (B1)" points=3 kind=P
Schreibe eine rekursive Python-Funktion `quersumme(n)` mit demselben Ergebnis.
--- solution
```python
def quersumme(n):
    if n < 10:                          # Rekursionsende (1 P)
        return n
    return n % 10 + quersumme(n // 10)  # letzte Ziffer + Quersumme des Rests (2 P)
```
Auch `if n == 0: return 0` als Rekursionsende ist richtig.
:::

:::exam title="1 b) Endrekursiv? (B1)" points=2 kind=N
Entscheide begründet, ob deine Funktion endrekursiv ist, und beschreibe, wie man eine endrekursive Variante erhält.
--- solution
Nicht endrekursiv: Nach der Rückkehr des rekursiven Aufrufs wird noch `n % 10` addiert (1 P). Endrekursiv wird sie mit einem Akkumulator, der die bisherige Summe mitträgt: `quersumme_end(n // 10, akku + n % 10)` direkt hinter `return`, Rekursionsende `return akku + n` (1 P).
:::

:::exam title="1 c) Aufrufe nachvollziehen (B1)" points=3 kind=N
Gib für `quersumme(4721)` alle Aufrufe mit ihren Rückgabewerten in der richtigen Reihenfolge an. Wie viele Aufrufe braucht man für eine Zahl mit *k* Stellen?
--- solution
Aufrufe: `quersumme(4721)` → `quersumme(472)` → `quersumme(47)` → `quersumme(4)` (1 P). Rückgaben in umgekehrter Reihenfolge: 4, dann 7 + 4 = 11, dann 2 + 11 = 13, dann 1 + 13 = **14** (1 P). Für *k* Stellen sind es *k* Aufrufe, denn jeder Aufruf entfernt eine Ziffer (1 P).
:::

## [exam] Aufgabe 2: Softwareentwicklung

Die Schülerzeitung lässt eine App entwickeln, mit der Artikel geschrieben, kommentiert und veröffentlicht werden. Die Redaktion hat sich für das Wasserfallmodell entschieden. Was die App genau können soll, ist noch unklar, und die Redaktion ändert ihre Wünsche ständig.

:::exam title="2 a) Wasserfall hier geeignet? (E1)" points=3 kind=N
Erläutere zwei Probleme, die das Wasserfallmodell in dieser Situation verursacht, und schlage eine Verbesserung vor.
--- solution
Die Anforderungen werden am Anfang im Lasten- und Pflichtenheft festgelegt; jede spätere Änderung erzwingt ein teures Zurückgehen in frühere Phasen (1 P). Die Redaktion sieht erst bei der Abnahme ein lauffähiges Produkt, Missverständnisse fallen spät auf (1 P). Verbesserung: agil mit kurzen Iterationen, nach jeder Iteration ein Prototyp, den die Redaktion prüft; Wünsche als User-Storys im Backlog, vor jeder Iteration neu priorisiert (1 P).
:::

:::exam title="2 b) Ein zweites Projekt (E1)" points=2 kind=N
Für die Notenberechnung nach der festen Schulordnung soll ebenfalls agil entwickelt werden. Entscheide dich begründet für ein Vorgehen.
--- solution
Z. B. Wasserfallmodell: Die Anforderungen sind durch die Schulordnung vollständig bekannt und ändern sich nicht; das Ergebnis muss nachweisbar korrekt und dokumentiert sein; der Aufwand lässt sich genau planen (1 P). Klares Urteil (1 P). Eine begründete agile Entscheidung ist ebenfalls möglich.
:::

## [exam] Aufgabe 3: Das Wartezimmer

Eine Arztpraxis verwaltet ihr Wartezimmer als Liste mit dem Entwurfsmuster Kompositum (LISTE, LISTENELEMENT, KNOTEN, ABSCHLUSS). Die Patientendaten sind von der Struktur getrennt; jeder PATIENT hat die Methode `NameGeben()`.

:::exam title="3 a) Warum so? (C2, C4)" points=2 kind=N
Früher wurde eine Warteschlange mit den Referenzen `anfang` und `ende` verwendet, in der KNOTEN direkt einen PATIENTEN speicherte und jede Methode prüfen musste, ob ein Nachfolger existiert. Nenne je einen Vorteil der Trennung von Struktur und Daten und des Kompositums.
--- solution
Trennung von Struktur und Daten: Dieselbe Liste lässt sich für beliebige andere Daten wiederverwenden (z. B. Termine), und die Struktur hat keinen direkten Zugriff auf die Patientendaten (1 P). Kompositum: Jeder Knoten hat immer einen Nachfolger, der ABSCHLUSS beendet die Rekursion; keine Prüfungen auf `nichts`, keine Sonderfälle, und die Ende-Referenz ist überflüssig, weil man das Ende rekursiv erreicht (1 P).
:::

::::exam title="3 b) Klassendiagramm (C4, E3)" points=3 kind=N
Zeichne das Klassendiagramm mit WARTEZIMMER, LISTE, LISTENELEMENT, KNOTEN, ABSCHLUSS, DATENELEMENT und PATIENT einschließlich Multiplizitäten. Bei LISTE genügen die Methoden `HintenEinfügen(d)` und `Entfernen(name)`.
--- solution
:::diagram classes
class WARTEZIMMER @0,0 | | PatientAufnehmen(p); PatientGehtVorzeitig(name)
class LISTE @1.25,0 | anfang: LISTENELEMENT | HintenEinfügen(d); Entfernen(name)
abstract LISTENELEMENT @2.5,0 | | HintenEinfügen(d): LISTENELEMENT {abstract}; Entfernen(name): LISTENELEMENT {abstract}
class KNOTEN @2.1,1.25 | | HintenEinfügen(d): LISTENELEMENT; Entfernen(name): LISTENELEMENT
class ABSCHLUSS @3.2,1.25 | | HintenEinfügen(d): LISTENELEMENT; Entfernen(name): LISTENELEMENT
abstract DATENELEMENT @0.85,1.25 | | NameGeben(): ZEICHENKETTE {abstract}
class PATIENT @0.85,2.35 | name | NameGeben(): ZEICHENKETTE
assoc WARTEZIMMER -> LISTE : patienten [1]
assoc LISTE -> LISTENELEMENT : anfang [1]
inherit KNOTEN -> LISTENELEMENT
inherit ABSCHLUSS -> LISTENELEMENT
assoc KNOTEN -> LISTENELEMENT : nachfolger [1]
assoc KNOTEN -> DATENELEMENT : daten [1]
inherit PATIENT -> DATENELEMENT
:::
Kompositum mit abstraktem LISTENELEMENT und Nachfolger-Assoziation (1 P), Multiplizitäten 1 bei `anfang`, `nachfolger`, `daten` (1 P), Trennung über abstraktes DATENELEMENT mit PATIENT als Unterklasse (1 P).
::::

:::exam title="3 c) Ein Patient geht vorzeitig (C3, C4)" points=4 kind=S
Ein Patient verlässt das Wartezimmer, bevor er aufgerufen wurde. Gib die Methode `Entfernen(name)` für LISTE, KNOTEN und ABSCHLUSS in Pseudocode an. Entfernt wird das erste Element mit diesem Namen; fehlt der Name, ändert sich nichts.
--- solution
```pseudo
// LISTE
methode Entfernen(name)
  anfang = anfang.Entfernen(name)
endemethode

// KNOTEN
methode LISTENELEMENT Entfernen(name)
  falls daten.NameGeben() == name dann
    return nachfolger
  endefalls
  nachfolger = nachfolger.Entfernen(name)
  return selbst
endemethode

// ABSCHLUSS
methode LISTENELEMENT Entfernen(name)
  return selbst
endemethode
```
LISTE speichert den Rückgabewert als `anfang` (1 P); passender KNOTEN gibt seinen Nachfolger zurück (1 P); sonst Weitergabe, Speichern als `nachfolger`, `return selbst` (1 P); ABSCHLUSS gibt sich selbst zurück (1 P).
:::

## [exam] Aufgabe 4: Die Schulbibliothek

Die Schulbibliothek speichert ihre Bücher in einem geordneten Binärbaum mit dem Kompositum (BINBAUM, BAUMELEMENT, KNOTEN, ABSCHLUSS). Schlüssel ist die Buchnummer. BUCH hat die Methoden `NummerGeben()`, `IstGleich(b)` und `IstGrößerAls(b)`.

::::exam title="4 a) Einfügen, Höhe, Ebene (D1, D2)" points=2 kind=N
Füge die Nummern 50, 30, 70, 20, 40, 60, 80, 35 in dieser Reihenfolge in einen leeren Baum ein. Gib die Höhe des Baums und die Ebene des Knotens 35 an.
--- solution
:::diagram bintree
ebenen: ja
50(30(20,40(35,)),70(60,80))
:::
Baum (1 P). Höhe 3, der Knoten 35 liegt auf Ebene 3 (die Wurzel liegt auf Ebene 0) (1 P).
::::

:::exam title="4 b) Durchläufe und ihr Zweck (D4)" points=2 kind=N
Gib die Inorder- und die Preorder-Ausgabe des Baums an und nenne zu jedem der beiden Durchläufe eine sinnvolle Verwendung in der Bibliothek.
--- solution
Inorder: 20, 30, 35, 40, 50, 60, 70, 80 → Bestandsliste sortiert nach Nummer drucken. Preorder: 50, 30, 20, 40, 35, 70, 60, 80 → Sicherung, aus der durch erneutes Einfügen derselbe Baum entsteht (je 1 P).
:::

:::exam title="4 c) Einfügen implementieren (D3)" points=5 kind=P
Implementiere `Einfuegen(buchNeu)` in den Klassen `Knoten` und `Abschluss` in Python. Ist die Nummer schon vorhanden, wird eine Meldung ausgegeben. Der Aufruf in `BinBaum` lautet `self.wurzel = self.wurzel.Einfuegen(buchNeu)`.
--- solution
```python
class Abschluss(Baumelement):
    def Einfuegen(self, buchNeu):
        return Knoten(buchNeu)                      # (1 P)

class Knoten(Baumelement):
    def Einfuegen(self, buchNeu):
        if self.daten.IstGleich(buchNeu):           # (1 P)
            print("Das Buch existiert schon!")
        elif self.daten.IstGroesserAls(buchNeu):    # (1 P)
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(buchNeu)
        else:                                       # (1 P)
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(buchNeu)
        return self                                 # (1 P)
```
Ohne `return self` (oder ohne Speichern der Rückgabe beim Nachfolger) gehen Teilbäume verloren: −1 P.
:::

:::exam title="4 d) Bücher in einem Nummernbereich (D3, D4)" points=4 kind=S
Gib in Pseudocode die Methode `AnzahlImBereich(von, bis)` für KNOTEN und ABSCHLUSS an, die zählt, wie viele Bücher eine Nummer von `von` bis `bis` (jeweils einschließlich) haben. Die Methode soll die Ordnung nutzen und Teilbäume, in denen kein Treffer liegen kann, nicht besuchen. Gib das Ergebnis für (33, 55) im Baum aus 4 a an.
--- solution
```pseudo
// KNOTEN
methode GANZZAHL AnzahlImBereich(von, bis)
  n = daten.NummerGeben()
  anzahl = 0
  falls von <= n und n <= bis dann
    anzahl = 1
  endefalls
  falls n > von dann
    anzahl = anzahl + linkerNf.AnzahlImBereich(von, bis)
  endefalls
  falls n < bis dann
    anzahl = anzahl + rechterNf.AnzahlImBereich(von, bis)
  endefalls
  return anzahl
endemethode

// ABSCHLUSS
methode GANZZAHL AnzahlImBereich(von, bis)
  return 0
endemethode
```
Eigener Knoten zählt (1 P), links nur falls `n > von` (1 P), rechts nur falls `n < bis` (1 P). Ergebnis 3: 35, 40, 50 (1 P). Eine Lösung, die immer beide Teilbäume besucht, ist richtig, verliert aber den Punkt für das Ausnutzen der Ordnung.
:::

## [exam] Aufgabe 5: Datenkomprimierung

::::exam title="5 a) Quadtree zeichnen (D5)" points=3 kind=N
Erstelle zum folgenden Bild den Quadtree. Die Nachfolger eines grauen Knotens stehen in der Reihenfolge oben links, oben rechts, unten rechts, unten links.

:::diagram pixels
....SSSS
....SSSS
....SS.S
....SSSS
SS......
SS......
SSSS..S.
SSSS....
:::
--- solution
:::diagram bintree
nary: ja
G(W,G(S,S,G(W,S,S,S),S),G(W,W,G(S,W,W,W),W),G(S,W,S,S))
:::
25 Knoten. Wurzel und die drei gemischten Viertel (1 P), Teilbäume oben rechts (1 P) und unten (1 P).
::::

:::exam title="5 b) Lohnt sich das? (D5)" points=2 kind=N
Berechne den Speicherbedarf des Quadtrees bei 2 Bit pro Knoten, vergleiche ihn mit der Speicherung jedes Pixels und erkläre, wovon die Ersparnis abhängt.
--- solution
25 · 2 Bit = 50 Bit statt 64 · 1 Bit = 64 Bit (1 P). Gespart wird umso mehr, je mehr große einfarbige Flächen genau in die Viertel passen; bei feinen Mustern wird der Baum größer als die Pixeldaten (1 P).
:::

## [intro] Dein Ergebnis

| Aufgabe | max. | deine Punkte |
|---|---|---|
| 1 Rekursion | 8 | |
| 2 Softwareentwicklung | 5 | |
| 3 Liste | 9 | |
| 4 Baum | 13 | |
| 5 Quadtree | 5 | |
| **gesamt** | **40** | |

Wo du viel verloren hast:

- 1 → [B1](#b1) · 2 → [E1](#e1) · 3 a → [C2](#c2), [C4](#c4), [E3](#e3); 3 b, c → [C4](#c4), [C3](#c3)
- 4 a → [D1](#d1), [D2](#d2) · 4 b → [D4](#d4) · 4 c, d → [D3](#d3), [D4](#d4) · 5 → [D5](#d5)

## [python] Prüf deinen Code

:::exercise id=f5-quersumme title="Aufgabe 1: quersumme rekursiv und endrekursiv" level=1
Tipp deine Lösung zu 1 a ein. Als Zusatz zu 1 b: `quersumme_end(n, akku)` endrekursiv mit Akkumulator.
--- starter
def quersumme(n):
    pass


def quersumme_end(n, akku=0):
    pass


print(quersumme(4721), quersumme_end(4721))
--- solution
def quersumme(n):
    if n < 10:
        return n
    return n % 10 + quersumme(n // 10)


def quersumme_end(n, akku=0):
    if n < 10:
        return akku + n
    return quersumme_end(n // 10, akku + n % 10)


print(quersumme(4721), quersumme_end(4721))
--- tests
import ast

@test("quersumme: 4721 → 14 und weitere Werte")
def _():
    for n, q in [(4721, 14), (0, 0), (7, 7), (10, 1), (99999, 45), (1000001, 2)]:
        eq(quersumme(n), q, "quersumme(%d)" % n)

@test("quersumme ist rekursiv")
def _():
    r, rec = recursive(quersumme, 4721)
    ok(rec, "quersumme ruft sich nicht selbst auf")

@test("quersumme_end liefert dasselbe")
def _():
    for n in [0, 5, 4721, 123456789, 1000001]:
        eq(quersumme_end(n), sum(map(int, str(n))), "quersumme_end(%d)" % n)

@test("quersumme_end ist endrekursiv: der rekursive Aufruf wird direkt zurückgegeben")
def _():
    tree = ast.parse(SOURCE)
    fn = [f for f in ast.walk(tree) if isinstance(f, ast.FunctionDef) and f.name == "quersumme_end"][0]
    calls = [c for c in ast.walk(fn) if isinstance(c, ast.Call) and getattr(c.func, "id", "") == "quersumme_end"]
    ok(calls, "quersumme_end ruft sich nicht selbst auf")
    rets = [r for r in ast.walk(fn) if isinstance(r, ast.Return) and isinstance(r.value, ast.Call) and getattr(r.value.func, "id", "") == "quersumme_end"]
    ok(len(rets) == len(calls), "Jeder rekursive Aufruf muss direkt hinter return stehen (nichts danach verrechnen)")
--- hint
Rekursionsende: eine einstellige Zahl ist ihre eigene Quersumme. Sonst: letzte Ziffer `n % 10` plus Quersumme des Rests `n // 10`.
--- hint
Endrekursiv: Die letzte Ziffer kommt in den Akkumulator, der Aufruf steht direkt hinter `return`.
--- explain
In `quersumme` wird nach der Rückkehr noch addiert, deshalb ist sie nicht endrekursiv. `quersumme_end` trägt die bisherige Summe als Parameter mit; nach dem rekursiven Aufruf passiert nichts mehr.
:::


:::exercise id=f5-entfernen title="Aufgabe 3 c: Entfernen(name)" level=2
Tipp deine Lösung zu 3 c in Python ein: `Entfernen(name)` in `Liste`, `Knoten` und `Abschluss`. Es wird das erste Element mit diesem Namen entfernt; fehlt der Name, ändert sich nichts.
--- starter
from abc import ABC, abstractmethod


class Patient:
    def __init__(self, nameNeu):
        self.name = nameNeu

    def NameGeben(self):
        return self.name


class Listenelement(ABC):
    @abstractmethod
    def HintenEinfuegen(self, d):
        pass

    @abstractmethod
    def Entfernen(self, name):
        pass


class Abschluss(Listenelement):
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def Entfernen(self, name):
        pass


class Knoten(Listenelement):
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self

    def Entfernen(self, name):
        pass


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def Entfernen(self, name):
        pass

    def NamenGeben(self):
        namen = []
        e = self.anfang
        while isinstance(e, Knoten):
            namen.append(e.daten.NameGeben())
            e = e.nachfolger
        return namen


l = Liste()
for n in ["Ida", "Ben", "Lou"]:
    l.HintenEinfuegen(Patient(n))
l.Entfernen("Ben")
print(l.NamenGeben())
--- solution
from abc import ABC, abstractmethod


class Patient:
    def __init__(self, nameNeu):
        self.name = nameNeu

    def NameGeben(self):
        return self.name


class Listenelement(ABC):
    @abstractmethod
    def HintenEinfuegen(self, d):
        pass

    @abstractmethod
    def Entfernen(self, name):
        pass


class Abschluss(Listenelement):
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def Entfernen(self, name):
        return self


class Knoten(Listenelement):
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self

    def Entfernen(self, name):
        if self.daten.NameGeben() == name:
            return self.nachfolger
        self.nachfolger = self.nachfolger.Entfernen(name)
        return self


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def Entfernen(self, name):
        self.anfang = self.anfang.Entfernen(name)

    def NamenGeben(self):
        namen = []
        e = self.anfang
        while isinstance(e, Knoten):
            namen.append(e.daten.NameGeben())
            e = e.nachfolger
        return namen


l = Liste()
for n in ["Ida", "Ben", "Lou"]:
    l.HintenEinfuegen(Patient(n))
l.Entfernen("Ben")
print(l.NamenGeben())
--- tests
def liste(*ns):
    l = Liste()
    for n in ns:
        l.HintenEinfuegen(Patient(n))
    return l

@test("Aus der Mitte, vom Anfang, vom Ende entfernen")
def _():
    for weg, rest in [("Ben", ["Ida", "Lou"]), ("Ida", ["Ben", "Lou"]), ("Lou", ["Ida", "Ben"])]:
        l = liste("Ida", "Ben", "Lou")
        l.Entfernen(weg)
        eq(l.NamenGeben(), rest, "nach Entfernen(%s)" % weg)

@test("Nicht vorhanden und leere Liste")
def _():
    l = liste("Ida", "Ben")
    l.Entfernen("Max")
    eq(l.NamenGeben(), ["Ida", "Ben"], "nicht vorhanden")
    l2 = Liste()
    l2.Entfernen("Max")
    ok(isinstance(l2.anfang, Abschluss), "Die leere Liste muss leer bleiben")

@test("Nur das erste Vorkommen wird entfernt, die Liste endet mit einem Abschluss")
def _():
    l = liste("Ida", "Ben", "Ida")
    l.Entfernen("Ida")
    eq(l.NamenGeben(), ["Ben", "Ida"], "erstes Vorkommen")
    l = liste("Ida")
    l.Entfernen("Ida")
    ok(isinstance(l.anfang, Abschluss), "Nach dem Entfernen des einzigen Patienten muss anfang ein Abschluss sein")
--- hint
Muster „gib den neuen Rest zurück“: Der passende Knoten gibt seinen Nachfolger zurück und fällt so aus der Kette.
--- hint
Alle anderen Knoten setzen `self.nachfolger = self.nachfolger.Entfernen(name)` und geben sich selbst zurück; der Abschluss gibt sich selbst zurück.
--- explain
Weil jeder Aufrufer das zurückgegebene Element als seinen neuen Nachfolger (bzw. als `anfang`) speichert, braucht kein Knoten seinen Vorgänger zu kennen. Auch der Sonderfall „erstes Element“ ist damit erledigt: Die Liste speichert einfach den Rückgabewert.
:::


:::exercise id=f5-bibliothek title="Aufgabe 4 c, d: Einfügen und AnzahlImBereich" level=3
Tipp deine Lösungen ein: `Einfuegen` in `Knoten` und `Abschluss` (4 c) und `AnzahlImBereich(von, bis)` (4 d, als Python statt Pseudocode).
--- starter
from abc import ABC, abstractmethod


class Buch:
    def __init__(self, nummerNeu, titelNeu):
        self.nummer = nummerNeu
        self.titel = titelNeu

    def NummerGeben(self):
        return self.nummer

    def IstGleich(self, b):
        return self.nummer == b.NummerGeben()

    def IstGroesserAls(self, b):
        return self.nummer > b.NummerGeben()

    def SchluesselIstGleich(self, n):
        return self.nummer == n

    def SchluesselIstGroesserAls(self, n):
        return self.nummer > n


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, buchNeu):
        pass

    @abstractmethod
    def AnzahlImBereich(self, von, bis):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, buchNeu):
        pass

    def AnzahlImBereich(self, von, bis):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu):
        self.daten = datenNeu
        self.linkerNachfolger = Abschluss()
        self.rechterNachfolger = Abschluss()

    def Einfuegen(self, buchNeu):
        pass

    def AnzahlImBereich(self, von, bis):
        pass


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, buchNeu):
        self.wurzel = self.wurzel.Einfuegen(buchNeu)

    def AnzahlImBereich(self, von, bis):
        return self.wurzel.AnzahlImBereich(von, bis)


b = BinBaum()
for n in [50, 30, 70, 20, 40, 60, 80, 35]:
    b.Einfuegen(Buch(n, "Buch %d" % n))
print(b.AnzahlImBereich(33, 55))
--- solution
from abc import ABC, abstractmethod


class Buch:
    def __init__(self, nummerNeu, titelNeu):
        self.nummer = nummerNeu
        self.titel = titelNeu

    def NummerGeben(self):
        return self.nummer

    def IstGleich(self, b):
        return self.nummer == b.NummerGeben()

    def IstGroesserAls(self, b):
        return self.nummer > b.NummerGeben()

    def SchluesselIstGleich(self, n):
        return self.nummer == n

    def SchluesselIstGroesserAls(self, n):
        return self.nummer > n


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, buchNeu):
        pass

    @abstractmethod
    def AnzahlImBereich(self, von, bis):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, buchNeu):
        return Knoten(buchNeu)

    def AnzahlImBereich(self, von, bis):
        return 0


class Knoten(Baumelement):
    def __init__(self, datenNeu):
        self.daten = datenNeu
        self.linkerNachfolger = Abschluss()
        self.rechterNachfolger = Abschluss()

    def Einfuegen(self, buchNeu):
        if self.daten.IstGleich(buchNeu):
            print("Das Buch existiert schon!")
        elif self.daten.IstGroesserAls(buchNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(buchNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(buchNeu)
        return self

    def AnzahlImBereich(self, von, bis):
        n = self.daten.NummerGeben()
        anzahl = 0
        if von <= n <= bis:
            anzahl = 1
        if n > von:
            anzahl = anzahl + self.linkerNachfolger.AnzahlImBereich(von, bis)
        if n < bis:
            anzahl = anzahl + self.rechterNachfolger.AnzahlImBereich(von, bis)
        return anzahl


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, buchNeu):
        self.wurzel = self.wurzel.Einfuegen(buchNeu)

    def AnzahlImBereich(self, von, bis):
        return self.wurzel.AnzahlImBereich(von, bis)


b = BinBaum()
for n in [50, 30, 70, 20, 40, 60, 80, 35]:
    b.Einfuegen(Buch(n, "Buch %d" % n))
print(b.AnzahlImBereich(33, 55))
--- tests
import random

def form(e):
    return None if isinstance(e, Abschluss) else (e.daten.NummerGeben(), form(e.linkerNachfolger), form(e.rechterNachfolger))

def baue(ns):
    t = BinBaum()
    for n in ns:
        t.Einfuegen(Buch(n, "B"))
    return t

@test("Aufgabe 4 c: Einfügen ergibt 50(30(20,40(35,)),70(60,80))")
def _():
    t = baue([50, 30, 70, 20, 40, 60, 80, 35])
    eq(form(t.wurzel), (50, (30, (20, None, None), (40, (35, None, None), None)), (70, (60, None, None), (80, None, None))), "Baum")

@test("Doppelte Nummer wird nicht eingefügt")
def _():
    t = baue([50, 30, 50])
    eq(form(t.wurzel), (50, (30, None, None), None), "Baum nach doppeltem Einfügen")

@test("Aufgabe 4 d: AnzahlImBereich(33, 55) = 3")
def _():
    t = baue([50, 30, 70, 20, 40, 60, 80, 35])
    eq(t.AnzahlImBereich(33, 55), 3, "Bereich 33 bis 55")
    eq(t.AnzahlImBereich(0, 100), 8, "alle")
    eq(t.AnzahlImBereich(81, 90), 0, "keiner")
    eq(BinBaum().AnzahlImBereich(1, 9), 0, "leerer Baum")

@test("AnzahlImBereich nutzt die Ordnung (besucht nicht alle Knoten)")
def _():
    t = baue(list(range(1, 128)))
    zaehler = [0]
    alt = Knoten.AnzahlImBereich
    def zaehle(self, v, b):
        zaehler[0] += 1
        return alt(self, v, b)
    Knoten.AnzahlImBereich = zaehle
    try:
        r = t.AnzahlImBereich(1, 2)
    finally:
        Knoten.AnzahlImBereich = alt
    eq(r, 2, "Ergebnis")
    ok(zaehler[0] <= 5, "Bei einem kleinen Bereich am Anfang dürfen nur wenige Knoten besucht werden (besucht: %d)" % zaehler[0])

@test("50 Zufallsbäume")
def _():
    for _ in range(50):
        ns = random.sample(range(200), random.randint(0, 40))
        v, w = sorted(random.sample(range(200), 2))
        eq(baue(ns).AnzahlImBereich(v, w), sum(1 for n in ns if v <= n <= w), "Zufallsbaum")
--- hint
Einfügen nach der Konvention der Lehrkraft: gleich → Meldung; größer → links weiter, sonst rechts weiter; `return self`. Der Abschluss gibt `Knoten(buchNeu)` zurück.
--- hint
AnzahlImBereich: Links kann nur dann etwas im Bereich liegen, wenn die eigene Nummer größer als `von` ist; rechts nur, wenn sie kleiner als `bis` ist.
--- explain
Die Ordnung spart Arbeit: Teilbäume, die ganz unter `von` oder ganz über `bis` liegen, werden nicht besucht. Bei einem kleinen Bereich in einem großen, ausgeglichenen Baum sind das nur etwa so viele Knoten wie Ebenen plus die Treffer.
:::

