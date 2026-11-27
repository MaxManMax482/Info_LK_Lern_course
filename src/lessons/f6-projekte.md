---
id: f6
num: F6
part: F
title: Projekte von Grund auf
short: Projekte
lead: Zwei vollständige Projekte, bei denen du alle Klassen selbst schreibst, ohne Vorlage, wie bei den großen Aufgaben in mebis. Zu jedem gibt es ein Lastenheft, eine Entwurfsaufgabe auf Papier mit Musterlösung und einen leeren Python-Block mit ausführlichen Tests. Projekt 1 ist eine Wetterstation mit einer Liste, Projekt 2 eine Kundenverwaltung mit einem Binärbaum.
minutes: 150
uses: [c4, d3, e1, e3]
goals:
  - aus einem Lastenheft die Klassen, Beziehungen und Methoden eines Projekts entwerfen
  - ein Projekt mit Kompositum, Trennung von Struktur und Daten und abstrakten Klassen vollständig in Python umsetzen
  - nicht-funktionale Anforderungen (Laufzeit) mit der Wahl der Datenstruktur begründen
---

## [intro] So arbeitest du an den Projekten

Geh vor wie im Wasserfallmodell im Kleinen: **Analyse** (Lastenheft lesen, Anforderungen herausschreiben), **Entwurf** (Klassendiagramm auf Papier, mit der Musterlösung vergleichen), **Implementierung** (Klasse für Klasse, nach jeder Klasse kurz selbst testen), **Test** („Prüfen“). Die Tests sagen dir genau, welche Anforderung noch fehlt.

## [logic] Projekt 1: Wetterstation

**Lastenheft.** *Ausgangssituation:* Eine Schulwetterstation liefert laufend Messwerte. Bisher werden sie in einem Feld fester Größe gespeichert; bei Ausfällen bleiben Lücken, und das Feld läuft über. *Ziel:* Die Messwerte werden in Ankunftsreihenfolge in einer dynamischen Liste gespeichert und einmal pro Stunde ausgewertet.

*Funktionale Anforderungen:*

1. Es gibt **Temperaturwerte** (Grad Celsius, Kommazahl) und **Luftdruckwerte** (Hektopascal, ganze Zahl); jeder Messwert hat einen Zeitpunkt (ganze Zahl).
2. Ein neuer Messwert wird **hinten** angefügt.
3. Ausgewertet werden: **Anzahl** aller Messwerte, **Durchschnittstemperatur** (nur Temperaturwerte; gibt es keinen, ist das Ergebnis „nichts“, nicht 0), **höchste Temperatur** (ebenso „nichts“, wenn es keine gibt).
4. Die **ältesten k Messwerte** können gelöscht werden; sind es weniger als k, wird die Liste leer.
5. Alle Messwerte können ausgegeben werden, einer pro Zeile.

*Vorgaben (Pflichtenheft):* Python; Kompositum mit `Listenelement`, `Knoten`, `Abschluss`; die Liste heißt `Messreihe` mit `anfang`; Trennung von Struktur und Daten über die abstrakte Klasse `Messwert` (Methoden `ZeitGeben()`, abstrakt `IstTemperatur()` und `InformationAusgeben()`) mit den Unterklassen `Temperaturwert(zeit, celsius)` und `Druckwert(zeit, hpa)`, beide mit `WertGeben()`. Methoden der `Messreihe`: `HintenEinfuegen(m)`, `AnzahlGeben()`, `DurchschnittstemperaturGeben()`, `HoechsteTemperaturGeben()`, `AeltesteEntfernen(k)`, `InformationAusgeben()`. `Knoten` und `Abschluss` arbeiten **rekursiv, ohne Schleifen**.

:::tip title="Warum eine Liste und kein Feld?"
Die Anzahl der Messwerte ist nicht im Voraus bekannt und schwankt. Eine Liste wächst und schrumpft mit; vorne löschen und hinten anfügen geht ohne Verschieben und ohne Lücken.
:::

## [exam] Projekt 1: Entwurf auf Papier

