---
id: d4
num: D4
part: D
title: Binärbaum durchlaufen
short: Baum durchlaufen
lead: Suchen und Einfügen gehen nur einen Weg durch den Baum. Für eine Liste aller Nutzer, eine Sicherungskopie oder eine Statistik muss man dagegen jeden Knoten besuchen. Diese Lektion behandelt die drei Durchläufe Preorder, Inorder und Postorder, wann man welchen nimmt, und rekursive Methoden, die statt auszugeben zählen. Grundlage ist die Nutzerverwaltung deiner Lehrkraft (12_III_4).
minutes: 100
uses: [d3, d2, b1]
goals:
  - Preorder, Inorder und Postorder eines Binärbaums angeben und die Namen aus den Vorsilben erklären
  - begründen, wofür man Inorder (sortierte Ausgabe) und Preorder (Struktur sichern, Struktur ausgeben) verwendet
  - erklären, warum ein Durchlauf keine bedingte Anweisung braucht
  - rekursive Methoden schreiben, die alle Knoten besuchen und dabei zählen (AnzahlKnotenBerechnen, AnzahlJugendlicheBerechnen)
  - StrukturAusgeben mit Einrückung nach Tiefe umsetzen
---

## [logic] Alle Knoten besuchen (12_III_4_Einstieg)

Die Firmenleitung möchte eine Liste aller Nutzer ihrer App. Pia hat dafür in der Nutzerverwaltung die Methode `InorderAusgeben` geschrieben. Die Testumgebung fügt vier Nutzer in dieser Reihenfolge ein (Schlüssel ist die ID):

| ID | Name | Alter |
|---|---|---|
| 5781 | Ann Geber | 17 |
| 4221 | Albert Tross | 30 |
| 6345 | Klara Fall | 50 |
| 5799 | Lee Ter | 14 |

:::diagram bintree caption="Der Baum der Testumgebung (Aufgabe a)"
"5781|Ann"("4221|Albert", "6345|Klara"("5799|Lee",))
:::

```pseudo
// KNOTEN
methode InorderAusgeben()
  linkerNf.InorderAusgeben()
  daten.InformationAusgeben()
  rechterNf.InorderAusgeben()
endemethode

// ABSCHLUSS
methode InorderAusgeben()
  // nichts tun
endemethode
```

Ausgegeben werden **Albert (1), Ann (2), Lee (3), Klara (4)**, also nach ID sortiert.

**Warum keine bedingte Anweisung (Aufgabe c)?** Suchen und Einfügen müssen an jedem Knoten **entscheiden**, ob sie nach links oder rechts weitergehen, denn sie gehen nur einen Weg. Ein Durchlauf will **jeden** Knoten besuchen und fragt deshalb immer beide Nachfolger. Ob ein Nachfolger leer ist, muss niemand prüfen: Dann ist er ein ABSCHLUSS, und der tut einfach nichts (Kompositum).

**Warum „in“?** Der Knoten gibt seine Daten **zwischen** (lateinisch *in*) dem linken und dem rechten Teilbaum aus.

## [logic] Preorder, Inorder, Postorder

Die drei Durchläufe unterscheiden sich nur darin, **wann** der Knoten selbst behandelt wird, relativ zu seinen beiden Teilbäumen. Die Vorsilbe sagt es:

| Durchlauf | Vorsilbe | Reihenfolge im Knoten | Ausgabe für den Testbaum |
|---|---|---|---|
| **Preorder** | *pre* = vor | Knoten, links, rechts | 5781, 4221, 6345, 5799 |
| **Inorder** | *in* = zwischen | links, Knoten, rechts | 4221, 5781, 5799, 6345 |
| **Postorder** | *post* = nach | links, rechts, Knoten | 4221, 5799, 6345, 5781 |

:::key title="Postorder aus dem Namen herleiten"
Deine Lehrkraft nennt Postorder „eine Spielerei mit der Nomenklatur“: Eine echte Anwendung kam im Unterricht noch nicht vor. Wer weiß, dass pre = vor, in = zwischen und post = nach bedeutet, kann jeden der drei Durchläufe aufschreiben, auch wenn er ihn noch nie geübt hat.
:::

Ein sicheres Verfahren von Hand: Umfahre den Baum gegen den Uhrzeigersinn, links an der Wurzel beginnend. Jeder Knoten wird dabei dreimal passiert: von links (vor dem linken Teilbaum), von unten (zwischen den Teilbäumen) und von rechts (nach dem rechten Teilbaum). Preorder schreibt einen Knoten beim ersten, Inorder beim zweiten, Postorder beim dritten Vorbeikommen auf.

:::viz bst
{"preset": "entstehung", "start": "inorder", "intro": "Wähle Preorder, Inorder oder Postorder und drück „ausgeben“."}
:::

:::quiz
Ein Baum hat die Wurzel 50, links 30 (mit den Nachfolgern 20 und 40) und rechts 70. Wie lautet die Postorder?
- [ ] 50, 30, 20, 40, 70
- [ ] 20, 30, 40, 50, 70
- [x] 20, 40, 30, 70, 50
- [ ] 70, 40, 20, 30, 50
--- explain
Post = nach: Ein Knoten kommt erst, wenn beide Teilbäume fertig sind. 20 und 40 vor 30, dann der rechte Teilbaum 70, die Wurzel 50 ganz am Schluss. A ist Preorder, B ist Inorder.
:::

## [logic] Was nimmt man wofür?

Deine Lehrkraft betont: Wichtig sind vor allem **Preorder und Inorder** und wofür man sie verwendet.

| Durchlauf | Wofür | Warum |
|---|---|---|
| **Inorder** | eine **sortierte** Liste ausgeben (Nutzer nach ID, Wörterbuch alphabetisch) | Im geordneten Binärbaum stehen links die kleineren, rechts die größeren Schlüssel. Links – Knoten – rechts ergibt deshalb immer aufsteigende Reihenfolge, egal wie der Baum aussieht. |
| **Preorder** | einen Baum **speichern** und später **genauso** wiederherstellen; die Struktur eingerückt ausgeben | Die Wurzel kommt zuerst, jeder Knoten vor seinen Nachfolgern. Fügt man in dieser Reihenfolge wieder ein, landet jeder Knoten an derselben Stelle. |
| **Postorder** | (Vertiefung) etwas berechnen, wofür ein Knoten erst die Ergebnisse **beider** Teilbäume braucht, z. B. den Wert eines Termbaums | Der Knoten kommt erst nach seinen Teilbäumen dran. |

## [logic] Einen Baum sichern und wiederherstellen (Aufgabe 1)

::::cols
#### Stammbaum
:::diagram bintree
"Luitpold"("Ludwig I."("Max I. Joseph"("Friedrich Michael", "Dorothea"), "Auguste"), "Therese"("Friedrich", "Charlotte"))
:::
--- col
#### Baum mit Identifikationsnummern
:::diagram bintree
38(3(,34),71(61(44,),87))
:::
::::

Für den ID-Baum: Preorder **38, 3, 34, 71, 61, 44, 87**, Inorder **3, 34, 38, 44, 61, 71, 87**.

**Wieder einfügen (Aufgabe b).** Fügt man die Preorder-Ausgabe der Reihe nach in einen leeren Baum ein, entsteht **derselbe Baum**: 38 wird Wurzel, 3 kommt vor 34 und landet links, 34 hängt sich rechts an 3 und so weiter. Die Inorder-Ausgabe ist sortiert. Jeder neue Schlüssel ist größer als alle bisherigen und wandert ganz nach rechts:

:::diagram bintree caption="Aus der Inorder-Reihenfolge entsteht ein entarteter Baum: Höhe 6 (7 Ebenen) statt Höhe 3"
3(,34(,38(,44(,61(,71(,87))))))
:::

**Speichern (Aufgabe c).** Zum Speichern eignet sich deshalb **Preorder**. Inorder verliert die Struktur. Postorder taugt zum Wiedereinfügen nicht, weil die Wurzel erst am Ende käme.

## [logic] Die Struktur sichtbar machen: StrukturAusgeben (Aufgabe 4)

