---
id: e2
num: E2
part: E
title: Testen und Prototyping
short: Testen
lead: Der erste Versuch ist selten fehlerfrei. Diese Lektion unterscheidet die drei Fehlerarten, zeigt, wie man Testfälle mit Sonderfällen findet und Tests automatisiert, und erklärt, warum die schrittweise Entwicklung der Liste in Kapitel II schon Prototyping war (12_VII_2). Als Vertiefung kommt Test-Driven Development dazu.
minutes: 60
uses: [c3, c4, e1]
goals:
  - Kompilierzeit-, Laufzeit- und logische Fehler unterscheiden und Beispiele nennen
  - zu einer Methode Testfälle mit erwartetem Ergebnis angeben, einschließlich Sonderfällen
  - einen logischen Fehler aus einem Objektdiagramm oder einer Ausgabe erschließen
  - eine Testmethode im Stil von LISTENTEST schreiben und den Nutzen automatisierter Tests erklären
  - Prototyping erklären und Vorteile im Sachzusammenhang nennen
---

## [logic] Drei Arten von Fehlern

| Fehlerart | Wann sie auffällt | Beispiel in Python |
|---|---|---|
| **Kompilierzeitfehler** (Syntaxfehler) | bevor das Programm überhaupt läuft | fehlender Doppelpunkt nach `if`, falsche Einrückung → `SyntaxError` |
| **Laufzeitfehler** | während das Programm läuft, es bricht ab | `None.daten` → `AttributeError`; Division durch 0 → `ZeroDivisionError`; endlose Rekursion → `RecursionError` |
| **logischer Fehler** | gar nicht von selbst: Das Programm läuft, liefert aber falsche Ergebnisse | `LängeGeben` liefert 3 statt 2 |

**Logische Fehler sind am schwierigsten zu finden**, denn es gibt keine Fehlermeldung. Man bemerkt sie nur, wenn man das Ergebnis mit dem vergleicht, was herauskommen **müsste**, also durch Tests.

## [logic] Kurt Zarbeit: ein Fehler beim Testen von Hand

Dein Schulbuch zeigt diesen Test:

```pseudo
l = neu LISTE()
l.HintenEinfügen(neu PATIENT("Rainer Zufall"))
l.HintenEinfügen(neu PATIENT("Kurt Zarbeit"))
```

:::diagram objects caption="Das Objektdiagramm danach: Rainer Zufall fehlt"
l: LISTE @0,0 | anfang -> k
k: KNOTEN @1,0 | daten -> p | nachfolger -> a
a: ABSCHLUSS @2,0 !
p: PATIENT @1,1.1 | name = "Kurt Zarbeit"
:::

„Nur ein Patient? Kann nicht sein!“ und „Und `l.LängeGeben()` liefert 3? Das müsste 2 sein.“ Das sind **zwei** logische Fehler:

1. `HintenEinfügen` hängt den neuen Knoten nicht hinten an, sondern **ersetzt** den bisherigen Inhalt.
2. `LängeGeben` zählt falsch: Neben dem einen Knoten werden noch weitere Objekte mitgezählt (hier die Liste und der Abschluss).

Im Python-Block unten steckt genau dieser Fall.

## [logic] Gute Testfälle finden

Beim Testen einer Methode mit Rückgabewert überlegt man sich **vorher**, was bei bestimmten Eingaben herauskommen muss. Stimmt das Ergebnis überein, ist der Test bestanden. Man testet nie nur einen Fall, sondern verschiedene Eingaben, vor allem die **Sonderfälle**:

| Testfall für `EndeEntfernen()` | erwartetes Ergebnis |
|---|---|
| leere Liste | gibt `nichts` zurück, die Liste bleibt leer, kein Absturz |
| ein Element | gibt dieses Element zurück, danach ist die Liste leer |
| mehrere Elemente | gibt das letzte zurück, die Länge sinkt um 1, die übrigen bleiben in derselben Reihenfolge |