::::exam title="Klassendiagramm der Wetterstation" points=4 kind=N
Zeichne das Klassendiagramm nach dem Pflichtenheft mit allen Klassen, Vererbungen, Assoziationen und Multiplizitäten. Bei LISTENELEMENT genügen die Methodennamen.
--- solution
:::diagram classes
class MESSREIHE @0.3,0 | anfang: LISTENELEMENT | HintenEinfügen(m); AnzahlGeben(); DurchschnittstemperaturGeben(); HöchsteTemperaturGeben(); ÄltesteEntfernen(k); InformationAusgeben()
abstract LISTENELEMENT @1.75,0 | | HintenEinfügen(m) {abstract}; AnzahlGeben() {abstract}; TemperaturSummeGeben() {abstract}; TemperaturAnzahlGeben() {abstract}; …
class KNOTEN @1.3,1.35 | daten: MESSWERT; nachfolger: LISTENELEMENT | 
class ABSCHLUSS @2.4,1.35 | | 
abstract MESSWERT @0.55,2.4 | zeit | ZeitGeben(); IstTemperatur() {abstract}; InformationAusgeben() {abstract}
class TEMPERATURWERT @0,3.5 | celsius | WertGeben(); IstTemperatur()
class DRUCKWERT @1.1,3.5 | hpa | WertGeben(); IstTemperatur()
assoc MESSREIHE -> LISTENELEMENT : anfang [1]
inherit KNOTEN -> LISTENELEMENT
inherit ABSCHLUSS -> LISTENELEMENT
assoc KNOTEN -> LISTENELEMENT : nachfolger [1]
assoc KNOTEN -> MESSWERT : daten [1]
inherit TEMPERATURWERT -> MESSWERT
inherit DRUCKWERT -> MESSWERT
:::
Kompositum (1 P), Trennung von Struktur und Daten über MESSWERT (1 P), Vererbung mit abstrakter Klasse (1 P), Multiplizitäten und Richtungen (1 P).
::::

:::exam title="Durchschnitt ohne Temperaturwerte" points=2 kind=N
Begründe, warum `DurchschnittstemperaturGeben()` bei einer Messreihe ohne Temperaturwerte „nichts“ statt 0 zurückgeben soll, und beschreibe, wie die Methode den Durchschnitt mit rekursiven Hilfsmethoden berechnet.
--- solution
0 °C ist eine echte Temperatur; ein Rückgabewert 0 wäre von einem echten Durchschnitt nicht zu unterscheiden und würde z. B. Frostwarnungen auslösen (1 P). Die Messreihe holt rekursiv die Summe und die Anzahl der Temperaturwerte (Druckwerte zählen jeweils nicht mit); ist die Anzahl 0, gibt sie „nichts“ zurück, sonst Summe / Anzahl (1 P).
:::

## [python] Projekt 1: Umsetzung

:::exercise id=f6-wetterstation title="Projekt 1: Wetterstation von Grund auf" level=3
Setze das Lastenheft oben vollständig um. Der Editor ist leer; schreib alle Klassen selbst. Die Prüfungen testen das Verhalten der `Messreihe`, die Vererbung, das Kompositum (kein `None`, ein `Abschluss` am Ende) und dass `Knoten` und `Abschluss` rekursiv ohne Schleifen arbeiten.
--- starter
# Projekt 1: Wetterstation
# Schreibe alle Klassen selbst: Messwert, Temperaturwert, Druckwert,
# Listenelement, Knoten, Abschluss, Messreihe (siehe Lastenheft oben).
# Teste dein Programm mit eigenen Aufrufen hier unten.
--- solution
from abc import ABC, abstractmethod


# ---------------------------------------------------------------- Daten
class Messwert(ABC):
    def __init__(self, zeitNeu):
        self.zeit = zeitNeu

    def ZeitGeben(self):
        return self.zeit

    @abstractmethod
    def IstTemperatur(self):
        pass

    @abstractmethod
    def InformationAusgeben(self):
        pass


class Temperaturwert(Messwert):
    def __init__(self, zeitNeu, celsiusNeu):
        super().__init__(zeitNeu)
        self.celsius = celsiusNeu

    def IstTemperatur(self):
        return True

    def WertGeben(self):
        return self.celsius

    def InformationAusgeben(self):
        print(f"{self.zeit}: {self.celsius} °C")


class Druckwert(Messwert):
    def __init__(self, zeitNeu, hpaNeu):
        super().__init__(zeitNeu)
        self.hpa = hpaNeu

    def IstTemperatur(self):
        return False

    def WertGeben(self):
        return self.hpa

    def InformationAusgeben(self):
        print(f"{self.zeit}: {self.hpa} hPa")