`StrukturAusgeben(tiefe)` ist ein Preorder-Durchlauf, der zusätzlich die Tiefe mitzählt und jeden Schlüssel entsprechend einrückt:

```pseudo
// KNOTEN
methode StrukturAusgeben(tiefe)
  Konsolenausgabe(tiefe · 2 Leerzeichen + daten.SchlüsselAlsStringGeben())
  linkerNf.StrukturAusgeben(tiefe + 1)
  rechterNf.StrukturAusgeben(tiefe + 1)
endemethode

// ABSCHLUSS
methode StrukturAusgeben(tiefe)
  // nichts tun
endemethode

// BINBAUM
methode StrukturAusgeben()
  wurzel.StrukturAusgeben(0)
endemethode
```

::::cols
#### Baum 1
:::diagram bintree
clip(car(call,),crab(,cube))
:::
--- col
#### Baum 2
:::diagram bintree
clip(car(,call),crab(cube,))
:::
::::

Beide Bäume erzeugen dieselbe Ausgabe (Aufgabe d):

```
clip
  car
    call
  crab
    cube
```

Der Grund: Die Abschlüsse geben nichts aus. Hat ein Knoten nur einen Nachfolger, sieht man nicht, ob er links oder rechts hängt. (Baum 2 ist übrigens gar nicht geordnet; die Abbildung zeigt nur die Struktur.) Abhilfe ist `StrukturAusgeben2` (Aufgabe e): Dort gibt auch jeder ABSCHLUSS eine Zeile aus, z. B. `a`, und die Struktur wird eindeutig.

## [logic] Zählen statt Ausgeben (Aufgabe 6)

Dasselbe Muster, „besuche alle Knoten“, funktioniert auch mit Rückgabewerten. Statt etwas auszugeben, liefert jeder Aufruf eine Zahl, und der Knoten verrechnet die Antworten seiner Nachfolger:

```pseudo
// KNOTEN
methode GANZZAHL AnzahlKnotenBerechnen()
  return 1 + linkerNf.AnzahlKnotenBerechnen() + rechterNf.AnzahlKnotenBerechnen()
endemethode

methode GANZZAHL AnzahlJugendlicheBerechnen()
  anzahl = linkerNf.AnzahlJugendlicheBerechnen() + rechterNf.AnzahlJugendlicheBerechnen()
  falls daten.AlterGeben() < 18 dann
    anzahl = anzahl + 1
  endefalls
  return anzahl
endemethode

// ABSCHLUSS
methode GANZZAHL AnzahlKnotenBerechnen()
  return 0
endemethode
```

**Gemeinsamkeiten mit den Durchläufen (Aufgabe 6 b):** Jeder Knoten wird genau einmal besucht, beide Teilbäume werden rekursiv bearbeitet, der Abschluss beendet die Rekursion. **Unterschiede:** Die Methode hat einen Rückgabewert, der aufsummiert wird. Die Reihenfolge (pre/in/post) spielt für das Ergebnis keine Rolle. `AnzahlJugendlicheBerechnen` enthält eine Bedingung, aber nur dafür, ob der eigene Knoten mitzählt, nicht für die Wahl des Weges.

:::quiz
Warum durchsucht `AnzahlJugendlicheBerechnen` auch dann beide Teilbäume, wenn die Wurzel einen Jugendlichen enthält?
- [ ] Weil der Baum nach dem Alter geordnet ist
- [x] Weil der Baum nach der ID geordnet ist: Über das Alter sagt die Position eines Knotens nichts
- [ ] Weil der Abschluss sonst einen Fehler wirft
- [ ] Das ist nicht nötig, man kann nach dem ersten Treffer aufhören
--- explain
Die Ordnung hilft nur bei Fragen nach dem **Schlüssel** (der ID). Jugendliche können überall im Baum stehen, deshalb muss jeder Knoten besucht werden.
:::

## [logic] Termbäume (Vertiefung, Aufgabe 5)

:::note title="Vertiefung"
Termbäume stehen als Aufgabe 5 in mebis. Postorder hat laut deiner Lehrkraft aber „noch keine echte Anwendung“ im Unterricht gehabt, deshalb ist dieser Abschnitt als Vertiefung markiert.
:::

Ein Rechenterm lässt sich als Binärbaum speichern: Zahlen sind Blätter, Rechenzeichen innere Knoten mit genau zwei Teiltermen.

:::diagram bintree caption="Termbaum zu (5 + 8 / 2) · (9 − 6)"
*(+(5,/(8,2)),-(9,6))
:::

- Preorder: `* + 5 / 8 2 - 9 6`, Inorder: `5 + 8 / 2 * 9 - 6`, Postorder: `5 8 2 / + 9 6 - *`
- Mit Klammern ist Inorder eindeutig: `((5 + (8 / 2)) * (9 − 6))`. Ohne Klammern rechnet man nach Punkt vor Strich 5 + 8/2·9 − 6 = **35**; der Baum meint aber (5 + 4) · 3 = **27**.
- Pre- und Postorder brauchen keine Klammern, weil jedes Rechenzeichen genau zwei Operanden hat.
- Den **Wert** kann ein Knoten erst berechnen, wenn beide Teilterme fertig sind: links, rechts, dann der Knoten, also Postorder. Die Postorder-Ausgabe ist die Umgekehrte Polnische Notation (UPN), die man mit einem Stapel auswertet (C5).

## [bridge] Vom Pseudocode zu Python

:::bridge title="Die drei Durchläufe in der Klasse Knoten"
methode PreorderAusgeben() ||     def PreorderAusgeben(self):
  daten.InformationAusgeben() ||         self.daten.InformationAusgeben()
  linkerNf.PreorderAusgeben() ||         self.linkerNachfolger.PreorderAusgeben()
  rechterNf.PreorderAusgeben() ||         self.rechterNachfolger.PreorderAusgeben()
methode InorderAusgeben() ||     def InorderAusgeben(self):
  linkerNf.InorderAusgeben() ||         self.linkerNachfolger.InorderAusgeben()
  daten.InformationAusgeben() ||         self.daten.InformationAusgeben()
  rechterNf.InorderAusgeben() ||         self.rechterNachfolger.InorderAusgeben()
>> Postorder: dieselben drei Zeilen, die Ausgabe des Knotens als letzte Zeile.
:::

:::bridge title="Einrücken nach Tiefe"
methode StrukturAusgeben(tiefe) ||     def StrukturAusgeben(self, tiefe):
  Konsolenausgabe(tiefe · 2 Leerzeichen + schlüssel) ||         print("  " * tiefe + self.daten.SchluesselAlsStringGeben())
  linkerNf.StrukturAusgeben(tiefe + 1) ||         self.linkerNachfolger.StrukturAusgeben(tiefe + 1)
  rechterNf.StrukturAusgeben(tiefe + 1) ||         self.rechterNachfolger.StrukturAusgeben(tiefe + 1)
>> In Python wiederholt `"  " * tiefe` die Zeichenkette aus zwei Leerzeichen `tiefe`-mal.
:::

:::bridge title="Zählen mit Bedingung"
methode GANZZAHL AnzahlJugendlicheBerechnen() ||     def AnzahlJugendlicheBerechnen(self):
  anzahl = linkerNf.AnzahlJugendlicheBerechnen() + rechterNf.AnzahlJugendlicheBerechnen() ||         anzahl = self.linkerNachfolger.AnzahlJugendlicheBerechnen() + self.rechterNachfolger.AnzahlJugendlicheBerechnen()
  falls daten.AlterGeben() < 18 dann ||         if self.daten.AlterGeben() < 18:
    anzahl = anzahl + 1 ||             anzahl = anzahl + 1
  endefalls ||
  return anzahl ||         return anzahl
:::

## [python] Python-Blöcke

Alle Blöcke verwenden die Klassen deiner Lehrkraft ohne die Zeichenmethoden.