Weitere typische Sonderfälle: Element am **Anfang** oder am **Ende**, gesuchter Wert **nicht vorhanden**, **doppelter** Schlüssel beim Einfügen in einen Baum, ein Baum mit nur einer Wurzel.

## [logic] Tests automatisieren

Von Hand immer wieder Objekte zu erzeugen und Methoden aufzurufen ist mühsam. Deshalb schreibt man **Testklassen** oder Testskripte, die alle Prüfungen auf Knopfdruck ausführen. Nach jeder Änderung lässt man sie wieder laufen und sieht sofort, ob eine Änderung **einen neuen Fehler eingebaut** hat (Regressionstest).

```pseudo
klasse LISTENTEST
  Referenzattribut l: LISTE

  methode TestFürLängeGeben()
    l = neu LISTE()
    Konsolenausgabe("Test: Kein Patient in Liste:")
    l.InformationAusgeben()
    Konsolenausgabe("Test: Länge korrekt?: " + (l.LängeGeben() == 0))
    l.HintenEinfügen(neu PATIENT("Rainer Zufall"))
    Konsolenausgabe("Test: Länge korrekt?: " + (l.LängeGeben() == 1))
    l.HintenEinfügen(neu PATIENT("Kurt Zarbeit"))
    Konsolenausgabe("Test: Länge korrekt?: " + (l.LängeGeben() == 2))
  endemethode
```

In Python übernimmt das die Bibliothek `unittest` (so in den Vorlagen deiner Lehrkraft, z. B. `BinBaumTest`) oder einfach `assert`: `assert l.LaengeGeben() == 2` bricht mit einem `AssertionError` ab, wenn die Bedingung falsch ist. Die „Prüfen“-Knöpfe dieses Kurses sind genau solche automatisierten Tests.

## [logic] Prototyping

Die Liste in Kapitel II ist in Schritten entstanden: Warteschlange, Trennung von Struktur und Daten, rekursive Liste, Kompositum, Stapel. Jedes Zwischenergebnis war **lauffähig und getestet**, und mit jedem Schritt kamen Funktionen dazu. Solche funktionsfähigen Zwischenergebnisse heißen **Prototypen**. Prototyping ist ein Prozess, bei dem in mehreren Schritten (Iterationen) ein ausgereiftes Produkt entsteht. Man konzentriert sich in jedem Schritt auf die neue Funktion und lässt unnötige Details weg.

Das Bild im Schulbuch: Prototyp 1 ist ein Hocker („Unbequem, aber ich sitze schon mal!“), Prototyp 2 bekommt eine Lehne („Schon besser!“), Prototyp 3 ist ein Stuhl („Perfekt!“).

**Vorteile:**

- schnell vorzeigbare Zwischenergebnisse;
- Rückmeldung, z. B. vom Kunden, und Neupriorisierung für den nächsten Prototyp;
- Fehler in der Konzeption fallen durch Tests früh auf und sind leichter zu beheben, weil das Programm noch kurz ist;
- der Blick bleibt auf dem Wesentlichen; ein abstraktes Ziel wird früh konkret; verschiedene Ideen lassen sich schnell ausprobieren.

Prototyping ist der Kern des agilen Vorgehens aus E1: Jede Iteration endet mit einem Prototyp.

:::quiz
Ein Programm läuft ohne Fehlermeldung, gibt aber für den Durchschnitt von 2 und 4 den Wert 2,0 aus. Was für ein Fehler ist das?
- [ ] Kompilierzeitfehler
- [ ] Laufzeitfehler
- [x] logischer Fehler
- [ ] kein Fehler, nur eine Rundung
--- explain
Das Programm läuft durch, das Ergebnis ist aber falsch (richtig wäre 3,0). Solche Fehler findet man nur, wenn man das Ergebnis mit dem erwarteten Wert vergleicht.
:::

## [logic] Test-Driven Development (Vertiefung)