# ---------------------------------------------------------------- Struktur (Kompositum)
class Listenelement(ABC):
    @abstractmethod
    def HintenEinfuegen(self, m):
        pass

    @abstractmethod
    def AnzahlGeben(self):
        pass

    @abstractmethod
    def TemperaturSummeGeben(self):
        pass

    @abstractmethod
    def TemperaturAnzahlGeben(self):
        pass

    @abstractmethod
    def HoechsteTemperaturGeben(self):
        pass

    @abstractmethod
    def AeltesteEntfernen(self, k):
        pass

    @abstractmethod
    def InformationAusgeben(self):
        pass


class Abschluss(Listenelement):
    def HintenEinfuegen(self, m):
        return Knoten(m, self)

    def AnzahlGeben(self):
        return 0

    def TemperaturSummeGeben(self):
        return 0

    def TemperaturAnzahlGeben(self):
        return 0

    def HoechsteTemperaturGeben(self):
        return None

    def AeltesteEntfernen(self, k):
        return self

    def InformationAusgeben(self):
        pass


class Knoten(Listenelement):
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, m):
        self.nachfolger = self.nachfolger.HintenEinfuegen(m)
        return self

    def AnzahlGeben(self):
        return 1 + self.nachfolger.AnzahlGeben()

    def TemperaturSummeGeben(self):
        s = self.nachfolger.TemperaturSummeGeben()
        if self.daten.IstTemperatur():
            s = s + self.daten.WertGeben()
        return s

    def TemperaturAnzahlGeben(self):
        a = self.nachfolger.TemperaturAnzahlGeben()
        if self.daten.IstTemperatur():
            a = a + 1
        return a

    def HoechsteTemperaturGeben(self):
        rest = self.nachfolger.HoechsteTemperaturGeben()
        if not self.daten.IstTemperatur():
            return rest
        if rest is None or self.daten.WertGeben() > rest:
            return self.daten.WertGeben()
        return rest

    def AeltesteEntfernen(self, k):
        if k <= 0:
            return self
        return self.nachfolger.AeltesteEntfernen(k - 1)

    def InformationAusgeben(self):
        self.daten.InformationAusgeben()
        self.nachfolger.InformationAusgeben()


class Messreihe:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, m):
        self.anfang = self.anfang.HintenEinfuegen(m)

    def AnzahlGeben(self):
        return self.anfang.AnzahlGeben()

    def DurchschnittstemperaturGeben(self):
        n = self.anfang.TemperaturAnzahlGeben()
        if n == 0:
            return None
        return self.anfang.TemperaturSummeGeben() / n

    def HoechsteTemperaturGeben(self):
        return self.anfang.HoechsteTemperaturGeben()

    def AeltesteEntfernen(self, k):
        self.anfang = self.anfang.AeltesteEntfernen(k)

    def InformationAusgeben(self):
        self.anfang.InformationAusgeben()


r = Messreihe()
r.HintenEinfuegen(Temperaturwert(1, 2.0))
r.HintenEinfuegen(Druckwert(2, 1013))
r.HintenEinfuegen(Temperaturwert(3, 4.1))
r.InformationAusgeben()
print(r.AnzahlGeben(), r.DurchschnittstemperaturGeben(), r.HoechsteTemperaturGeben())
--- tests
import ast, math

def reihe(*werte):
    r = Messreihe()
    for i, w in enumerate(werte):
        r.HintenEinfuegen(Temperaturwert(i, w) if isinstance(w, float) else Druckwert(i, w))
    return r

def klassen():
    return {c.name: c for c in ast.walk(ast.parse(SOURCE)) if isinstance(c, ast.ClassDef)}

@test("Alle Klassen vorhanden, Messwert und Listenelement abstrakt")
def _():
    for name in ["Messwert", "Temperaturwert", "Druckwert", "Listenelement", "Knoten", "Abschluss", "Messreihe"]:
        ok(name in globals(), "Klasse %s fehlt" % name)
    ok(issubclass(Temperaturwert, Messwert) and issubclass(Druckwert, Messwert), "Temperaturwert und Druckwert müssen von Messwert erben")
    ok(issubclass(Knoten, Listenelement) and issubclass(Abschluss, Listenelement), "Knoten und Abschluss müssen von Listenelement erben")
    for cls in (Messwert, Listenelement):
        try:
            cls() if cls is Listenelement else cls(0)
        except TypeError:
            continue
        raise Fail("%s darf keine Objekte erzeugen können (abstrakte Klasse)" % cls.__name__)