:::exercise id=d4-post title="PostorderAusgeben (Aufgabe 3)" level=1
Die Nutzerverwaltung deiner Lehrkraft kann schon `InorderAusgeben` und `PreorderAusgeben`. Ergänze `PostorderAusgeben` in `Abschluss`, `Knoten` und `BinBaum`. `InformationAusgeben` ist hier verkürzt auf `ID Vorname Nachname (Alter)`.
--- starter
from abc import ABC, abstractmethod


class User:
    def __init__(self, idNeu, nachnameNeu, vornameNeu, alter):
        self.id = idNeu
        self.nachname = nachnameNeu
        self.vorname = vornameNeu
        self.alter = alter

    def InformationAusgeben(self):
        print(f"{self.id} {self.vorname} {self.nachname} ({self.alter})")

    def IstGleich(self, dVergleich):
        return self.id == dVergleich.IdGeben()

    def IstGroesserAls(self, dVergleich):
        return self.id > dVergleich.IdGeben()

    def IdGeben(self):
        return self.id

    def AlterGeben(self):
        return self.alter


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def InorderAusgeben(self):
        pass

    @abstractmethod
    def PreorderAusgeben(self):
        pass

    @abstractmethod
    def PostorderAusgeben(self):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def InorderAusgeben(self):
        pass

    def PreorderAusgeben(self):
        pass

    def PostorderAusgeben(self):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def InorderAusgeben(self):
        self.linkerNachfolger.InorderAusgeben()
        self.daten.InformationAusgeben()
        self.rechterNachfolger.InorderAusgeben()

    def PreorderAusgeben(self):
        self.daten.InformationAusgeben()
        self.linkerNachfolger.PreorderAusgeben()
        self.rechterNachfolger.PreorderAusgeben()

    def PostorderAusgeben(self):
        pass


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def InorderAusgeben(self):
        self.wurzel.InorderAusgeben()

    def PreorderAusgeben(self):
        self.wurzel.PreorderAusgeben()

    def PostorderAusgeben(self):
        pass


b = BinBaum()
b.Einfuegen(User(5781, "Geber", "Ann", 17))
b.Einfuegen(User(4221, "Tross", "Albert", 30))
b.Einfuegen(User(6345, "Fall", "Klara", 50))
b.Einfuegen(User(5799, "Ter", "Lee", 14))

print("Postorder:")
b.PostorderAusgeben()
--- solution
from abc import ABC, abstractmethod


class User:
    def __init__(self, idNeu, nachnameNeu, vornameNeu, alter):
        self.id = idNeu
        self.nachname = nachnameNeu
        self.vorname = vornameNeu
        self.alter = alter

    def InformationAusgeben(self):
        print(f"{self.id} {self.vorname} {self.nachname} ({self.alter})")

    def IstGleich(self, dVergleich):
        return self.id == dVergleich.IdGeben()

    def IstGroesserAls(self, dVergleich):
        return self.id > dVergleich.IdGeben()

    def IdGeben(self):
        return self.id

    def AlterGeben(self):
        return self.alter


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def InorderAusgeben(self):
        pass

    @abstractmethod
    def PreorderAusgeben(self):
        pass

    @abstractmethod
    def PostorderAusgeben(self):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def InorderAusgeben(self):
        pass

    def PreorderAusgeben(self):
        pass

    def PostorderAusgeben(self):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def InorderAusgeben(self):
        self.linkerNachfolger.InorderAusgeben()
        self.daten.InformationAusgeben()
        self.rechterNachfolger.InorderAusgeben()

    def PreorderAusgeben(self):
        self.daten.InformationAusgeben()
        self.linkerNachfolger.PreorderAusgeben()
        self.rechterNachfolger.PreorderAusgeben()

    def PostorderAusgeben(self):
        self.linkerNachfolger.PostorderAusgeben()
        self.rechterNachfolger.PostorderAusgeben()
        self.daten.InformationAusgeben()


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def InorderAusgeben(self):
        self.wurzel.InorderAusgeben()

    def PreorderAusgeben(self):
        self.wurzel.PreorderAusgeben()

    def PostorderAusgeben(self):
        self.wurzel.PostorderAusgeben()


b = BinBaum()
b.Einfuegen(User(5781, "Geber", "Ann", 17))
b.Einfuegen(User(4221, "Tross", "Albert", 30))
b.Einfuegen(User(6345, "Fall", "Klara", 50))
b.Einfuegen(User(5799, "Ter", "Lee", 14))

print("Postorder:")
b.PostorderAusgeben()
--- tests
USERS = [(5781, "Geber", "Ann", 17), (4221, "Tross", "Albert", 30), (6345, "Fall", "Klara", 50),
         (5799, "Ter", "Lee", 14), (6300, "Sehr", "Kai", 74), (5888, "Pfahl", "Marta", 61)]

def baue(daten):
    t = BinBaum()
    for d in daten:
        t.Einfuegen(User(*d))
    return t

def ids(text):
    return [int(l.split()[0]) for l in lines(text)]

@test("Testbaum der Lehrkraft: Albert, Lee, Klara, Ann")
def _():
    eq(ids(printed(baue(USERS[:4]).PostorderAusgeben)), [4221, 5799, 6345, 5781], "Reihenfolge der IDs")

@test("Alle sechs Nutzer")
def _():
    eq(ids(printed(baue(USERS).PostorderAusgeben)), [4221, 5888, 6300, 5799, 6345, 5781], "Reihenfolge der IDs")

@test("Leerer Baum gibt nichts aus")
def _():
    eq(printed(BinBaum().PostorderAusgeben), "", "Ausgabe")

@test("Preorder und Inorder funktionieren weiter")
def _():
    t = baue(USERS)
    eq(ids(printed(t.PreorderAusgeben)), [5781, 4221, 6345, 5799, 6300, 5888], "Preorder")
    eq(ids(printed(t.InorderAusgeben)), [4221, 5781, 5799, 5888, 6300, 6345], "Inorder")
--- hint
Post = **nach**: Erst beide Teilbäume, danach der Knoten selbst.
--- hint
Der Abschluss tut nichts. Der BinBaum gibt den Auftrag an die Wurzel weiter.
--- explain
Die drei Durchläufe unterscheiden sich nur in der **Position** der Zeile `self.daten.InformationAusgeben()`: vor (pre), zwischen (in) oder nach (post) den beiden rekursiven Aufrufen. Keiner von ihnen braucht eine Bedingung, weil jeder Knoten besucht wird; das Rekursionsende übernimmt der Abschluss.
:::


:::exercise id=d4-anzahl title="AnzahlKnotenBerechnen (Aufgabe 6 a)" level=1
Ergänze `AnzahlKnotenBerechnen()` in allen drei Klassen. Sie gibt die Anzahl der Knoten im Baum zurück.
--- starter
from abc import ABC, abstractmethod


class User:
    def __init__(self, idNeu, nachnameNeu, vornameNeu, alter):
        self.id = idNeu
        self.nachname = nachnameNeu
        self.vorname = vornameNeu
        self.alter = alter

    def InformationAusgeben(self):
        print(f"{self.id} {self.vorname} {self.nachname} ({self.alter})")

    def IstGleich(self, dVergleich):
        return self.id == dVergleich.IdGeben()

    def IstGroesserAls(self, dVergleich):
        return self.id > dVergleich.IdGeben()

    def IdGeben(self):
        return self.id

    def AlterGeben(self):
        return self.alter


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def InorderAusgeben(self):
        pass

    @abstractmethod
    def AnzahlKnotenBerechnen(self):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def InorderAusgeben(self):
        pass

    def AnzahlKnotenBerechnen(self):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def InorderAusgeben(self):
        self.linkerNachfolger.InorderAusgeben()
        self.daten.InformationAusgeben()
        self.rechterNachfolger.InorderAusgeben()

    def AnzahlKnotenBerechnen(self):
        pass


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def InorderAusgeben(self):
        self.wurzel.InorderAusgeben()

    def AnzahlKnotenBerechnen(self):
        pass


b = BinBaum()
b.Einfuegen(User(5781, "Geber", "Ann", 17))
b.Einfuegen(User(4221, "Tross", "Albert", 30))
b.Einfuegen(User(6345, "Fall", "Klara", 50))
b.Einfuegen(User(5799, "Ter", "Lee", 14))