:::note title="Vertiefung"
TDD kommt in deinem mebis-Kurs nicht vor, wohl aber in der Klausur einer anderen Schule zu denselben Themen.
:::

Beim **Test-Driven Development** schreibt man **zuerst den Test** für eine gewünschte Funktion. Er schlägt fehl, weil die Funktion noch fehlt (rot). Dann schreibt man **gerade so viel Code**, dass der Test besteht (grün), und räumt anschließend auf (Refactoring). Danach kommt der nächste Test.

**Bewertung:** Die Tests legen die Anforderungen genau fest, jede Änderung wird sofort geprüft, Umbauten sind sicher, und am Ende ist fast alles getestet. Aber: Tests sind nur so gut wie ihre Testfälle (vergessene Sonderfälle, Denkfehler im Test selbst), sie kosten Zeit und können falsche Sicherheit geben. Ein begründetes Urteil könnte lauten: TDD garantiert keinen fehlerfreien Code, senkt die Fehlerzahl aber deutlich, besonders bei wichtigen Programmteilen.

## [python] Python-Blöcke

:::exercise id=e2-zarbeit title="Kurt Zarbeit: zwei logische Fehler (12_VII_2)" level=1
Genau wie im Schulbuch: Nach zwei `HintenEinfuegen` ist nur noch Kurt Zarbeit in der Liste, und `LaengeGeben` liefert 3. Es gibt keine Fehlermeldung. Finde und behebe die Fehler (sie stecken in drei Zeilen). `NamenGeben` ist nur zum Testen da und richtig.
--- starter
class Patient:
    def __init__(self, nameNeu):
        self.name = nameNeu


class Abschluss:
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def LaengeGeben(self):
        return 1


class Knoten:
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        return self.nachfolger.HintenEinfuegen(d)

    def LaengeGeben(self):
        return 1 + self.nachfolger.LaengeGeben()


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def LaengeGeben(self):
        return 1 + self.anfang.LaengeGeben()

    def NamenGeben(self):
        namen = []
        e = self.anfang
        while isinstance(e, Knoten):
            namen.append(e.daten.name)
            e = e.nachfolger
        return namen


l = Liste()
l.HintenEinfuegen(Patient("Rainer Zufall"))
l.HintenEinfuegen(Patient("Kurt Zarbeit"))
print(l.NamenGeben())
print("Länge:", l.LaengeGeben())
--- solution
class Patient:
    def __init__(self, nameNeu):
        self.name = nameNeu


class Abschluss:
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def LaengeGeben(self):
        return 0


class Knoten:
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self

    def LaengeGeben(self):
        return 1 + self.nachfolger.LaengeGeben()


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def LaengeGeben(self):
        return self.anfang.LaengeGeben()

    def NamenGeben(self):
        namen = []
        e = self.anfang
        while isinstance(e, Knoten):
            namen.append(e.daten.name)
            e = e.nachfolger
        return namen


l = Liste()
l.HintenEinfuegen(Patient("Rainer Zufall"))
l.HintenEinfuegen(Patient("Kurt Zarbeit"))
print(l.NamenGeben())
print("Länge:", l.LaengeGeben())
--- tests
def liste(*namen):
    l = Liste()
    for n in namen:
        l.HintenEinfuegen(Patient(n))
    return l

@test("Beide Patienten bleiben in der Liste, in der richtigen Reihenfolge")
def _():
    eq(liste("Rainer Zufall", "Kurt Zarbeit").NamenGeben(), ["Rainer Zufall", "Kurt Zarbeit"], "Namen")
    eq(liste("A", "B", "C", "D").NamenGeben(), ["A", "B", "C", "D"], "vier Namen")

@test("LaengeGeben: 0, 1, 2 und 5")
def _():
    eq(Liste().LaengeGeben(), 0, "leere Liste")
    eq(liste("A").LaengeGeben(), 1, "ein Patient")
    eq(liste("A", "B").LaengeGeben(), 2, "zwei Patienten")
    eq(liste("A", "B", "C", "D", "E").LaengeGeben(), 5, "fünf Patienten")