@test("Kompositum: Die leere Messreihe beginnt mit einem Abschluss, kein None")
def _():
    r = Messreihe()
    ok(isinstance(r.anfang, Abschluss), "anfang einer leeren Messreihe muss ein Abschluss sein")
    r.HintenEinfuegen(Temperaturwert(1, 3.0))
    ok(isinstance(r.anfang, Knoten) and isinstance(r.anfang.nachfolger, Abschluss), "nach einem Einfügen: Knoten, dann Abschluss")

@test("Reihenfolge und Anzahl")
def _():
    r = reihe(2.0, 1013, 4.1)
    eq(r.AnzahlGeben(), 3, "AnzahlGeben")
    out = lines(printed(r.InformationAusgeben))
    eq(len(out), 3, "InformationAusgeben: eine Zeile je Messwert")
    ok("2.0" in out[0] and "1013" in out[1] and "4.1" in out[2], "InformationAusgeben in Ankunftsreihenfolge mit den Werten")
    eq(Messreihe().AnzahlGeben(), 0, "leere Messreihe")

@test("Durchschnittstemperatur ignoriert Druckwerte, leer → None")
def _():
    ok(math.isclose(reihe(2.0, 1013, 4.1).DurchschnittstemperaturGeben(), 3.05), "Durchschnitt von 2,0 und 4,1")
    eq(Messreihe().DurchschnittstemperaturGeben(), None, "leere Messreihe")
    eq(reihe(1013, 1009).DurchschnittstemperaturGeben(), None, "nur Druckwerte")
    ok(math.isclose(reihe(-1.2, -1.4).DurchschnittstemperaturGeben(), -1.3), "negative Temperaturen")

@test("Höchste Temperatur")
def _():
    eq(reihe(2.0, 1013, 4.1, -3.0).HoechsteTemperaturGeben(), 4.1, "Maximum")
    eq(reihe(-5.0, -2.5, 1030).HoechsteTemperaturGeben(), -2.5, "nur negative Temperaturen")
    eq(reihe(1013).HoechsteTemperaturGeben(), None, "keine Temperatur")

@test("Älteste k Messwerte entfernen")
def _():
    r = reihe(1.0, 2.0, 3.0, 4.0)
    r.AeltesteEntfernen(2)
    eq(r.AnzahlGeben(), 2, "nach Entfernen von 2")
    eq(r.HoechsteTemperaturGeben(), 4.0, "die neuesten bleiben")
    ok(math.isclose(r.DurchschnittstemperaturGeben(), 3.5), "Durchschnitt der übrigen")
    r.AeltesteEntfernen(10)
    ok(isinstance(r.anfang, Abschluss), "k größer als die Anzahl: Messreihe wird leer")
    r.AeltesteEntfernen(1)
    eq(r.AnzahlGeben(), 0, "leere Messreihe bleibt leer")

@test("Rekursiv: keine Schleifen in Knoten und Abschluss")
def _():
    k = klassen()
    for name in ["Knoten", "Abschluss"]:
        loops = [n for n in ast.walk(k[name]) if isinstance(n, (ast.For, ast.While))]
        ok(not loops, "In %s steht eine Schleife; die Methoden sollen rekursiv arbeiten" % name)
--- hint
Fang mit den Datenklassen an und teste sie einzeln. Dann `Abschluss` und `Knoten` mit `HintenEinfuegen` und `AnzahlGeben`, dann die Messreihe. Erst danach die Auswertungen.
--- hint
Den Durchschnitt berechnet die Messreihe aus zwei rekursiven Hilfsmethoden: Summe der Temperaturen und Anzahl der Temperaturen. Ist die Anzahl 0, gibt sie `None` zurück, nicht 0 (0 °C ist eine echte Temperatur).
--- hint
`AeltesteEntfernen(k)` im Knoten: bei k ≤ 0 sich selbst zurückgeben, sonst `self.nachfolger.AeltesteEntfernen(k - 1)` zurückgeben. Der Abschluss gibt sich selbst zurück.
--- explain
Das Projekt verbindet alles aus Kapitel II: Kompositum (keine Sonderfälle), Trennung von Struktur und Daten (die Liste kennt nur `Messwert`), Vererbung mit abstrakter Klasse (Temperatur- und Druckwerte), das Muster „gib den neuen Rest zurück“ (`AeltesteEntfernen`) und die Sonderfallentscheidung „leer → None“, für die es in der echten Klausur der anderen Schule Punkte gab.
:::