print("Anzahl Knoten:", b.AnzahlKnotenBerechnen())
--- solution
from abc import ABC, abstractmethod


class User:
    def __init__(self, idNeu, nachnameNeu, vornameNeu, alter):
        self.id = idNeu
        self.nachname = nachnameNeu
        self.vorname = vornameNeu
        self.alter = alter

    def InformationAusgeben(self):
        print(f"{self.id} {self.vorname} {self.nachname} ({self.alter})")

    def IstGleich(self, dVergleich):
        return self.id == dVergleich.IdGeben()

    def IstGroesserAls(self, dVergleich):
        return self.id > dVergleich.IdGeben()

    def IdGeben(self):
        return self.id

    def AlterGeben(self):
        return self.alter


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def InorderAusgeben(self):
        pass

    @abstractmethod
    def AnzahlKnotenBerechnen(self):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def InorderAusgeben(self):
        pass

    def AnzahlKnotenBerechnen(self):
        return 0


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def InorderAusgeben(self):
        self.linkerNachfolger.InorderAusgeben()
        self.daten.InformationAusgeben()
        self.rechterNachfolger.InorderAusgeben()

    def AnzahlKnotenBerechnen(self):
        return 1 + self.linkerNachfolger.AnzahlKnotenBerechnen() + self.rechterNachfolger.AnzahlKnotenBerechnen()


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def InorderAusgeben(self):
        self.wurzel.InorderAusgeben()

    def AnzahlKnotenBerechnen(self):
        return self.wurzel.AnzahlKnotenBerechnen()


b = BinBaum()
b.Einfuegen(User(5781, "Geber", "Ann", 17))
b.Einfuegen(User(4221, "Tross", "Albert", 30))
b.Einfuegen(User(6345, "Fall", "Klara", 50))
b.Einfuegen(User(5799, "Ter", "Lee", 14))

print("Anzahl Knoten:", b.AnzahlKnotenBerechnen())
--- tests
USERS = [(5781, "Geber", "Ann", 17), (4221, "Tross", "Albert", 30), (6345, "Fall", "Klara", 50),
         (5799, "Ter", "Lee", 14), (6300, "Sehr", "Kai", 74), (5888, "Pfahl", "Marta", 61)]

def baue(daten):
    t = BinBaum()
    for d in daten:
        t.Einfuegen(User(*d))
    return t

def ids(text):
    return [int(l.split()[0]) for l in lines(text)]
import random

@test("Testbaum: 4 Knoten, alle sechs Nutzer: 6")
def _():
    eq(baue(USERS[:4]).AnzahlKnotenBerechnen(), 4, "Testbaum")
    eq(baue(USERS).AnzahlKnotenBerechnen(), 6, "sechs Nutzer")

@test("Leerer Baum: 0")
def _():
    eq(BinBaum().AnzahlKnotenBerechnen(), 0, "leerer Baum")

@test("Doppelte IDs werden nicht gezählt, 20 Zufallsbäume")
def _():
    t = baue(USERS + [(5781, "Geber", "Ann", 17)])
    eq(t.AnzahlKnotenBerechnen(), 6, "nach doppeltem Einfügen")
    for _ in range(20):
        ks = random.sample(range(1000, 9999), random.randint(0, 25))
        t = baue([(k, "N", "V", 20) for k in ks])
        eq(t.AnzahlKnotenBerechnen(), len(ks), "Baum mit %d Schlüsseln" % len(ks))
--- hint
Was antwortet ein leerer Teilbaum (Abschluss)?
--- hint
Ein Knoten zählt sich selbst und die Knoten beider Teilbäume: `1 + links + rechts`.
--- explain
Wie die Durchläufe besucht `AnzahlKnotenBerechnen` jeden Knoten genau einmal. Statt etwas auszugeben, **gibt** jeder Aufruf eine Zahl **zurück**, und der Knoten verrechnet die Antworten seiner Nachfolger. Der Abschluss liefert den neutralen Wert 0.
:::


:::exercise id=d4-alter title="Jugendliche und Erwachsene zählen (Aufgabe 6 c)" level=2
Für einen Überblick über die Altersstruktur ergänze `AnzahlJugendlicheBerechnen()` (Alter unter 18) und `AnzahlErwachseneBerechnen()` (18 oder älter) in allen drei Klassen.
--- starter
from abc import ABC, abstractmethod


class User:
    def __init__(self, idNeu, nachnameNeu, vornameNeu, alter):
        self.id = idNeu
        self.nachname = nachnameNeu
        self.vorname = vornameNeu
        self.alter = alter

    def InformationAusgeben(self):
        print(f"{self.id} {self.vorname} {self.nachname} ({self.alter})")

    def IstGleich(self, dVergleich):
        return self.id == dVergleich.IdGeben()

    def IstGroesserAls(self, dVergleich):
        return self.id > dVergleich.IdGeben()

    def IdGeben(self):
        return self.id

    def AlterGeben(self):
        return self.alter


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def InorderAusgeben(self):
        pass

    @abstractmethod
    def AnzahlJugendlicheBerechnen(self):
        pass

    @abstractmethod
    def AnzahlErwachseneBerechnen(self):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def InorderAusgeben(self):
        pass

    def AnzahlJugendlicheBerechnen(self):
        pass

    def AnzahlErwachseneBerechnen(self):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def InorderAusgeben(self):
        self.linkerNachfolger.InorderAusgeben()
        self.daten.InformationAusgeben()
        self.rechterNachfolger.InorderAusgeben()

    def AnzahlJugendlicheBerechnen(self):
        pass

    def AnzahlErwachseneBerechnen(self):
        pass


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def InorderAusgeben(self):
        self.wurzel.InorderAusgeben()

    def AnzahlJugendlicheBerechnen(self):
        pass

    def AnzahlErwachseneBerechnen(self):
        pass


b = BinBaum()
b.Einfuegen(User(5781, "Geber", "Ann", 17))
b.Einfuegen(User(4221, "Tross", "Albert", 30))
b.Einfuegen(User(6345, "Fall", "Klara", 50))
b.Einfuegen(User(5799, "Ter", "Lee", 14))

print("Jugendliche:", b.AnzahlJugendlicheBerechnen())
print("Erwachsene:", b.AnzahlErwachseneBerechnen())
--- solution
from abc import ABC, abstractmethod


class User:
    def __init__(self, idNeu, nachnameNeu, vornameNeu, alter):
        self.id = idNeu
        self.nachname = nachnameNeu
        self.vorname = vornameNeu
        self.alter = alter

    def InformationAusgeben(self):
        print(f"{self.id} {self.vorname} {self.nachname} ({self.alter})")

    def IstGleich(self, dVergleich):
        return self.id == dVergleich.IdGeben()

    def IstGroesserAls(self, dVergleich):
        return self.id > dVergleich.IdGeben()

    def IdGeben(self):
        return self.id

    def AlterGeben(self):
        return self.alter


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def InorderAusgeben(self):
        pass

    @abstractmethod
    def AnzahlJugendlicheBerechnen(self):
        pass

    @abstractmethod
    def AnzahlErwachseneBerechnen(self):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def InorderAusgeben(self):
        pass

    def AnzahlJugendlicheBerechnen(self):
        return 0

    def AnzahlErwachseneBerechnen(self):
        return 0


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def InorderAusgeben(self):
        self.linkerNachfolger.InorderAusgeben()
        self.daten.InformationAusgeben()
        self.rechterNachfolger.InorderAusgeben()

    def AnzahlJugendlicheBerechnen(self):
        anzahl = self.linkerNachfolger.AnzahlJugendlicheBerechnen() + self.rechterNachfolger.AnzahlJugendlicheBerechnen()
        if self.daten.AlterGeben() < 18:
            anzahl = anzahl + 1
        return anzahl

    def AnzahlErwachseneBerechnen(self):
        anzahl = self.linkerNachfolger.AnzahlErwachseneBerechnen() + self.rechterNachfolger.AnzahlErwachseneBerechnen()
        if self.daten.AlterGeben() >= 18:
            anzahl = anzahl + 1
        return anzahl


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def InorderAusgeben(self):
        self.wurzel.InorderAusgeben()

    def AnzahlJugendlicheBerechnen(self):
        return self.wurzel.AnzahlJugendlicheBerechnen()

    def AnzahlErwachseneBerechnen(self):
        return self.wurzel.AnzahlErwachseneBerechnen()