--- hint
Führ den Code aus und vergleiche mit dem, was herauskommen müsste. Dann: Was gibt `Knoten.HintenEinfuegen` zurück? Wer hält danach den ersten Knoten fest?
--- hint
Zähl beim Aufruf von `LaengeGeben` für eine Liste mit einem Patienten mit: Wer zählt 1 dazu? Nur Knoten sollten zählen.
--- explain
Fehler 1: `Knoten.HintenEinfuegen` gibt den neuen Rest zurück statt sich selbst; dadurch zeigt `anfang` auf den neuen Knoten, und die vorderen gehen verloren. Richtig: `self.nachfolger = …` und `return self`. Fehler 2: `Liste.LaengeGeben` und `Abschluss.LaengeGeben` zählen jeweils 1 dazu, obwohl nur Knoten Elemente sind. Logische Fehler wie diese findet man nur durch Tests mit bekanntem Sollergebnis.
:::


:::exercise id=e2-tests title="Tests schreiben, die Fehler finden" level=2
Die Liste ist richtig. Deine Aufgabe ist der **Test**: Schreib `ListenTest(neueListe)` mit `assert`-Anweisungen. `neueListe()` erzeugt eine leere Liste mit `HintenEinfuegen(d)`, `LaengeGeben()` und `AnfangGeben()` (Daten des ersten Elements oder `None`). Beim Prüfen wird dein Test gegen die richtige Liste und gegen **vier fehlerhafte Listen** ausgeführt. Bei der richtigen muss er bestehen, jede fehlerhafte muss er entlarven.
--- starter
class Patient:
    def __init__(self, nameNeu):
        self.name = nameNeu


class Abschluss:
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def LaengeGeben(self):
        return 0

    def AnfangGeben(self):
        return None


class Knoten:
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self

    def LaengeGeben(self):
        return 1 + self.nachfolger.LaengeGeben()

    def AnfangGeben(self):
        return self.daten


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def LaengeGeben(self):
        return self.anfang.LaengeGeben()

    def AnfangGeben(self):
        return self.anfang.AnfangGeben()


def ListenTest(neueListe):
    l = neueListe()
    assert l.LaengeGeben() == 0
    # Ergänze weitere Prüfungen mit assert


ListenTest(Liste)
print("Alle eigenen Tests bestanden.")
--- solution
class Patient:
    def __init__(self, nameNeu):
        self.name = nameNeu


class Abschluss:
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def LaengeGeben(self):
        return 0

    def AnfangGeben(self):
        return None


class Knoten:
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self

    def LaengeGeben(self):
        return 1 + self.nachfolger.LaengeGeben()

    def AnfangGeben(self):
        return self.daten


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def LaengeGeben(self):
        return self.anfang.LaengeGeben()

    def AnfangGeben(self):
        return self.anfang.AnfangGeben()


def ListenTest(neueListe):
    l = neueListe()
    assert l.LaengeGeben() == 0
    assert l.AnfangGeben() is None
    l.HintenEinfuegen(Patient("Rainer Zufall"))
    assert l.LaengeGeben() == 1
    assert l.AnfangGeben().name == "Rainer Zufall"
    l.HintenEinfuegen(Patient("Kurt Zarbeit"))
    assert l.LaengeGeben() == 2
    assert l.AnfangGeben().name == "Rainer Zufall"


ListenTest(Liste)
print("Alle eigenen Tests bestanden.")
--- tests
class _P:
    def __init__(self, n):
        self.name = n

class _A:
    def __init__(self, m): self.m = m
    def HintenEinfuegen(self, d): return _K(d, self, self.m)
    def LaengeGeben(self): return 1 if self.m == "abschluss_zaehlt" else 0
    def AnfangGeben(self):
        if self.m == "leer_absturz":
            return self.daten
        return None

