---
id: e3
num: E3
part: E
title: Entwurfsmuster im Überblick
short: Entwurfsmuster
lead: Kompositum, Trennung von Struktur und Daten, MVC und das abstrakte DATENELEMENT sind dir in den Kapiteln II und III schon begegnet. Diese Lektion fasst sie als Entwurfsmuster zusammen und legt den Schwerpunkt auf das, was deine Lehrkraft für die Klausur betont hat, nämlich warum man sie einsetzt.
minutes: 50
uses: [c2, c4, d3, a9]
goals:
  - erklären, was ein Entwurfsmuster ist und warum man Entwurfsmuster kennen sollte
  - die Rollen im Kompositum benennen und seinen Vorteil begründen
  - die Trennung von Struktur und Daten mit einer abstrakten Klasse DATENELEMENT begründen
  - MVC beschreiben und die Trennung nach Aufgabenbereichen erklären
---

## [logic] Was ist ein Entwurfsmuster?

Ein **Entwurfsmuster** (*design pattern*) ist eine **bewährte, wiederverwendbare Lösungsschablone für ein immer wiederkehrendes Entwurfsproblem**. Es beschreibt, welche Klassen mit welchen Beziehungen und Aufgaben zusammenarbeiten, unabhängig von einer bestimmten Programmiersprache, und es hat einen **Namen**.

**Warum Entwurfsmuster kennen?**

- **Gemeinsames Vokabular:** „Wir machen das als Kompositum“ sagt einem Team in einem Satz, wie die Klassen aufgebaut sind.
- **Erprobte Qualität:** Das Muster ist vielfach erprobt; bekannte Fallstricke sind gelöst.
- **Lesbarer, wartbarer, erweiterbarer Code:** Wer das Muster kennt, versteht fremden Code schneller und kann ihn gezielt erweitern.
- **Schnellerer Entwurf:** Man muss die Lösung nicht jedes Mal neu erfinden.

## [logic] Das Kompositum

:::diagram classes caption="Das allgemeine Kompositum"
class KLIENT @0,0 | | 
abstract KOMPONENTE @1.3,0 | | Operation() {abstract}
class BLATT @0.8,1.3 | | Operation()
class KOMPOSITUM @1.9,1.3 | | Operation()
assoc KLIENT -> KOMPONENTE : benutzt [1]
inherit BLATT -> KOMPONENTE
inherit KOMPOSITUM -> KOMPONENTE
assoc KOMPOSITUM -> KOMPONENTE : teile [*]
:::

| Rolle | Liste (C4) | Binärbaum (D3) | Quadtree (D5) | Speisekarte (unten) |
|---|---|---|---|---|
| Komponente | LISTENELEMENT | BAUMELEMENT | QUADKNOTEN | BESTANDTEIL |
| Kompositum | KNOTEN (1 Nachfolger) | KNOTEN (2 Nachfolger) | GRAUERKNOTEN (4) | MENÜ (beliebig viele) |
| Blatt | ABSCHLUSS | ABSCHLUSS | BLATT (S/W) | GERICHT |
| Klient | LISTE | BINBAUM | Bildprogramm | Restaurant |

:::key title="Warum das Kompositum? (deine Lehrkraft)"
Ohne Kompositum muss jede Methode die „nervige“ Prüfung machen, ob der nächste Knoten überhaupt existiert, sonst gibt es einen Laufzeitfehler mit `None`. Mit dem Kompositum hat jeder Knoten **immer** einen Nachfolger, entweder einen weiteren KNOTEN oder den ABSCHLUSS. Der ABSCHLUSS (bzw. das Blatt) beendet die Rekursion: Er tut nichts oder gibt einen neutralen Wert zurück (0, nichts). So gibt es keine Sonderfälle mehr, und jede Methode besteht nur aus wenigen Zeilen.
:::

## [logic] Trennung von Struktur und Daten

Deine Lehrkraft sieht hier den Schwerpunkt bei der **Motivation**, weniger bei der Umsetzung.

Die **Struktur** (Liste, Warteschlange, Baum mit all ihren Methoden) soll **völlig unabhängig** von den gespeicherten Daten sein und umgekehrt. Deshalb speichert ein KNOTEN seine Daten nicht selbst, sondern verweist auf ein Objekt einer **abstrakten Klasse DATENELEMENT**. Von ihr erben die konkreten Datenklassen, z. B. PATIENT oder HANDBALLSPIEL. Die Struktur ruft nur Methoden auf, die jedes DATENELEMENT hat (`InformationAusgeben`, `SchlüsselIstGleich` …).