b = BinBaum()
b.Einfuegen(User(5781, "Geber", "Ann", 17))
b.Einfuegen(User(4221, "Tross", "Albert", 30))
b.Einfuegen(User(6345, "Fall", "Klara", 50))
b.Einfuegen(User(5799, "Ter", "Lee", 14))

print("Jugendliche:", b.AnzahlJugendlicheBerechnen())
print("Erwachsene:", b.AnzahlErwachseneBerechnen())
--- tests
USERS = [(5781, "Geber", "Ann", 17), (4221, "Tross", "Albert", 30), (6345, "Fall", "Klara", 50),
         (5799, "Ter", "Lee", 14), (6300, "Sehr", "Kai", 74), (5888, "Pfahl", "Marta", 61)]

def baue(daten):
    t = BinBaum()
    for d in daten:
        t.Einfuegen(User(*d))
    return t

def ids(text):
    return [int(l.split()[0]) for l in lines(text)]
import random

@test("Testbaum: 2 Jugendliche (Ann 17, Lee 14), 2 Erwachsene")
def _():
    t = baue(USERS[:4])
    eq(t.AnzahlJugendlicheBerechnen(), 2, "Jugendliche")
    eq(t.AnzahlErwachseneBerechnen(), 2, "Erwachsene")

@test("Alle sechs Nutzer: 2 und 4")
def _():
    t = baue(USERS)
    eq(t.AnzahlJugendlicheBerechnen(), 2, "Jugendliche")
    eq(t.AnzahlErwachseneBerechnen(), 4, "Erwachsene")

@test("Grenze: mit 18 ist man erwachsen")
def _():
    t = baue([(5000, "A", "B", 18), (4000, "C", "D", 17), (6000, "E", "F", 0)])
    eq(t.AnzahlJugendlicheBerechnen(), 2, "Jugendliche (17 und 0)")
    eq(t.AnzahlErwachseneBerechnen(), 1, "Erwachsene (18)")

@test("Leerer Baum und 20 Zufallsbäume")
def _():
    eq(BinBaum().AnzahlJugendlicheBerechnen(), 0, "leerer Baum, Jugendliche")
    eq(BinBaum().AnzahlErwachseneBerechnen(), 0, "leerer Baum, Erwachsene")
    for _ in range(20):
        ks = random.sample(range(1000, 9999), random.randint(1, 25))
        daten = [(k, "N", "V", random.randint(5, 80)) for k in ks]
        t = baue(daten)
        eq(t.AnzahlJugendlicheBerechnen(), sum(1 for d in daten if d[3] < 18), "Jugendliche in einem Zufallsbaum")
        eq(t.AnzahlErwachseneBerechnen(), sum(1 for d in daten if d[3] >= 18), "Erwachsene in einem Zufallsbaum")
--- hint
Wie bei `AnzahlKnotenBerechnen`, nur zählt ein Knoten sich selbst nur, wenn seine Daten passen: `self.daten.AlterGeben() < 18`.
--- hint
Für die Erwachsenen geht auch `AnzahlKnotenBerechnen() − AnzahlJugendlicheBerechnen()` im BinBaum, wenn du beide Methoden hast.
--- explain
Die Bedingung steht hier **nicht** zur Wahl des Weges (wie bei Suchen), sondern nur zur Entscheidung, ob der eigene Knoten mitzählt. Besucht werden trotzdem alle Knoten, denn das Alter hat nichts mit der Ordnung nach der ID zu tun.
:::


:::exercise id=d4-struktur title="StrukturAusgeben und StrukturAusgeben2 (Aufgabe 4 c, e)" level=2
Ergänze im Wörterbuch `StrukturAusgeben(tiefe)`: Jeder Knoten gibt seinen Schlüssel aus, **zwei Leerzeichen je Tiefe** eingerückt, danach folgen linker und rechter Teilbaum mit `tiefe + 1`. Der Abschluss gibt nichts aus. `StrukturAusgeben2(tiefe)` arbeitet genauso, nur gibt dort auch jeder Abschluss eine Zeile `a` mit passender Einrückung aus.
--- starter
from abc import ABC, abstractmethod


class Woerterbucheintrag:
    def __init__(self, wortNeu):
        self.wort = wortNeu

    def IstGleich(self, d):
        return self.wort == d.SchluesselAlsStringGeben()

    def IstGroesserAls(self, d):
        return self.wort > d.SchluesselAlsStringGeben()

    def SchluesselAlsStringGeben(self):
        return self.wort


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def StrukturAusgeben(self, tiefe):
        pass

    @abstractmethod
    def StrukturAusgeben2(self, tiefe):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def StrukturAusgeben(self, tiefe):
        pass

    def StrukturAusgeben2(self, tiefe):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def StrukturAusgeben(self, tiefe):
        pass

    def StrukturAusgeben2(self, tiefe):
        pass


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def StrukturAusgeben(self):
        self.wurzel.StrukturAusgeben(0)

    def StrukturAusgeben2(self):
        self.wurzel.StrukturAusgeben2(0)


b = BinBaum()
for w in ["clip", "car", "crab", "call", "cube"]:
    b.Einfuegen(Woerterbucheintrag(w))
b.StrukturAusgeben()
print("---")
b.StrukturAusgeben2()
--- solution
from abc import ABC, abstractmethod


class Woerterbucheintrag:
    def __init__(self, wortNeu):
        self.wort = wortNeu

    def IstGleich(self, d):
        return self.wort == d.SchluesselAlsStringGeben()

    def IstGroesserAls(self, d):
        return self.wort > d.SchluesselAlsStringGeben()

    def SchluesselAlsStringGeben(self):
        return self.wort


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def StrukturAusgeben(self, tiefe):
        pass

    @abstractmethod
    def StrukturAusgeben2(self, tiefe):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def StrukturAusgeben(self, tiefe):
        pass

    def StrukturAusgeben2(self, tiefe):
        print("  " * tiefe + "a")


class Knoten(Baumelement):
    def __init__(self, datenNeu, linkerNachfolgerNeu=None, rechterNachfolgerNeu=None):
        self.daten = datenNeu
        self.linkerNachfolger = linkerNachfolgerNeu if linkerNachfolgerNeu is not None else Abschluss()
        self.rechterNachfolger = rechterNachfolgerNeu if rechterNachfolgerNeu is not None else Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            print("Die Daten existieren schon!")
        elif self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def StrukturAusgeben(self, tiefe):
        print("  " * tiefe + self.daten.SchluesselAlsStringGeben())
        self.linkerNachfolger.StrukturAusgeben(tiefe + 1)
        self.rechterNachfolger.StrukturAusgeben(tiefe + 1)

    def StrukturAusgeben2(self, tiefe):
        print("  " * tiefe + self.daten.SchluesselAlsStringGeben())
        self.linkerNachfolger.StrukturAusgeben2(tiefe + 1)
        self.rechterNachfolger.StrukturAusgeben2(tiefe + 1)


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def StrukturAusgeben(self):
        self.wurzel.StrukturAusgeben(0)

    def StrukturAusgeben2(self):
        self.wurzel.StrukturAusgeben2(0)


b = BinBaum()
for w in ["clip", "car", "crab", "call", "cube"]:
    b.Einfuegen(Woerterbucheintrag(w))
b.StrukturAusgeben()
print("---")
b.StrukturAusgeben2()
--- tests
def wb(*worte):
    t = BinBaum()
    for w in worte:
        t.Einfuegen(Woerterbucheintrag(w))
    return t

def k(w, l=None, r=None):
    return Knoten(Woerterbucheintrag(w), l, r)

@test("StrukturAusgeben für clip, car, crab, call, cube")
def _():
    eq(lines(printed(wb("clip", "car", "crab", "call", "cube").StrukturAusgeben)),
       ["clip", "  car", "    call", "  crab", "    cube"], "Ausgabezeilen")