## [logic] Projekt 2: Kundenverwaltung

**Lastenheft.** *Ausgangssituation:* Ein kleiner Betrieb führt seine Kundendaten unsystematisch in verschiedenen Tabellen. *Ziel:* Kunden sollen schnell über ihren Nachnamen gefunden werden.

*Funktionale Anforderungen:* Kunden mit Vorname, Nachname und Kundennummer aufnehmen; einen Kunden über den Nachnamen suchen; alle Kunden alphabetisch ausgeben; die Anzahl der Kunden angeben; den vorhandenen, alphabetisch sortierten Altbestand so übernehmen, dass die Suche schnell bleibt.

*Nicht-funktionale Anforderungen:* übersichtlich und erweiterbar; die **Suche muss schneller sein als das Durchgehen aller Kunden**, das Einfügen darf langsamer sein.

*Abgrenzung:* keine grafische Oberfläche, keine dauerhafte Speicherung, keine Rechteverwaltung. Vereinfachung: Jeder Nachname kommt höchstens einmal vor.

**Pflichtenheft (Auszug).** Python; ein nach dem Nachnamen geordneter Binärbaum mit dem Kompositum (`Baumelement`, `Knoten`, `Abschluss`); Trennung von Struktur und Daten über die Klasse `Kunde(vorname, nachname, kundennummer)` mit `NachnameGeben()`, `IstGleich(k)`, `IstGroesserAls(k)`, `SchluesselIstGleich(s)`, `SchluesselIstGroesserAls(s)`. Die Klasse `Kundenbaum` mit `wurzel` bietet `Einfuegen(k)`, `Suchen(nachname)` (Kunde oder `None`), `AnzahlGeben()`, `HoeheGeben()` (leerer Baum −1), `InorderListeGeben()` (Liste der Nachnamen) und `AusgeglichenAufbauen(kunden)` für den sortierten Altbestand.

## [exam] Projekt 2: Entwurf auf Papier

:::exam title="Pflichtenheft begründen" points=3 kind=N
Begründe die Entscheidungen im Pflichtenheft: Warum ein geordneter Binärbaum, warum muss er ausgeglichen aufgebaut werden, und welchen Vorteil bringen Kompositum und Trennung von Struktur und Daten für die geforderte Erweiterbarkeit?
--- solution
Geordneter Binärbaum: Eine Suche vergleicht auf jeder Ebene nur einmal; bei *n* Kunden reichen in einem ausgeglichenen Baum etwa log₂(*n*) Vergleiche statt bis zu *n* (1 P). Ausgeglichen: Fügt man den sortierten Altbestand der Reihe nach ein, entartet der Baum zur Kette, und die Suche wäre wieder linear; deshalb wird jeweils die Mitte zuerst eingefügt (1 P). Kompositum: keine Sonderfälle mit `nichts`, neue Methoden folgen immer demselben Muster; Trennung: Die Baumklassen lassen sich für andere Daten wiederverwenden, und neue Kundenattribute ändern die Struktur nicht (1 P).
:::

:::exam title="Wie hoch wird der Baum?" points=2 kind=N
Der Altbestand umfasst 1000 Kunden. Gib die Höhe des ausgeglichen aufgebauten Baums an und die Höhe, wenn man den sortierten Bestand der Reihe nach einfügt.
--- solution
2⁹ − 1 = 511 < 1000 ≤ 1023 = 2¹⁰ − 1, also 10 Ebenen, Höhe 9: höchstens 10 Vergleiche je Suche (1 P). Sortiert eingefügt: Kette mit Höhe 999, bis zu 1000 Vergleiche (1 P).
:::

## [python] Projekt 2: Umsetzung

:::exercise id=f6-kundenverwaltung title="Projekt 2: Kundenverwaltung nach Lastenheft" level=3
Setze Lasten- und Pflichtenheft oben vollständig um. Der Editor ist leer; schreib alle Klassen selbst.
--- starter
# Projekt 2: Kundenverwaltung
# Schreibe alle Klassen selbst: Kunde, Baumelement, Knoten, Abschluss, Kundenbaum
# (siehe Lastenheft und Pflichtenheft oben).
--- solution
from abc import ABC, abstractmethod