class _K:
    def __init__(self, d, n, m): self.daten = d; self.nachfolger = n; self.m = m
    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self
    def LaengeGeben(self): return 1 + self.nachfolger.LaengeGeben()
    def AnfangGeben(self): return self.daten

class _L:
    def __init__(self, m=None):
        self.m = m
        self.anfang = _A(m)
    def HintenEinfuegen(self, d):
        if self.m == "ueberschreibt":
            self.anfang = _K(d, _A(self.m), self.m)
        elif self.m == "vorne":
            self.anfang = _K(d, self.anfang, self.m)
        else:
            self.anfang = self.anfang.HintenEinfuegen(d)
    def LaengeGeben(self): return self.anfang.LaengeGeben()
    def AnfangGeben(self): return self.anfang.AnfangGeben()

def faengt(m):
    try:
        ListenTest(lambda: _L(m))
    except Exception:
        return True
    return False

@test("Deine Tests bestehen bei der richtigen Liste")
def _():
    try:
        ListenTest(lambda: _L(None))
    except Exception as e:
        raise Fail("Deine Tests schlagen bei einer korrekten Liste fehl: %s %s" % (type(e).__name__, e))

@test("Fehler 1: Der Abschluss zählt bei LaengeGeben mit")
def _():
    ok(faengt("abschluss_zaehlt"), "Deine Tests bemerken nicht, dass LaengeGeben eins zu viel liefert.")

@test("Fehler 2: HintenEinfuegen überschreibt den bisherigen Inhalt")
def _():
    ok(faengt("ueberschreibt"), "Deine Tests bemerken nicht, dass nach zwei Einfügungen nur noch ein Patient da ist.")

@test("Fehler 3: HintenEinfuegen fügt vorne ein")
def _():
    ok(faengt("vorne"), "Deine Tests bemerken nicht, dass der zuletzt Eingefügte vorne steht. Prüfe AnfangGeben nach zwei Einfügungen.")

@test("Fehler 4: AnfangGeben stürzt bei einer leeren Liste ab")
def _():
    ok(faengt("leer_absturz"), "Deine Tests prüfen den Sonderfall leere Liste bei AnfangGeben nicht.")
--- hint
Denk an die Sonderfälle aus dem Schulbuch: leere Liste, ein Element, mehrere Elemente.
--- hint
Prüf nicht nur die Länge, sondern auch die Reihenfolge: Nach Rainer Zufall und Kurt Zarbeit muss `AnfangGeben().name` immer noch „Rainer Zufall“ sein.
--- explain
Ein Test ist nur so gut wie seine Testfälle. Die vier fehlerhaften Listen entsprechen typischen Fehlern: falsche Zählung, überschriebener Inhalt, falsche Reihenfolge, Absturz im Sonderfall. Weil die Tests automatisiert sind, kann man sie nach jeder Änderung wiederholen (Regressionstest).
:::


:::exercise id=e2-tdd title="Test-Driven Development: erst die Tests, dann der Code" level=2 extra=1
Die Tests stehen hier zuerst (wie bei TDD): `test_neuer_stapel_ist_leer`, `test_ablegen_und_entnehmen_lifo` (nach A, B, C, D kommt D, C, B, A heraus), `test_entnehmen_vom_leeren_stapel` (gibt `None`) und `test_zwei_stapel_sind_unabhaengig`. Drück zuerst **Prüfen**: Alle Tests schlagen fehl (rot). Implementiere dann `Stapel` gerade so weit, dass alle Tests bestehen (grün). Eine Python-Liste darf dir helfen.
--- starter
class Stapel:
    def __init__(self):
        pass

    def Ablegen(self, d):
        pass

    def Entnehmen(self):
        pass

    def IstLeer(self):
        pass

    def AnzahlGeben(self):
        pass