@test("StrukturAusgeben2 zeigt die Abschlüsse als a")
def _():
    eq(lines(printed(wb("clip", "car", "crab", "call", "cube").StrukturAusgeben2)),
       ["clip", "  car", "    call", "      a", "      a", "    a", "  crab", "    a", "    cube", "      a", "      a"], "Ausgabezeilen")

@test("Aufgabe 4 d: zwei verschiedene Bäume, gleiche Ausgabe bei Variante 1, verschiedene bei Variante 2")
def _():
    t1 = BinBaum(); t1.wurzel = k("clip", k("car", k("call")), k("crab", None, k("cube")))
    t2 = BinBaum(); t2.wurzel = k("clip", k("car", None, k("call")), k("crab", k("cube")))
    eq(printed(t1.StrukturAusgeben), printed(t2.StrukturAusgeben), "Variante 1 soll gleich sein")
    ok(printed(t1.StrukturAusgeben2) != printed(t2.StrukturAusgeben2), "Variante 2 muss die beiden Bäume unterscheiden")

@test("Leerer Baum")
def _():
    eq(printed(BinBaum().StrukturAusgeben), "", "Variante 1")
    eq(lines(printed(BinBaum().StrukturAusgeben2)), ["a"], "Variante 2: nur der Abschluss der Wurzel")
--- hint
Die Einrückung ist `"  " * tiefe`. Ausgabe: `print("  " * tiefe + self.daten.SchluesselAlsStringGeben())`.
--- hint
Welcher Durchlauf ist das? Erst der Knoten, dann links, dann rechts: Preorder.
--- explain
`StrukturAusgeben` ist ein Preorder-Durchlauf mit einem zusätzlichen Parameter, der die Tiefe mitzählt. Weil die Abschlüsse nichts ausgeben, sieht man bei einem Knoten mit nur einem Nachfolger nicht, ob er links oder rechts hängt (Aufgabe 4 d). `StrukturAusgeben2` macht die Struktur eindeutig.
:::


:::exercise id=d4-sichern title="Einen Baum sichern und wiederherstellen (Aufgabe 1 b, c)" level=2
Ergänze `PreorderSammeln(liste)` und `InorderSammeln(liste)` in `Abschluss` und `Knoten` (sie hängen die Schlüssel mit `liste.append(...)` an) und die Funktion `BaumAusListe(schluessel)`, die die Schlüssel der Reihe nach in einen neuen `BinBaum` einfügt und diesen zurückgibt.
--- starter
from abc import ABC, abstractmethod


class Eintrag:
    def __init__(self, schluesselNeu):
        self.schluessel = schluesselNeu

    def IstGleich(self, d):
        return self.schluessel == d.SchluesselGeben()

    def IstGroesserAls(self, d):
        return self.schluessel > d.SchluesselGeben()

    def SchluesselGeben(self):
        return self.schluessel


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def PreorderSammeln(self, liste):
        pass

    @abstractmethod
    def InorderSammeln(self, liste):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def PreorderSammeln(self, liste):
        pass

    def InorderSammeln(self, liste):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu):
        self.daten = datenNeu
        self.linkerNachfolger = Abschluss()
        self.rechterNachfolger = Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            return self
        if self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def PreorderSammeln(self, liste):
        pass

    def InorderSammeln(self, liste):
        pass


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def PreorderListeGeben(self):
        liste = []
        self.wurzel.PreorderSammeln(liste)
        return liste

    def InorderListeGeben(self):
        liste = []
        self.wurzel.InorderSammeln(liste)
        return liste


def BaumAusListe(schluessel):
    pass


b = BaumAusListe([38, 3, 71, 34, 61, 87, 44])
gesichert = b.PreorderListeGeben()
print("Preorder:", gesichert)
print("Inorder: ", b.InorderListeGeben())
kopie = BaumAusListe(gesichert)
print("Kopie in Preorder:", kopie.PreorderListeGeben())
--- solution
from abc import ABC, abstractmethod


class Eintrag:
    def __init__(self, schluesselNeu):
        self.schluessel = schluesselNeu

    def IstGleich(self, d):
        return self.schluessel == d.SchluesselGeben()

    def IstGroesserAls(self, d):
        return self.schluessel > d.SchluesselGeben()

    def SchluesselGeben(self):
        return self.schluessel


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, datenNeu):
        pass

    @abstractmethod
    def PreorderSammeln(self, liste):
        pass

    @abstractmethod
    def InorderSammeln(self, liste):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, datenNeu):
        return Knoten(datenNeu)

    def PreorderSammeln(self, liste):
        pass

    def InorderSammeln(self, liste):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu):
        self.daten = datenNeu
        self.linkerNachfolger = Abschluss()
        self.rechterNachfolger = Abschluss()

    def Einfuegen(self, datenNeu):
        if self.daten.IstGleich(datenNeu):
            return self
        if self.daten.IstGroesserAls(datenNeu):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(datenNeu)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(datenNeu)
        return self

    def PreorderSammeln(self, liste):
        liste.append(self.daten.SchluesselGeben())
        self.linkerNachfolger.PreorderSammeln(liste)
        self.rechterNachfolger.PreorderSammeln(liste)

    def InorderSammeln(self, liste):
        self.linkerNachfolger.InorderSammeln(liste)
        liste.append(self.daten.SchluesselGeben())
        self.rechterNachfolger.InorderSammeln(liste)


class BinBaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, datenNeu):
        self.wurzel = self.wurzel.Einfuegen(datenNeu)

    def PreorderListeGeben(self):
        liste = []
        self.wurzel.PreorderSammeln(liste)
        return liste

    def InorderListeGeben(self):
        liste = []
        self.wurzel.InorderSammeln(liste)
        return liste


def BaumAusListe(schluessel):
    baum = BinBaum()
    for s in schluessel:
        baum.Einfuegen(Eintrag(s))
    return baum


b = BaumAusListe([38, 3, 71, 34, 61, 87, 44])
gesichert = b.PreorderListeGeben()
print("Preorder:", gesichert)
print("Inorder: ", b.InorderListeGeben())
kopie = BaumAusListe(gesichert)
print("Kopie in Preorder:", kopie.PreorderListeGeben())
--- tests
import random

def form(e):
    if isinstance(e, Abschluss):
        return None
    return (e.daten.SchluesselGeben(), form(e.linkerNachfolger), form(e.rechterNachfolger))

def hoehe(e):
    return -1 if isinstance(e, Abschluss) else 1 + max(hoehe(e.linkerNachfolger), hoehe(e.rechterNachfolger))

@test("ID-Baum: Preorder 38, 3, 34, 71, 61, 44, 87 und Inorder sortiert")
def _():
    t = BaumAusListe([38, 3, 71, 34, 61, 87, 44])
    ok(t is not None, "BaumAusListe muss einen BinBaum zurückgeben")
    eq(t.PreorderListeGeben(), [38, 3, 34, 71, 61, 44, 87], "Preorder")
    eq(t.InorderListeGeben(), [3, 34, 38, 44, 61, 71, 87], "Inorder")

@test("Aus der Preorder-Liste entsteht derselbe Baum (20 Zufallsbäume)")
def _():
    for _ in range(20):
        ks = random.sample(range(100), random.randint(0, 20))
        t = BaumAusListe(ks)
        kopie = BaumAusListe(t.PreorderListeGeben())
        eq(form(kopie.wurzel), form(t.wurzel), "Struktur der Kopie")

@test("Aus der Inorder-Liste entsteht ein entarteter Baum")
def _():
    t = BaumAusListe([38, 3, 71, 34, 61, 87, 44])
    k = BaumAusListe(t.InorderListeGeben())
    eq(hoehe(k.wurzel), 6, "Höhe der Kopie aus der Inorder-Liste")

@test("Leerer Baum")
def _():
    t = BaumAusListe([])
    eq(t.PreorderListeGeben(), [], "Preorder")
    eq(t.InorderListeGeben(), [], "Inorder")