class Kunde:
    def __init__(self, vornameNeu, nachnameNeu, kundennummerNeu):
        self.vorname = vornameNeu
        self.nachname = nachnameNeu
        self.kundennummer = kundennummerNeu

    def NachnameGeben(self):
        return self.nachname

    def IstGleich(self, k):
        return self.nachname == k.NachnameGeben()

    def IstGroesserAls(self, k):
        return self.nachname > k.NachnameGeben()

    def SchluesselIstGleich(self, s):
        return self.nachname == s

    def SchluesselIstGroesserAls(self, s):
        return self.nachname > s


class Baumelement(ABC):
    @abstractmethod
    def Einfuegen(self, k):
        pass

    @abstractmethod
    def Suchen(self, nachname):
        pass

    @abstractmethod
    def AnzahlGeben(self):
        pass

    @abstractmethod
    def HoeheGeben(self):
        pass

    @abstractmethod
    def InorderSammeln(self, liste):
        pass


class Abschluss(Baumelement):
    def Einfuegen(self, k):
        return Knoten(k)

    def Suchen(self, nachname):
        return None

    def AnzahlGeben(self):
        return 0

    def HoeheGeben(self):
        return -1

    def InorderSammeln(self, liste):
        pass


class Knoten(Baumelement):
    def __init__(self, datenNeu):
        self.daten = datenNeu
        self.linkerNachfolger = Abschluss()
        self.rechterNachfolger = Abschluss()

    def Einfuegen(self, k):
        if self.daten.IstGleich(k):
            print("Diesen Nachnamen gibt es schon:", k.NachnameGeben())
        elif self.daten.IstGroesserAls(k):
            self.linkerNachfolger = self.linkerNachfolger.Einfuegen(k)
        else:
            self.rechterNachfolger = self.rechterNachfolger.Einfuegen(k)
        return self

    def Suchen(self, nachname):
        if self.daten.SchluesselIstGleich(nachname):
            return self.daten
        if self.daten.SchluesselIstGroesserAls(nachname):
            return self.linkerNachfolger.Suchen(nachname)
        return self.rechterNachfolger.Suchen(nachname)

    def AnzahlGeben(self):
        return 1 + self.linkerNachfolger.AnzahlGeben() + self.rechterNachfolger.AnzahlGeben()

    def HoeheGeben(self):
        return 1 + max(self.linkerNachfolger.HoeheGeben(), self.rechterNachfolger.HoeheGeben())

    def InorderSammeln(self, liste):
        self.linkerNachfolger.InorderSammeln(liste)
        liste.append(self.daten.NachnameGeben())
        self.rechterNachfolger.InorderSammeln(liste)


class Kundenbaum:
    def __init__(self):
        self.wurzel = Abschluss()

    def Einfuegen(self, k):
        self.wurzel = self.wurzel.Einfuegen(k)

    def Suchen(self, nachname):
        return self.wurzel.Suchen(nachname)

    def AnzahlGeben(self):
        return self.wurzel.AnzahlGeben()

    def HoeheGeben(self):
        return self.wurzel.HoeheGeben()

    def InorderListeGeben(self):
        liste = []
        self.wurzel.InorderSammeln(liste)
        return liste

    def AusgeglichenAufbauen(self, kunden):
        # kunden: nach Nachnamen sortierte Python-Liste; Mitte zuerst einfügen
        if len(kunden) == 0:
            return
        mitte = len(kunden) // 2
        self.Einfuegen(kunden[mitte])
        self.AusgeglichenAufbauen(kunden[:mitte])
        self.AusgeglichenAufbauen(kunden[mitte + 1:])


b = Kundenbaum()
namen = ["Adler", "Berg", "Chen", "Demir", "Engel", "Fuchs", "Graf"]
b.AusgeglichenAufbauen([Kunde("V", n, i) for i, n in enumerate(namen)])
print(b.InorderListeGeben(), b.HoeheGeben(), b.Suchen("Engel").kundennummer)
--- tests
import ast, math, random

def kunden(namen):
    return [Kunde("V" + n, n, i) for i, n in enumerate(namen)]

def klassen():
    return {c.name: c for c in ast.walk(ast.parse(SOURCE)) if isinstance(c, ast.ClassDef)}

NAMEN = ["Adler", "Berg", "Chen", "Demir", "Engel", "Fuchs", "Graf", "Haas", "Ilic", "Jung", "Klein", "Lang", "Meyer", "Nowak", "Ott"]