::::cols
#### So stand es meist im Unterricht (vereinfacht)
:::diagram classes
class KNOTEN @0,0 | | 
class PATIENT @1.2,0 | name | 
assoc KNOTEN -> PATIENT : daten [1]
:::
--- col
#### So ist es eigentlich gemeint
:::diagram classes
class KNOTEN @0,0 | | 
abstract DATENELEMENT @1.2,0 | | InformationAusgeben() {abstract}
class PATIENT @0.7,1.1 | name | InformationAusgeben()
class HANDBALLSPIEL @1.7,1.1 | termin | InformationAusgeben()
assoc KNOTEN -> DATENELEMENT : daten [1]
inherit PATIENT -> DATENELEMENT
inherit HANDBALLSPIEL -> DATENELEMENT
:::
::::

**Vorteile:**

- **Wiederverwendung:** Dieselben Listenklassen funktionieren für Patienten, Handballspiele, Bücher, ohne eine Zeile zu ändern.
- **Unabhängige Änderung und Tests:** Datenklasse und Struktur können getrennt geändert und getestet werden.
- **Datenschutz** (Kommentar deiner Lehrkraft im Glossar): Die Struktur und alle, die sie steuern, haben keinen direkten Zugriff auf z. B. die Patientenakten.

## [logic] Model – View – Controller

MVC trennt Programme mit Benutzeroberfläche nach **Aufgabenbereichen**:

| Teil | Aufgabe | im Wartezimmer-Beispiel |
|---|---|---|
| **Model** | Daten und Logik, weiß nichts von der Darstellung | die Warteschlange mit den Patienten |
| **View** | Darstellung der Daten | die Anzeige am Bildschirm im Wartezimmer |
| **Controller** | nimmt Eingaben entgegen und ändert damit das Model | die Knöpfe am Empfang („nächster Patient“) |

So lässt sich z. B. die Anzeige austauschen (Bildschirm, App, Ausdruck), ohne die Warteschlange zu ändern; verschiedene Personen können an verschiedenen Teilen arbeiten; das Model lässt sich ohne Oberfläche testen. Das ist dieselbe Idee wie bei der Trennung von Struktur und Daten: **eine Klasse, ein Aufgabenbereich**.

## [logic] Vererbung, abstrakte Klasse, Schnittstelle (12_II_3_Aufgabe_1)