--- hint
`PreorderSammeln`: zuerst `liste.append(self.daten.SchluesselGeben())`, dann links, dann rechts.
--- hint
`BaumAusListe`: `baum = BinBaum()`, für jeden Schlüssel `baum.Einfuegen(Eintrag(s))`, am Ende `return baum`.
--- explain
Fügt man die Preorder-Liste wieder ein, kommt jeder Knoten vor seinen Nachfolgern an die Reihe; die Wurzel wird wieder Wurzel, jeder Teilbaum entsteht an derselben Stelle. Die Inorder-Liste ist sortiert, daraus entsteht eine Kette (entarteter Baum).
:::


:::exercise id=d4-term title="Termbaum als Kompositum (Vertiefung, Aufgabe 5)" level=3 extra=1
Ein Rechenterm als Baum: Zahlen sind Blätter (`Zahl`), Rechenzeichen sind innere Knoten (`Operator`) mit genau zwei Teiltermen. Ergänze `WertGeben()`, `InorderMitKlammern()` (Zeichenkette mit Klammern um jeden Operator-Term) und `PostorderGeben()` (Liste von Zeichenketten).
--- starter
from abc import ABC, abstractmethod


class Term(ABC):
    @abstractmethod
    def WertGeben(self):
        pass

    @abstractmethod
    def InorderMitKlammern(self):
        pass

    @abstractmethod
    def PostorderGeben(self):
        pass


class Zahl(Term):
    def __init__(self, wertNeu):
        self.wert = wertNeu

    def WertGeben(self):
        pass

    def InorderMitKlammern(self):
        pass

    def PostorderGeben(self):
        pass


class Operator(Term):
    def __init__(self, zeichenNeu, linksNeu, rechtsNeu):
        self.zeichen = zeichenNeu
        self.links = linksNeu
        self.rechts = rechtsNeu

    def WertGeben(self):
        pass

    def InorderMitKlammern(self):
        pass

    def PostorderGeben(self):
        pass


# * ( + (5, / (8, 2)), - (9, 6) )
t = Operator("*", Operator("+", Zahl(5), Operator("/", Zahl(8), Zahl(2))), Operator("-", Zahl(9), Zahl(6)))
print(t.WertGeben())
print(t.InorderMitKlammern())
print(t.PostorderGeben())
--- solution
from abc import ABC, abstractmethod


class Term(ABC):
    @abstractmethod
    def WertGeben(self):
        pass

    @abstractmethod
    def InorderMitKlammern(self):
        pass

    @abstractmethod
    def PostorderGeben(self):
        pass


class Zahl(Term):
    def __init__(self, wertNeu):
        self.wert = wertNeu

    def WertGeben(self):
        return self.wert

    def InorderMitKlammern(self):
        return str(self.wert)

    def PostorderGeben(self):
        return [str(self.wert)]


class Operator(Term):
    def __init__(self, zeichenNeu, linksNeu, rechtsNeu):
        self.zeichen = zeichenNeu
        self.links = linksNeu
        self.rechts = rechtsNeu

    def WertGeben(self):
        a = self.links.WertGeben()
        b = self.rechts.WertGeben()
        if self.zeichen == "+":
            return a + b
        if self.zeichen == "-":
            return a - b
        if self.zeichen == "*":
            return a * b
        return a / b

    def InorderMitKlammern(self):
        return "(" + self.links.InorderMitKlammern() + " " + self.zeichen + " " + self.rechts.InorderMitKlammern() + ")"

    def PostorderGeben(self):
        return self.links.PostorderGeben() + self.rechts.PostorderGeben() + [self.zeichen]


# * ( + (5, / (8, 2)), - (9, 6) )
t = Operator("*", Operator("+", Zahl(5), Operator("/", Zahl(8), Zahl(2))), Operator("-", Zahl(9), Zahl(6)))
print(t.WertGeben())
print(t.InorderMitKlammern())
print(t.PostorderGeben())
--- tests
def T():
    return Operator("*", Operator("+", Zahl(5), Operator("/", Zahl(8), Zahl(2))), Operator("-", Zahl(9), Zahl(6)))

@test("Wert des Termbaums aus Aufgabe 5: 27")
def _():
    eq(T().WertGeben(), 27, "WertGeben")
    eq(Zahl(4).WertGeben(), 4, "eine einzelne Zahl")

@test("Inorder mit Klammern")
def _():
    eq(T().InorderMitKlammern(), "((5 + (8 / 2)) * (9 - 6))", "InorderMitKlammern")
    eq(Zahl(7).InorderMitKlammern(), "7", "eine einzelne Zahl ohne Klammern")

@test("Postorder (= UPN)")
def _():
    eq(T().PostorderGeben(), ["5", "8", "2", "/", "+", "9", "6", "-", "*"], "PostorderGeben")

@test("Weitere Terme")
def _():
    u = Operator("-", Zahl(10), Operator("-", Zahl(4), Zahl(1)))
    eq(u.WertGeben(), 7, "10 - (4 - 1)")
    eq(u.InorderMitKlammern(), "(10 - (4 - 1))", "Klammern")
    v = Operator("/", Operator("*", Zahl(3), Zahl(4)), Zahl(6))
    eq(v.WertGeben(), 2, "(3 * 4) / 6")
--- hint
`Zahl`: `WertGeben` gibt `self.wert` zurück, `InorderMitKlammern` gibt `str(self.wert)` zurück, `PostorderGeben` gibt `[str(self.wert)]` zurück.
--- hint
`Operator.WertGeben`: zuerst beide Teilwerte holen, dann je nach `self.zeichen` verrechnen.
--- explain
Den Wert kann ein Operator erst berechnen, wenn beide Teilterme fertig sind: erst links, dann rechts, dann der Knoten selbst. Das ist genau die Postorder-Reihenfolge, und `PostorderGeben` liefert die Umgekehrte Polnische Notation, die man mit einem Stapel auswertet (C5).
:::


## [exam] Klausurtraining

::::exam title="Nutzerverwaltung analysieren (12_III_4_Einstieg)" points=4 kind=N
Die Testumgebung fügt die Nutzer mit den IDs 5781, 4221, 6345, 5799 in dieser Reihenfolge in einen leeren geordneten Binärbaum ein.

a) Zeichne den Baum (nur Schlüssel). (2 P)
b) Nummeriere die Knoten in der Reihenfolge, in der `InorderAusgeben` bzw. `PreorderAusgeben` sie ausgibt. (1 P)
c) Begründe, warum `InorderAusgeben` im Gegensatz zu `Suchen` keine bedingte Anweisung braucht. (1 P)
--- solution
a)
:::diagram bintree
5781(4221,6345(5799,))
:::
b) Inorder: 4221 → 1, 5781 → 2, 5799 → 3, 6345 → 4. Preorder: 5781 → 1, 4221 → 2, 6345 → 3, 5799 → 4.
c) Suchen geht nur einen Weg und muss an jedem Knoten entscheiden, ob links oder rechts. Ein Durchlauf besucht jeden Knoten, also immer beide Nachfolger. Das Ende übernimmt der ABSCHLUSS, der nichts tut.
::::

::::exam title="Durchläufe angeben (Aufgabe 1 a)" points=4 kind=N
Gib Preorder und Inorder für den Stammbaum und den ID-Baum an.

:::diagram bintree
"Luitpold"("Ludwig I."("Max I. Joseph"("Friedrich Michael", "Dorothea"), "Auguste"), "Therese"("Friedrich", "Charlotte"))
:::

:::diagram bintree
38(3(,34),71(61(44,),87))
:::
--- solution
- Stammbaum Preorder: Luitpold, Ludwig I., Max I. Joseph, Friedrich Michael, Dorothea, Auguste, Therese, Friedrich, Charlotte (1 P)
- Stammbaum Inorder: Friedrich Michael, Max I. Joseph, Dorothea, Ludwig I., Auguste, Luitpold, Friedrich, Therese, Charlotte (1 P)
- ID-Baum Preorder: 38, 3, 34, 71, 61, 44, 87 (1 P)
- ID-Baum Inorder: 3, 34, 38, 44, 61, 71, 87 (1 P)
::::