s = Stapel()
s.Ablegen("Akte 1")
s.Ablegen("Akte 2")
print(s.Entnehmen(), s.AnzahlGeben())
--- solution
class Stapel:
    def __init__(self):
        self.elemente = []

    def Ablegen(self, d):
        self.elemente.append(d)

    def Entnehmen(self):
        if len(self.elemente) == 0:
            return None
        return self.elemente.pop()

    def IstLeer(self):
        return len(self.elemente) == 0

    def AnzahlGeben(self):
        return len(self.elemente)


s = Stapel()
s.Ablegen("Akte 1")
s.Ablegen("Akte 2")
print(s.Entnehmen(), s.AnzahlGeben())
--- tests
@test("test_neuer_stapel_ist_leer")
def _():
    s = Stapel()
    eq(s.IstLeer(), True, "IstLeer bei neuem Stapel")
    eq(s.AnzahlGeben(), 0, "AnzahlGeben bei neuem Stapel")

@test("test_ablegen_und_entnehmen_lifo")
def _():
    s = Stapel()
    for a in ["A", "B", "C", "D"]:
        s.Ablegen(a)
    eq(s.AnzahlGeben(), 4, "nach vier Ablegen")
    eq([s.Entnehmen() for _ in range(4)], ["D", "C", "B", "A"], "Reihenfolge beim Entnehmen")
    eq(s.IstLeer(), True, "danach leer")

@test("test_entnehmen_vom_leeren_stapel")
def _():
    eq(Stapel().Entnehmen(), None, "Entnehmen vom leeren Stapel")

@test("test_zwei_stapel_sind_unabhaengig")
def _():
    a = Stapel(); b = Stapel()
    a.Ablegen(1)
    eq(b.IstLeer(), True, "b nach Ablegen auf a")
--- hint
Speichere die Elemente in `self.elemente = []`. `append` legt oben ab, `pop()` entnimmt das zuletzt Abgelegte.
--- hint
Vor `pop()` prüfen, ob der Stapel leer ist.
--- explain
TDD (Test-Driven Development) dreht die gewohnte Reihenfolge um: erst ein Test, der fehlschlägt, dann gerade so viel Code, dass er besteht, dann aufräumen (Refactoring), dann der nächste Test. Die Tests legen so die Anforderungen genau fest.
:::


## [exam] Klausurtraining

:::exam title="Fehlerarten" points=3 kind=N
Nenne die drei Fehlerarten mit je einem Beispiel und begründe, welche am schwersten zu finden ist.
--- solution
Kompilierzeitfehler, z. B. fehlender Doppelpunkt; Laufzeitfehler, z. B. Zugriff auf ein Attribut von `None` oder Division durch 0; logischer Fehler, z. B. `LängeGeben` liefert 3 statt 2 (2 P). Logische Fehler sind am schwersten zu finden, weil das Programm ohne Fehlermeldung läuft und nur ein Vergleich mit dem erwarteten Ergebnis sie zeigt (1 P).
:::

:::exam title="Testfälle für EndeEntfernen" points=3 kind=N
Gib drei sinnvolle Testfälle für die Methode `EndeEntfernen()` einer Liste mit dem jeweils erwarteten Ergebnis an.
--- solution
Leere Liste: Rückgabe `nichts`, Liste bleibt leer, kein Absturz. Ein Element: Rückgabe dieses Elements, Liste danach leer. Mehrere Elemente: Rückgabe des letzten, Länge um 1 kleiner, übrige in unveränderter Reihenfolge (je 1 P).
:::

::::exam title="Fehler aus dem Objektdiagramm (12_VII_2)" points=3 kind=N
Nach `l.HintenEinfügen(neu PATIENT("Rainer Zufall"))` und `l.HintenEinfügen(neu PATIENT("Kurt Zarbeit"))` ergibt sich dieses Objektdiagramm, und `l.LängeGeben()` liefert 3.