Ausführlich in [A9](#a9). Kurz: Eine **Oberklasse** vererbt Attribute und Methoden mit Code. Eine **abstrakte Klasse** kann nicht selbst Objekte erzeugen und schreibt ihren Unterklassen abstrakte Methoden vor (LISTENELEMENT, DATENELEMENT). Eine **Schnittstelle** enthält nur Methodenköpfe; Python hat dafür kein eigenes Schlüsselwort und verwendet abstrakte Klassen mit `ABC` und `@abstractmethod`.

## [logic] Zwei weitere Muster (Zusatz)

- **Adapter:** passt die Schnittstelle einer vorhandenen Klasse an die Schnittstelle an, die ein Programm erwartet, wie ein Reisestecker. Beispiel: Eine fremde Klasse `Buchdaten` hat `titel()` statt `InformationAusgeben()`; eine Adapterklasse erbt von DATENELEMENT und leitet `InformationAusgeben()` an `titel()` weiter.
- **Beobachter (Observer):** Objekte melden sich bei einem anderen an und werden bei jeder Änderung benachrichtigt; MVC nutzt das oft, damit die View sich bei jeder Änderung des Models neu zeichnet.

:::quiz
Welche Aussage über das Kompositum stimmt?
- [ ] Das Blatt verweist auf die abstrakte Komponente
- [x] Der Klient kennt nur die abstrakte Komponente und muss nicht wissen, ob er ein Blatt oder ein Kompositum anspricht
- [ ] Ein Kompositum hat immer genau zwei Teile
- [ ] Ohne Kompositum ist Rekursion in Listen unmöglich
--- explain
Gerade das macht das Muster aus: Blatt und Kompositum verstehen dieselben Nachrichten. Wie viele Teile ein Kompositum hat, hängt von der Anwendung ab (Liste 1, Binärbaum 2, Quadtree 4, Menü beliebig viele). Rekursion in Listen geht auch mit `None`-Prüfungen, nur umständlicher.
:::

## [python] Python-Blöcke

:::exercise id=e3-mvc title="Model, View, Controller im Kleinen" level=2
Ein Zähler nach dem MVC-Muster: `ZaehlerModel` speichert nur den Wert (`Erhoehen`, `Zuruecksetzen`, `WertGeben`) und gibt **nichts** aus. `KonsolenView.Anzeigen(model)` gibt `Stand: <wert>` aus und verändert nichts. `Controller.Eingabe(befehl)` verarbeitet `"+"` (erhöhen) und `"0"` (zurücksetzen), ignoriert alles andere und lässt danach die View anzeigen.
--- starter
class ZaehlerModel:
    def __init__(self):
        pass

    def Erhoehen(self):
        pass

    def Zuruecksetzen(self):
        pass

    def WertGeben(self):
        pass


class KonsolenView:
    def Anzeigen(self, model):
        pass


class Controller:
    def __init__(self, modelNeu, viewNeu):
        pass

    def Eingabe(self, befehl):
        pass


c = Controller(ZaehlerModel(), KonsolenView())
for b in ["+", "+", "x", "0", "+"]:
    c.Eingabe(b)
--- solution
class ZaehlerModel:
    def __init__(self):
        self.wert = 0

    def Erhoehen(self):
        self.wert = self.wert + 1

    def Zuruecksetzen(self):
        self.wert = 0

    def WertGeben(self):
        return self.wert


class KonsolenView:
    def Anzeigen(self, model):
        print("Stand:", model.WertGeben())


class Controller:
    def __init__(self, modelNeu, viewNeu):
        self.model = modelNeu
        self.view = viewNeu

    def Eingabe(self, befehl):
        if befehl == "+":
            self.model.Erhoehen()
        elif befehl == "0":
            self.model.Zuruecksetzen()
        self.view.Anzeigen(self.model)


c = Controller(ZaehlerModel(), KonsolenView())
for b in ["+", "+", "x", "0", "+"]:
    c.Eingabe(b)
--- tests
@test("Model: zählt und gibt nichts aus")
def _():
    m = ZaehlerModel()
    out = printed(lambda: (m.Erhoehen(), m.Erhoehen()))
    eq(m.WertGeben(), 2, "nach zweimal Erhoehen")
    eq(out, "", "Das Model darf nichts ausgeben (das ist Aufgabe der View)")
    m.Zuruecksetzen()
    eq(m.WertGeben(), 0, "nach Zuruecksetzen")

@test("View: zeigt an und verändert nichts")
def _():
    m = ZaehlerModel(); m.Erhoehen()
    eq(lines(printed(lambda: KonsolenView().Anzeigen(m))), ["Stand: 1"], "Anzeige")
    eq(m.WertGeben(), 1, "Die View darf das Model nicht verändern")

@test("Controller: Eingaben + + x 0 +")
def _():
    c = Controller(ZaehlerModel(), KonsolenView())
    out = printed(lambda: [c.Eingabe(b) for b in ["+", "+", "x", "0", "+"]])
    eq(lines(out), ["Stand: 1", "Stand: 2", "Stand: 2", "Stand: 0", "Stand: 1"], "Ausgaben")

@test("Die View ist austauschbar")
def _():
    class SternView:
        def Anzeigen(self, model):
            print("*" * model.WertGeben())
    c = Controller(ZaehlerModel(), SternView())
    out = printed(lambda: [c.Eingabe("+") for _ in range(3)])
    eq(lines(out), ["*", "**", "***"], "Ausgaben mit einer anderen View")
--- hint
Das Model kennt weder View noch Controller. Der Controller speichert Model und View als Attribute.
--- hint
`Eingabe`: zuerst das Model ändern (oder nicht), dann `self.view.Anzeigen(self.model)`.
--- explain
Jede Klasse hat genau einen Aufgabenbereich: Daten und Logik (Model), Darstellung (View), Eingaben (Controller). Deshalb lässt sich die View austauschen, ohne Model oder Controller zu ändern, wie der letzte Test mit der Sternchen-Anzeige zeigt.
:::


:::exercise id=e3-menue title="Ein Kompositum, das kein Baum aus der Schule ist: die Speisekarte" level=2
Eine Speisekarte besteht aus Gerichten und Menüs; ein Menü kann Gerichte **und weitere Menüs** enthalten. Ergänze `PreisGeben()`, `AnzahlGerichteGeben()` und `Ausgeben(tiefe)` (zwei Leerzeichen je Tiefe; ein Gericht als `Name Preis`) in `Gericht` (Blatt) und `Menue` (Kompositum).
--- starter
from abc import ABC, abstractmethod


class Bestandteil(ABC):
    @abstractmethod
    def PreisGeben(self):
        pass

    @abstractmethod
    def AnzahlGerichteGeben(self):
        pass

    @abstractmethod
    def Ausgeben(self, tiefe):
        pass


class Gericht(Bestandteil):
    def __init__(self, nameNeu, preisNeu):
        self.name = nameNeu
        self.preis = preisNeu

    def PreisGeben(self):
        pass

    def AnzahlGerichteGeben(self):
        pass

    def Ausgeben(self, tiefe):
        pass


class Menue(Bestandteil):
    def __init__(self, nameNeu):
        self.name = nameNeu
        self.teile = []

    def Hinzufuegen(self, teil):
        self.teile.append(teil)

    def PreisGeben(self):
        pass

    def AnzahlGerichteGeben(self):
        pass

    def Ausgeben(self, tiefe):
        pass


mittag = Menue("Mittagsmenü")
mittag.Hinzufuegen(Gericht("Suppe", 3.5))
haupt = Menue("Hauptgang")
haupt.Hinzufuegen(Gericht("Nudeln", 6.0))
haupt.Hinzufuegen(Gericht("Salat", 2.5))
mittag.Hinzufuegen(haupt)
mittag.Hinzufuegen(Gericht("Eis", 2.0))
mittag.Ausgeben(0)
print(mittag.PreisGeben(), mittag.AnzahlGerichteGeben())
--- solution
from abc import ABC, abstractmethod


class Bestandteil(ABC):
    @abstractmethod
    def PreisGeben(self):
        pass

    @abstractmethod
    def AnzahlGerichteGeben(self):
        pass

    @abstractmethod
    def Ausgeben(self, tiefe):
        pass


class Gericht(Bestandteil):
    def __init__(self, nameNeu, preisNeu):
        self.name = nameNeu
        self.preis = preisNeu

    def PreisGeben(self):
        return self.preis

    def AnzahlGerichteGeben(self):
        return 1

    def Ausgeben(self, tiefe):
        print("  " * tiefe + self.name + " " + str(self.preis))


class Menue(Bestandteil):
    def __init__(self, nameNeu):
        self.name = nameNeu
        self.teile = []

    def Hinzufuegen(self, teil):
        self.teile.append(teil)

    def PreisGeben(self):
        summe = 0
        for t in self.teile:
            summe = summe + t.PreisGeben()
        return summe

    def AnzahlGerichteGeben(self):
        anzahl = 0
        for t in self.teile:
            anzahl = anzahl + t.AnzahlGerichteGeben()
        return anzahl

    def Ausgeben(self, tiefe):
        print("  " * tiefe + self.name)
        for t in self.teile:
            t.Ausgeben(tiefe + 1)


mittag = Menue("Mittagsmenü")
mittag.Hinzufuegen(Gericht("Suppe", 3.5))
haupt = Menue("Hauptgang")
haupt.Hinzufuegen(Gericht("Nudeln", 6.0))
haupt.Hinzufuegen(Gericht("Salat", 2.5))
mittag.Hinzufuegen(haupt)
mittag.Hinzufuegen(Gericht("Eis", 2.0))
mittag.Ausgeben(0)
print(mittag.PreisGeben(), mittag.AnzahlGerichteGeben())
--- tests
def beispiel():
    m = Menue("Mittagsmenü")
    m.Hinzufuegen(Gericht("Suppe", 3.5))
    h = Menue("Hauptgang")
    h.Hinzufuegen(Gericht("Nudeln", 6.0))
    h.Hinzufuegen(Gericht("Salat", 2.5))
    m.Hinzufuegen(h)
    m.Hinzufuegen(Gericht("Eis", 2.0))
    return m

@test("Preis und Anzahl der Gerichte")
def _():
    m = beispiel()
    eq(m.PreisGeben(), 14.0, "Preis des Mittagsmenüs")
    eq(m.AnzahlGerichteGeben(), 4, "Anzahl Gerichte")
    eq(Gericht("Tee", 1.5).PreisGeben(), 1.5, "ein einzelnes Gericht")

@test("Leeres Menü und tief verschachtelte Menüs")
def _():
    eq(Menue("leer").PreisGeben(), 0, "leeres Menü")
    eq(Menue("leer").AnzahlGerichteGeben(), 0, "leeres Menü")
    a = Menue("a"); b = Menue("b"); c = Menue("c")
    c.Hinzufuegen(Gericht("x", 1)); b.Hinzufuegen(c); a.Hinzufuegen(b); a.Hinzufuegen(Gericht("y", 2))
    eq((a.PreisGeben(), a.AnzahlGerichteGeben()), (3, 2), "drei Ebenen")

@test("Ausgabe eingerückt nach Tiefe")
def _():
    eq(lines(printed(lambda: beispiel().Ausgeben(0))),
       ["Mittagsmenü", "  Suppe 3.5", "  Hauptgang", "    Nudeln 6.0", "    Salat 2.5", "  Eis 2.0"], "Ausgabe")
--- hint
Ein Gericht antwortet direkt: Preis, Anzahl 1, eine Zeile.
--- hint
Ein Menü fragt jeden seiner Bestandteile und summiert; ob ein Bestandteil ein Gericht oder ein Menü ist, muss es nicht wissen.
--- explain
Das ist dasselbe Muster wie Liste und Baum: Die abstrakte Komponente `Bestandteil` legt fest, welche Nachrichten alle verstehen. Das Blatt antwortet selbst, das Kompositum leitet an seine Teile weiter. Anders als bei der Liste hat das Kompositum hier beliebig viele Teile.
:::


## [exam] Klausurtraining

:::exam title="Entwurfsmuster allgemein" points=2 kind=N
Erkläre, was man unter einem Entwurfsmuster versteht.
--- solution
Eine bewährte, wiederverwendbare Lösungsschablone für ein häufig wiederkehrendes Entwurfsproblem (1 P); sie beschreibt Klassen, ihre Beziehungen und Aufgaben unabhängig von der Programmiersprache und hat einen Namen (1 P).
:::

:::exam title="Warum Entwurfsmuster kennen?" points=3 kind=N
Begründe, warum es für Informatikerinnen und Informatiker sinnvoll ist, Entwurfsmuster zu kennen.
--- solution
Je 1 P, z. B.: gemeinsames Vokabular, man verständigt sich schnell; erprobte Lösungen mit weniger Fehlern; Code wird lesbarer, wartbarer und erweiterbar; man versteht fremden Code schneller; Entwurf geht schneller.
:::

:::exam title="Warum Struktur und Daten trennen?" points=3 kind=N
In einer Arztpraxis speichert jeder KNOTEN direkt einen PATIENTEN. Dieselbe Warteschlange soll auch für die Spiele eines Handballvereins (HANDBALLSPIEL) genutzt werden. Erläutere, wie die Trennung von Struktur und Daten das ermöglicht, und nenne zwei Vorteile.
--- solution
Eine abstrakte Klasse DATENELEMENT wird eingeführt; KNOTEN verweist nur auf ein DATENELEMENT; PATIENT und HANDBALLSPIEL erben davon und implementieren die Methoden, die die Struktur aufruft, z. B. `InformationAusgeben()` (1 P). Vorteile, je 1 P: Die Listenklassen werden unverändert wiederverwendet; Struktur und Daten lassen sich unabhängig ändern und testen; die Struktur hat keinen direkten Zugriff auf die Patientendaten (Datenschutz).
:::

:::exam title="Was spart das Kompositum?" points=2 kind=N
Erkläre, welches Problem das Entwurfsmuster Kompositum bei Listen und Bäumen löst.
--- solution
Ohne Kompositum muss jede Methode prüfen, ob der Nachfolger existiert (`nichts`/`None`), sonst gibt es Laufzeitfehler (1 P). Mit Kompositum hat jeder Knoten immer einen Nachfolger, der ABSCHLUSS beendet die Rekursion mit „nichts tun“ oder einem neutralen Wert; es gibt keine Sonderfälle mehr, die Methoden werden kurz (1 P).
:::

:::exam title="Rollen im Kompositum" points=3 kind=N
Ordne den Rollen des Entwurfsmusters Kompositum die Klassen eines Binärbaums zu und erkläre, welche Klasse das Ende der Rekursion übernimmt.
--- solution
Komponente: BAUMELEMENT (abstrakt); Kompositum: KNOTEN; Blatt: ABSCHLUSS; Klient: BINBAUM (2 P). Das Rekursionsende übernimmt der ABSCHLUSS, der die Nachrichten selbst beantwortet, ohne weiterzuleiten (1 P).
:::

::::exam title="Klassendiagramm mit DATENELEMENT" points=4 kind=N
Zeichne das Klassendiagramm einer Warteschlange WARTEZIMMER, die eine LISTE mit dem Kompositum nutzt und Patienten getrennt von der Struktur speichert. Methoden genügen bei LISTE (`HintenEinfügen`, `AnfangEntfernen`).
--- solution
:::diagram classes
class WARTEZIMMER @0,0 | | PatientAufnehmen(p); NächsterPatient(): PATIENT
class LISTE @1.25,0 | anfang: LISTENELEMENT | HintenEinfügen(d); AnfangEntfernen(): DATENELEMENT
abstract LISTENELEMENT @2.5,0 | | HintenEinfügen(d): LISTENELEMENT {abstract}
class KNOTEN @2.1,1.2 | | HintenEinfügen(d): LISTENELEMENT
class ABSCHLUSS @3.1,1.2 | | HintenEinfügen(d): LISTENELEMENT
abstract DATENELEMENT @0.9,1.2 | | InformationAusgeben() {abstract}
class PATIENT @0.9,2.3 | name | InformationAusgeben()
assoc WARTEZIMMER -> LISTE : patienten [1]
assoc LISTE -> LISTENELEMENT : anfang [1]
inherit KNOTEN -> LISTENELEMENT
inherit ABSCHLUSS -> LISTENELEMENT
assoc KNOTEN -> LISTENELEMENT : nachfolger [1]
assoc KNOTEN -> DATENELEMENT : daten [1]
inherit PATIENT -> DATENELEMENT
:::
Bewertung: Kompositum mit abstraktem LISTENELEMENT (1 P), Nachfolger-Assoziation mit Multiplizität 1 (1 P), Trennung über abstraktes DATENELEMENT mit Vererbung (1 P), WARTEZIMMER nutzt LISTE (1 P). Die vereinfachte Variante KNOTEN → PATIENT ohne DATENELEMENT gibt höchstens die Hälfte im dritten Punkt.
::::

:::exam title="MVC (12_II_2_Aufgabe_7)" points=3 kind=N
Beschreibe den Aufbau des Entwurfsmusters MVC und inwiefern darin die Trennung nach Aufgabenbereichen zum Tragen kommt.
--- solution
Model: Daten und Logik; View: Darstellung; Controller: verarbeitet Eingaben und ändert das Model (2 P). Jeder Teil hat genau einen Aufgabenbereich; deshalb lässt sich z. B. die Darstellung austauschen, ohne Model oder Controller zu ändern, Teams können parallel arbeiten, und das Model lässt sich ohne Oberfläche testen (1 P).
:::

:::exam title="Vererbung, abstrakte Klasse, Schnittstelle" points=3 kind=N
Grenze Vererbung, Vererbung mit abstrakten Klassen und Schnittstelle voneinander ab und gib zu den letzten beiden ein Beispiel aus dem Kurs an.
--- solution
Vererbung: Unterklasse übernimmt Attribute und Methoden mit Code einer normalen Oberklasse (1 P). Abstrakte Klasse: keine eigenen Objekte, schreibt abstrakte Methoden vor, kann aber auch Code enthalten, z. B. LISTENELEMENT (1 P). Schnittstelle: nur Methodenköpfe, keine Attribute, z. B. DATENELEMENT als Vereinbarung, welche Methoden Daten anbieten müssen; in Python mit `ABC` und `@abstractmethod` umgesetzt (1 P).
:::