:::exam title="Postorder aus dem Namen (Aufgabe 3)" points=2 kind=N
Beschreibe anhand des Namens, wie ein Postorder-Durchlauf arbeitet, und gib die Postorder des ID-Baums aus der vorigen Aufgabe an.
--- solution
Post = nach: Ein Knoten wird erst behandelt, **nachdem** sein linker und sein rechter Teilbaum durchlaufen sind (1 P). ID-Baum: 34, 3, 44, 61, 87, 71, 38 (1 P).
:::

:::exam title="Wieder einfügen (Aufgabe 1 b)" points=3 kind=N
Die Preorder- und die Inorder-Ausgabe des ID-Baums werden jeweils der Reihe nach in einen leeren Baum eingefügt. Beschreibe die beiden entstehenden Bäume und erkläre, warum sie so verschieden sind.
--- solution
Aus der Preorder-Reihenfolge entsteht **derselbe Baum** wie vorher (1 P): Jeder Knoten wird vor seinen Nachfolgern eingefügt, die Wurzel zuerst, und jeder Knoten landet wieder an seiner Stelle. Die Inorder-Reihenfolge ist **sortiert**: Jeder neue Schlüssel ist größer als alle bisherigen und kommt ganz rechts an, es entsteht eine **entartete** Kette 3 → 34 → … → 87 mit Höhe 6 (7 Ebenen) statt Höhe 3 (2 P).
:::

:::exam title="Welcher Durchlauf zum Speichern? (Aufgabe 1 c)" points=2 kind=N
Begründe knapp, welche Durchlaufart sich zum Speichern eines Baumes eignet.
--- solution
**Preorder** (1 P), weil die Wurzel zuerst und jeder Knoten vor seinen Nachfolgern gespeichert wird; beim Wiedereinfügen entsteht dieselbe Struktur. Inorder ergibt eine sortierte Folge und verliert die Struktur (1 P).
:::

::::::exam title="Gleiche Strukturausgabe (Aufgabe 4 d)" points=3 kind=N
Erläutere, warum die beiden Bäume beim Aufruf von `StrukturAusgeben` dieselbe Konsolenausgabe erzeugen, und schlage eine Abhilfe vor.

:::::cols
:::diagram bintree
clip(car(call,),crab(,cube))
:::
--- col
:::diagram bintree
clip(car(,call),crab(cube,))
:::
:::::
--- solution
`StrukturAusgeben` gibt nur die Knoten in Preorder aus, eingerückt nach ihrer Tiefe (1 P). Die ABSCHLUSS-Objekte geben nichts aus; deshalb sieht man bei car und crab, die nur einen Nachfolger haben, nicht, ob dieser links oder rechts hängt (1 P). Abhilfe: Auch die Abschlüsse geben eine Zeile aus, z. B. `a` (StrukturAusgeben2), oder man schreibt „L:“/„R:“ vor jeden Nachfolger (1 P).
::::::

:::exam title="Jugendliche zählen in Pseudocode (Aufgabe 6)" points=4 kind=S
Gib die Methode `AnzahlJugendlicheBerechnen()` für KNOTEN und ABSCHLUSS in Pseudocode an (jugendlich: jünger als 18) und nenne je eine Gemeinsamkeit und einen Unterschied zu `InorderAusgeben`.
--- solution
```pseudo
// KNOTEN
methode GANZZAHL AnzahlJugendlicheBerechnen()
  anzahl = linkerNf.AnzahlJugendlicheBerechnen() + rechterNf.AnzahlJugendlicheBerechnen()
  falls daten.AlterGeben() < 18 dann
    anzahl = anzahl + 1
  endefalls
  return anzahl
endemethode

// ABSCHLUSS
methode GANZZAHL AnzahlJugendlicheBerechnen()
  return 0
endemethode
```
(2 P für die Methoden.) Gemeinsamkeit: Beide besuchen rekursiv alle Knoten, der Abschluss beendet die Rekursion (1 P). Unterschied: Die Methode gibt einen Wert zurück, der aufsummiert wird, und enthält eine Bedingung; die Reihenfolge spielt keine Rolle (1 P).
:::

:::exam title="StrukturAusgeben in Pseudocode" points=4 kind=S
Gib `StrukturAusgeben(tiefe)` für KNOTEN und ABSCHLUSS sowie den Aufruf in BINBAUM in Pseudocode an. Jeder Schlüssel soll um zwei Leerzeichen je Tiefe eingerückt erscheinen, die Wurzel ohne Einrückung.
--- solution
```pseudo
// BINBAUM
methode StrukturAusgeben()
  wurzel.StrukturAusgeben(0)
endemethode

// KNOTEN
methode StrukturAusgeben(tiefe)
  Konsolenausgabe(tiefe · 2 Leerzeichen + daten.SchlüsselAlsStringGeben())
  linkerNf.StrukturAusgeben(tiefe + 1)
  rechterNf.StrukturAusgeben(tiefe + 1)
endemethode

// ABSCHLUSS
methode StrukturAusgeben(tiefe)
  // nichts tun
endemethode
```
Bewertung: Aufruf mit 0 (1 P), Ausgabe vor den rekursiven Aufrufen, also Preorder (1 P), tiefe + 1 an beide Nachfolger (1 P), Abschluss (1 P).
:::

:::exam title="Anwendungsaufgabe: Online-Shop" points=5 kind=N:2,S:3
Ein Online-Shop speichert seine Bestellungen (Attribute `nummer` und `betrag`) in einem nach der Bestellnummer geordneten Binärbaum mit dem Entwurfsmuster Kompositum.

a) Wähle für zwei Aufgaben den passenden Durchlauf und begründe: (i) eine Liste aller Bestellungen nach Nummer sortiert drucken; (ii) eine Sicherungskopie anlegen, aus der derselbe Baum wieder aufgebaut werden kann. (2 P)
b) Gib in Pseudocode eine Methode `SummeGroßbestellungen(grenze)` für KNOTEN und ABSCHLUSS an, die die Summe aller Beträge liefert, die größer als `grenze` sind. Begründe, warum die Ordnung des Baums hier nicht hilft. (3 P)
--- solution
a) (i) **Inorder**: links – Knoten – rechts liefert im geordneten Baum die aufsteigende Reihenfolge der Nummern (1 P). (ii) **Preorder**: Jeder Knoten wird vor seinen Nachfolgern gespeichert; beim Wiedereinfügen entsteht dieselbe Struktur (1 P).

b)
```pseudo
// KNOTEN
methode ZAHL SummeGroßbestellungen(grenze)
  summe = linkerNf.SummeGroßbestellungen(grenze) + rechterNf.SummeGroßbestellungen(grenze)
  falls daten.BetragGeben() > grenze dann
    summe = summe + daten.BetragGeben()
  endefalls
  return summe
endemethode

// ABSCHLUSS
methode ZAHL SummeGroßbestellungen(grenze)
  return 0
endemethode
```
(2 P.) Der Baum ist nach der **Nummer** geordnet, nicht nach dem Betrag; große Beträge können in jedem Teilbaum stehen, deshalb müssen alle Knoten besucht werden (1 P).
:::

::::exam title="Termbaum (Aufgabe 5)" points=5 kind=N extra=1
:::diagram bintree
*(+(5,/(8,2)),-(9,6))
:::
a) Gib Preorder, Inorder und Postorder an. (2 P)
b) Erkläre, warum die Inorder ohne Klammern nicht eindeutig ist. (2 P)
c) Begründe, welcher Durchlauf zur Berechnung des Werts passt. (1 P)
--- solution
a) Preorder `* + 5 / 8 2 - 9 6`, Inorder `5 + 8 / 2 * 9 - 6`, Postorder `5 8 2 / + 9 6 - *`.
b) Nach Punkt vor Strich ergibt `5 + 8 / 2 · 9 − 6` den Wert 35. Der Baum meint aber (5 + 8/2) · (9 − 6) = 27. Ohne Klammern geht die Struktur verloren.
c) Postorder: Ein Rechenzeichen kann erst angewendet werden, wenn beide Teilterme berechnet sind (erst links, dann rechts, dann der Knoten).
::::