@test("Klassen und Kompositum")
def _():
    for name in ["Kunde", "Baumelement", "Knoten", "Abschluss", "Kundenbaum"]:
        ok(name in globals(), "Klasse %s fehlt" % name)
    ok(issubclass(Knoten, Baumelement) and issubclass(Abschluss, Baumelement), "Knoten und Abschluss müssen von Baumelement erben")
    try:
        Baumelement()
        raise Fail("Baumelement muss abstrakt sein")
    except TypeError:
        pass
    ok(isinstance(Kundenbaum().wurzel, Abschluss), "Ein leerer Kundenbaum hat einen Abschluss als Wurzel")

@test("Einfügen, Suchen, Anzahl")
def _():
    b = Kundenbaum()
    for k in kunden(["Meyer", "Adler", "Ott", "Klein"]):
        b.Einfuegen(k)
    eq(b.AnzahlGeben(), 4, "AnzahlGeben")
    eq(b.Suchen("Klein").kundennummer, 3, "Suchen nach Klein")
    eq(b.Suchen("Zander"), None, "nicht vorhanden")
    eq(Kundenbaum().Suchen("Adler"), None, "leerer Baum")
    b.Einfuegen(Kunde("X", "Adler", 99))
    eq(b.AnzahlGeben(), 4, "gleicher Nachname wird nicht doppelt eingefügt")

@test("Alle Kunden alphabetisch")
def _():
    b = Kundenbaum()
    ns = NAMEN[:]
    random.shuffle(ns)
    for k in kunden(ns):
        b.Einfuegen(k)
    eq(b.InorderListeGeben(), sorted(NAMEN), "InorderListeGeben")

@test("Höhe: leer −1, eine Wurzel 0, sortiert eingefügt entartet")
def _():
    eq(Kundenbaum().HoeheGeben(), -1, "leerer Baum")
    b = Kundenbaum()
    b.Einfuegen(Kunde("A", "Adler", 1))
    eq(b.HoeheGeben(), 0, "nur eine Wurzel")
    b = Kundenbaum()
    for k in kunden(NAMEN):
        b.Einfuegen(k)
    eq(b.HoeheGeben(), 14, "15 sortiert eingefügte Kunden")

@test("Nicht-funktionale Anforderung: schneller als linear dank ausgeglichenem Aufbau")
def _():
    b = Kundenbaum()
    b.AusgeglichenAufbauen(kunden(NAMEN))
    eq(b.HoeheGeben(), 3, "15 Kunden ausgeglichen: 4 Ebenen")
    eq(b.InorderListeGeben(), NAMEN, "Inorder nach ausgeglichenem Aufbau")
    viele = sorted("K%04d" % i for i in range(1000))
    b2 = Kundenbaum()
    b2.AusgeglichenAufbauen(kunden(viele))
    ok(b2.HoeheGeben() <= math.ceil(math.log2(1001)) - 1, "1000 Kunden: Höhe höchstens 9 (Höhe ist %d)" % b2.HoeheGeben())
    eq(b2.Suchen("K0777").NachnameGeben(), "K0777", "Suchen im großen Baum")

@test("Rekursiv: keine Schleifen in Knoten und Abschluss")
def _():
    k = klassen()
    for name in ["Knoten", "Abschluss"]:
        loops = [n for n in ast.walk(k[name]) if isinstance(n, (ast.For, ast.While))]
        ok(not loops, "In %s steht eine Schleife; die Methoden sollen rekursiv arbeiten" % name)
--- hint
Die Vorlage ist der Binärbaum aus D3: `Kunde` vergleicht nach dem Nachnamen, `Knoten` und `Abschluss` bekommen je eine Fassung jeder Methode, `Kundenbaum` leitet an die Wurzel weiter.
--- hint
`AusgeglichenAufbauen(kunden)`: Mitte einfügen, dann rekursiv die linke und die rechte Hälfte (Python-Slicing `kunden[:mitte]`, `kunden[mitte + 1:]`). Diese Methode darf mit Python-Listen arbeiten, sie gehört zum Kundenbaum, nicht zum Kompositum.
--- explain
Die nicht-funktionale Anforderung „schneller als linear“ ist der Grund für den Baum: Bei ausgeglichenem Aufbau braucht eine Suche höchstens so viele Vergleiche wie der Baum Ebenen hat, bei 1000 Kunden also 10 statt bis zu 1000. Fügt man dagegen sortiert ein, entsteht eine Kette, und der Vorteil ist weg.
:::