:::diagram objects
l: LISTE @0,0 | anfang -> k
k: KNOTEN @1,0 | daten -> p | nachfolger -> a
a: ABSCHLUSS @2,0 !
p: PATIENT @1,1.1 | name = "Kurt Zarbeit"
:::
Beschreibe die beiden Fehler und gib an, wie die Methoden richtig arbeiten müssten.
--- solution
`HintenEinfügen` ersetzt den bisherigen Knoten, statt den neuen Knoten an den Abschluss zu hängen; richtig: Jeder Knoten gibt die Nachricht an seinen Nachfolger weiter, setzt `nachfolger = nachfolger.HintenEinfügen(d)` und gibt sich selbst zurück; erst der ABSCHLUSS erzeugt den neuen Knoten (1,5 P). `LängeGeben` zählt bei einem einzigen Knoten 3: Es werden Objekte mitgezählt, die keine Elemente sind (LISTE, ABSCHLUSS); richtig: ABSCHLUSS liefert 0, KNOTEN 1 + Länge des Nachfolgers, LISTE gibt nur weiter (1,5 P).
::::

:::exam title="Vorteile von Prototyping" points=3 kind=N
Die Liste wurde in Kapitel II in mehreren Schritten von der Warteschlange bis zum Stapel entwickelt. Erkläre, warum das Prototyping ist, und nenne zwei Vorteile im Sachzusammenhang.
--- solution
Jeder Schritt lieferte ein lauffähiges, getestetes Zwischenergebnis mit mehr Funktionen als der vorige (1 P). Vorteile, z. B.: Fehler fielen früh auf und waren leicht zu finden, weil der Code noch kurz war; man konnte sich in jedem Schritt auf eine neue Idee (z. B. Kompositum) konzentrieren; es gab früh etwas Vorzeigbares (je 1 P).
:::

:::exam title="Eine Testmethode in Pseudocode" points=3 kind=S
Gib im Stil von LISTENTEST eine Methode `TestFürSuchen()` in Pseudocode an, die `Suchen(name)` einer Patientenliste prüft. Berücksichtige einen vorhandenen Patienten, einen nicht vorhandenen und die leere Liste.
--- solution
```pseudo
methode TestFürSuchen()
  l = neu LISTE()
  Konsolenausgabe("Test leere Liste: " + (l.Suchen("Ida") == nichts))
  l.HintenEinfügen(neu PATIENT("Ida"))
  l.HintenEinfügen(neu PATIENT("Ben"))
  l.HintenEinfügen(neu PATIENT("Lou"))
  Konsolenausgabe("Test vorhanden: " + (l.Suchen("Ben").NameGeben() == "Ben"))
  Konsolenausgabe("Test nicht vorhanden: " + (l.Suchen("Max") == nichts))
endemethode
```
Je Testfall mit erwartetem Ergebnis 1 P.
:::

:::exam title="TDD erklären" points=3 kind=N extra=1
Erkläre das Vorgehen beim Test-Driven Development.
--- solution
Zuerst wird ein Testfall für eine gewünschte Funktion geschrieben, der zunächst fehlschlägt (1 P). Dann wird gerade so viel Code geschrieben, dass der Test besteht (1 P). Danach wird der Code aufgeräumt, ohne dass Tests fehlschlagen, und der Zyklus beginnt mit dem nächsten Test (1 P).
:::

:::exam title="TDD bewerten" points=4 kind=N extra=1
„Mit TDD entsteht automatisch fehlerfreier Code.“ Nimm Stellung.
--- solution
Pro: Anforderungen werden präzise, jede Änderung wird sofort geprüft, Umbauten sind sicher, hohe Testabdeckung (1,5 P). Contra: Tests sind nur so gut wie ihre Fälle; vergessene Sonderfälle oder Denkfehler im Test bleiben unentdeckt; Aufwand; falsche Sicherheit (1,5 P). Urteil: Die Aussage ist falsch; TDD senkt die Fehlerzahl deutlich, garantiert aber keine Fehlerfreiheit (1 P). Hinweis: Ohne Urteil gibt es Abzug.
:::
