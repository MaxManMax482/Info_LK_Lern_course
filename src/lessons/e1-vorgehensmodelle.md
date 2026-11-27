---
id: e1
num: E1
part: E
title: Wasserfallmodell und agile Methoden
short: Wasserfall und agil
lead: Größere Programme entstehen im Team und über Wochen. Wie man ein solches Projekt organisiert, beschreiben Vorgehensmodelle. Diese Lektion stellt das Wasserfallmodell und agile Methoden gegenüber, zeigt Vor- und Nachteile und übt vor allem das, was deine Lehrkraft für die Klausur angekündigt hat, nämlich Anwendungsaufgaben, in denen du für ein beschriebenes Projekt ein Vorgehen wählst, begründest oder verbesserst (12_VII_1).
minutes: 70
uses: [c4, a7]
goals:
  - die Idee des Wasserfallmodells und des erweiterten Wasserfallmodells beschreiben
  - Iteration, Backlog, User-Story, Task, Stand-up, Pair Programming, Review und Retrospektive erklären
  - Vor- und Nachteile von Wasserfallmodell und agilem Vorgehen nennen
  - für ein beschriebenes Projekt begründet ein Vorgehen wählen und Verbesserungen vorschlagen
---

:::key title="Was in der Klausur zählt"
Deine Lehrkraft hat gesagt, dass man das hier „oberflächlich wissen“ muss. Sie fragt **nicht** „Was ist Schritt 3 des Wasserfallmodells?“. Gefragt sind das **Konzept**, die **Vor- und Nachteile** und **was man wann verwendet**. Typisch ist eine Anwendungsaufgabe: Ein Projekt wird beschrieben. Du sollst dann erklären, warum es mit dem gewählten Vorgehen schlecht laufen kann, Verbesserungen vorschlagen oder dich für ein Vorgehen entscheiden und das begründen. Oft folgt eine Programmier-Teilaufgabe zum selben Projekt.
:::

## [logic] Das Wasserfallmodell

Das Wasserfallmodell überträgt Abläufe aus der Bau- und Produktionsplanung auf die Softwareentwicklung. Das Projekt wird in **Phasen** zerlegt, und **jede Phase muss abgeschlossen sein, bevor die nächste beginnt**. Die Ergebnisse jeder Phase werden dokumentiert und sind die Grundlage für die nächste. In der Abbildung deines Schulbuchs stehen die Phasen wie Stufen eines Wasserfalls untereinander:

| Phase | Was passiert | Ergebnis |
|---|---|---|
| **Analyse** | Der Auftraggeber beschreibt die gewünschten Leistungen; der Auftragnehmer legt fest, wie er sie erbringen will. | **Lastenheft** (Kunde: *was*) und **Pflichtenheft** (Auftragnehmer: *wie*, mit Preis und Dauer) |
| **Systementwurf** | Die Struktur der Software wird festgelegt, die Teile werden mit Leistungsumfang und Schnittstellen beschrieben. | Klassen- und Sequenzdiagramme, Schnittstellen |
| **Implementierung und Test der Komponenten** | Die Teile werden, oft parallel in Gruppen, programmiert und einzeln getestet. | getestete Komponenten |
| **Zusammenführung, Gesamttest und Abnahme** | Die Teile werden zusammengesetzt, das Ganze wird getestet und vom Kunden abgenommen. | abgenommenes Produkt |
| **Installation und Wartung** | Das Produkt wird beim Kunden eingesetzt, Fehler werden behoben, neue Anforderungen eingearbeitet. | laufendes, gepflegtes Produkt |

Die Tabelle brauchst du, um **argumentieren** zu können („im Wasserfallmodell sieht der Kunde erst bei der Abnahme ein lauffähiges Produkt“), nicht zum Auswendiglernen der Reihenfolge.

**Erweitertes Wasserfallmodell.** In der Praxis zeigt sich manchmal erst beim Entwurf oder bei der Implementierung, dass eine Anforderung so nicht umsetzbar ist oder eine Schnittstelle nicht reicht. Alles wegzuwerfen wäre zu teuer. Das **Wasserfallmodell mit Rückkopplung** erlaubt deshalb, gezielt in eine frühere Phase zurückzugehen und dabei möglichst viel der geleisteten Arbeit zu behalten. Ein Zurückgehen kostet trotzdem immer Zeit und Geld.

## [logic] Agile Methoden

Beim agilen Vorgehen wird die Software in **festen, sich wiederholenden Zeitfenstern** entwickelt, den **Iterationen** (typisch zwei Wochen). In jeder Iteration bekommt ein **Prototyp** weitere Funktionen. Jede Iteration hat eine Planungsphase, eine Arbeitsphase (mit kurzen Besprechungen und Tests) und eine Reflexion. Weil das Produkt mit jeder Iteration wächst, spricht man von **iterativ-inkrementeller** Entwicklung. (Ein bekanntes agiles Vorgehensmodell heißt *Scrum*, dort heißen die Iterationen *Sprints*.)

| Begriff | Bedeutung |
|---|---|
| **Backlog** | Sammlung aller Anforderungen als **User-Storys**, nach Wichtigkeit priorisiert (z. B. 1 bis 50, kleine Zahl = wichtig) |
| **User-Story** | eine Anforderung aus **Nutzersicht**, Titel und knappe Beschreibung, **ohne** Fachbegriffe („Für Nutzer ist es möglich, ihre Fächerbelegung zu speichern“) |
| **Task** | ein Arbeitspaket aus **Entwicklersicht**, **mit** Fachbegriffen („Klasse FACH mit Attributen … erstellen“); zu einer User-Story gehören oft mehrere Tasks |
| **Project Board** | Tafel mit den Spalten ZU TUN, IN ARBEIT, FERTIG; zeigt Ziele und Arbeitsstand |
| **Stand-up-Meeting** | höchstens 7 Minuten im Stehen; jedes Paar beantwortet: Was wurde erledigt? Was kommt als Nächstes? Welche Probleme gab es? |
| **Pair Programming** | zu zweit an einem Rechner. Der **Driver** schreibt den Code und denkt laut; der **Navigator** stellt Fragen, achtet auf Lesbarkeit, gute Namen, Struktur und den Fokus auf die User-Story. Die Rollen wechseln regelmäßig. |
| **Review** | Zwischenergebnisse werden vorgestellt, die Zuhörer geben kritisch-konstruktive Rückmeldung |
| **Retrospektive** | am Ende jeder Iteration: Was lief gut, wo gab es Schwierigkeiten, was verbessern wir? |

Während einer Iteration wird ihr Ziel nicht geändert, damit das Team fokussiert arbeiten kann. **Am Ende** einer Iteration darf der Kunde das Backlog ergänzen und neu priorisieren.

**Das Agile Manifest (2001)** fasst die Haltung in vier Leitsätzen zusammen:

- Individuen und Interaktionen sind wichtiger als Prozesse und Werkzeuge.
- Funktionierende Software ist wichtiger als umfassende Dokumentation.
- Zusammenarbeit mit dem Kunden ist wichtiger als Vertragsverhandlung.
- Reagieren auf Veränderung ist wichtiger als das Befolgen eines Plans.

Dazu kommen agile **Werte**: Selbstorganisation, Einfachheit (*Keep it small and simple*), Mut (auch zu Fehlern und Fragen), Commitment, Zielstrebigkeit und Fokussierung.

:::quiz
Welche Formulierung ist eine User-Story und kein Task?
- [ ] Klasse BELEGUNG mit einem Feld für alle Fächer und der Methode BelegungÄndern erstellen
- [x] Nutzer können zu jedem belegten Fach eine Klausurnote und mehrere kleine Leistungsnachweise eingeben
- [ ] Methode DurchschnittGeben in FACH implementieren und mit einer leeren Notenliste testen
- [ ] Repository anlegen und den Zugang an alle Teammitglieder verteilen
--- explain
User-Storys beschreiben, was ein Nutzer tun kann, **ohne** Fachbegriffe. Tasks nennen Klassen, Methoden oder technische Arbeiten. (D ist eher ein organisatorisches Aufgabenpaket.)
:::

## [logic] Wasserfall oder agil?

| | Wasserfallmodell | agiles Vorgehen |
|---|---|---|
| **Vorteile** | klare Struktur, gut planbar (Kosten, Termine); genaue Analyse am Anfang; gute Dokumentation; Ergebnisse jeder Phase nachprüfbar | flexibel bei neuen oder geänderten Anforderungen; nach jeder Iteration ein lauffähiger Prototyp; Kunde gibt laufend Rückmeldung; Missverständnisse und Fehler fallen früh auf |
| **Nachteile** | unflexibel: spätere Änderungen erfordern ein teures Zurückgehen; Kunde sieht erst am Ende ein lauffähiges Produkt; Fehler in den Anforderungen fallen spät auf | schwerer planbar (Kosten, Dauer); braucht viel Mitarbeit des Kunden und Disziplin im Team; durch fehlende Detailplanung mehr Schnittstellenanpassungen und Umbauten (Refactoring) |
| **geeignet für** | Projekte mit **klaren, festen Anforderungen** und kurzer Laufzeit; sicherheitskritische Software mit Normen und Zulassung | umfangreiche Projekte, bei denen sich **Anforderungen ändern** oder anfangs unklar sind; Produkte, bei denen Nutzerrückmeldung wichtig ist |

:::tip title="So gehst du eine Anwendungsaufgabe an"
1. Schreib die **Merkmale** des Projekts heraus: Stehen die Anforderungen fest oder ändern sie sich? Ist der Kunde erreichbar? Ist es sicherheitskritisch? Wie groß ist es, wie lange läuft es?
2. Ordne jedem Merkmal einen **Vor- oder Nachteil** des Vorgehens zu (Tabelle oben).
3. Formuliere mit Fachbegriffen: Iteration, Prototyp, Backlog, Priorisierung, Lastenheft, Abnahme.
4. Bei „Verbesserungen“: **konkret** werden (z. B. „Iterationen von zwei Wochen, nach jeder Iteration Review mit dem Kunden“). Bei „Entscheide dich“: Am Ende steht ein klares Urteil.
:::

:::quiz
Eine Gemeinde lässt eine Software zur Berechnung der Müllgebühren nach einer fest beschlossenen Satzung entwickeln. Was spricht am stärksten für das Wasserfallmodell?
- [ ] Der Kunde möchte laufend neue Funktionen ausprobieren
- [x] Die Anforderungen stehen vollständig fest und ändern sich während der Entwicklung nicht
- [ ] Das Team arbeitet gern zu zweit
- [ ] Die Software soll möglichst wenig dokumentiert werden
--- explain
Das Wasserfallmodell spielt seine Stärken aus, wenn alles am Anfang genau festgelegt werden kann: Dann kann man präzise planen und den Aufwand abschätzen.
:::

## [bridge] Von der User-Story über den Task zum Code

Das Beispiel aus deinem Schulbuch ist ein Abischnitt-Rechner. Aus einer User-Story entstehen Tasks, aus einem Task entsteht Code:

:::bridge title="User-Story → Task → Python" left="User-Story und Task" right="Python"
>> User-Story „Eingabe der Noten“ (Priorität 2): Zu allen belegten Fächern können Klausurnoten und kleine Leistungsnachweise eingegeben werden.
Task: Klasse FACH erstellen || class Fach:
  Attribute name, abiturfach ||     def __init__(self, nameNeu, abiturfachNeu):
  ||         self.name = nameNeu
  ||         self.abiturfach = abiturfachNeu
  Attribut noten (Liste von Punktzahlen) ||         self.noten = []
  Methode NoteHinzufügen(note), nur 0 bis 15 ||     def NoteHinzufuegen(self, note):
  ||         if 0 <= note <= 15:
  ||             self.noten.append(note)
  Methode DurchschnittGeben() ||     def DurchschnittGeben(self):
  Sonderfall: noch keine Note → nichts ||         if len(self.noten) == 0:
  ||             return None
  ||         return sum(self.noten) / len(self.noten)
>> Vor dem Umhängen in die Spalte FERTIG wird getestet, auch der Sonderfall ohne Noten (siehe E2).
:::

## [python] Python-Blöcke

:::exercise id=e1-fach title="Von der User-Story zum Code: die Klasse Fach" level=1
Setze den Task aus dem Brückenabschnitt um: `Fach` speichert `name`, `abiturfach` und eine eigene Liste `noten`. `NoteHinzufuegen(note)` speichert nur Punktzahlen von 0 bis 15. `DurchschnittGeben()` liefert den Durchschnitt oder `None`, wenn noch keine Note eingetragen ist. `InformationAusgeben()` gibt Name, ggf. „Abiturfach“ und die Noten aus.
--- starter
class Fach:
    def __init__(self, nameNeu, abiturfachNeu):
        self.name = nameNeu
        self.abiturfach = abiturfachNeu
        # Attribut für die Noten ergänzen

    def NoteHinzufuegen(self, note):
        pass

    def DurchschnittGeben(self):
        pass

    def InformationAusgeben(self):
        pass


info = Fach("Informatik", True)
for n in [13, 11, 14]:
    info.NoteHinzufuegen(n)
info.InformationAusgeben()
print(info.DurchschnittGeben())
--- solution
class Fach:
    def __init__(self, nameNeu, abiturfachNeu):
        self.name = nameNeu
        self.abiturfach = abiturfachNeu
        self.noten = []

    def NoteHinzufuegen(self, note):
        if 0 <= note <= 15:
            self.noten.append(note)

    def DurchschnittGeben(self):
        if len(self.noten) == 0:
            return None
        return sum(self.noten) / len(self.noten)

    def InformationAusgeben(self):
        print(self.name, "Abiturfach" if self.abiturfach else "", self.noten)


info = Fach("Informatik", True)
for n in [13, 11, 14]:
    info.NoteHinzufuegen(n)
info.InformationAusgeben()
print(info.DurchschnittGeben())
--- tests
@test("Noten speichern und Durchschnitt")
def _():
    f = Fach("Informatik", True)
    for n in [13, 11, 14]:
        f.NoteHinzufuegen(n)
    eq(f.DurchschnittGeben(), 38 / 3, "Durchschnitt von 13, 11, 14")

@test("Noch keine Note: None, nicht 0")
def _():
    eq(Fach("Kunst", False).DurchschnittGeben(), None, "Durchschnitt ohne Noten")

@test("Ungültige Punktzahlen werden nicht gespeichert")
def _():
    f = Fach("Mathe", True)
    for n in [15, 16, -1, 0]:
        f.NoteHinzufuegen(n)
    eq(f.DurchschnittGeben(), 7.5, "nur 15 und 0 zählen")

@test("Jedes Fach hat seine eigene Notenliste")
def _():
    a = Fach("A", False); b = Fach("B", False)
    a.NoteHinzufuegen(10)
    eq(b.DurchschnittGeben(), None, "B darf die Note von A nicht sehen")
--- hint
Die Liste gehört in den Konstruktor: `self.noten = []`. Stünde sie als Klassenattribut außerhalb von `__init__`, würden sich alle Fächer eine Liste teilen.
--- hint
`sum(self.noten) / len(self.noten)`, aber erst prüfen, ob die Liste leer ist.
--- explain
Ein Task ist aus Entwicklersicht formuliert und nennt Klassen, Attribute und Methoden. Daraus wird der Code fast Zeile für Zeile. Der Sonderfall „noch keine Note“ ist eine Entscheidung, die man beim Testen festlegt: 0 wäre falsch, denn 0 Punkte ist eine echte Note.
:::


:::exercise id=e1-anmeldung title="Kursanmeldungen: die erste Iteration" level=2
Der Sportverein will so schnell wie möglich eine erste Version (siehe Klausurtraining, Anwendungsaufgabe Sportverein). In der ersten Iteration werden Anmeldungen in Ankunftsreihenfolge in einer Liste mit dem Kompositum gespeichert. Ergänze `HintenEinfuegen(d)`, `AnzahlGeben()` und `AnzahlFuerKursGeben(kurs)` in `Abschluss` und `Knoten`, rekursiv und ohne Schleifen.
--- starter
from abc import ABC, abstractmethod


class Datenelement(ABC):
    @abstractmethod
    def InformationAusgeben(self):
        pass


class Anmeldung(Datenelement):
    def __init__(self, nameNeu, kursNeu):
        self.name = nameNeu
        self.kurs = kursNeu

    def InformationAusgeben(self):
        print(self.name, "->", self.kurs)

    def KursGeben(self):
        return self.kurs


class Listenelement(ABC):
    @abstractmethod
    def HintenEinfuegen(self, d):
        pass

    @abstractmethod
    def AnzahlGeben(self):
        pass

    @abstractmethod
    def AnzahlFuerKursGeben(self, kurs):
        pass


class Abschluss(Listenelement):
    def HintenEinfuegen(self, d):
        pass

    def AnzahlGeben(self):
        pass

    def AnzahlFuerKursGeben(self, kurs):
        pass


class Knoten(Listenelement):
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        pass

    def AnzahlGeben(self):
        pass

    def AnzahlFuerKursGeben(self, kurs):
        pass


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def AnzahlGeben(self):
        return self.anfang.AnzahlGeben()

    def AnzahlFuerKursGeben(self, kurs):
        return self.anfang.AnzahlFuerKursGeben(kurs)


l = Liste()
l.HintenEinfuegen(Anmeldung("Mia", "Yoga"))
l.HintenEinfuegen(Anmeldung("Ole", "Fußball"))
l.HintenEinfuegen(Anmeldung("Ben", "Yoga"))
print(l.AnzahlGeben(), l.AnzahlFuerKursGeben("Yoga"))
--- solution
from abc import ABC, abstractmethod


class Datenelement(ABC):
    @abstractmethod
    def InformationAusgeben(self):
        pass


class Anmeldung(Datenelement):
    def __init__(self, nameNeu, kursNeu):
        self.name = nameNeu
        self.kurs = kursNeu

    def InformationAusgeben(self):
        print(self.name, "->", self.kurs)

    def KursGeben(self):
        return self.kurs


class Listenelement(ABC):
    @abstractmethod
    def HintenEinfuegen(self, d):
        pass

    @abstractmethod
    def AnzahlGeben(self):
        pass

    @abstractmethod
    def AnzahlFuerKursGeben(self, kurs):
        pass


class Abschluss(Listenelement):
    def HintenEinfuegen(self, d):
        return Knoten(d, self)

    def AnzahlGeben(self):
        return 0

    def AnzahlFuerKursGeben(self, kurs):
        return 0


class Knoten(Listenelement):
    def __init__(self, datenNeu, nachfolgerNeu):
        self.daten = datenNeu
        self.nachfolger = nachfolgerNeu

    def HintenEinfuegen(self, d):
        self.nachfolger = self.nachfolger.HintenEinfuegen(d)
        return self

    def AnzahlGeben(self):
        return 1 + self.nachfolger.AnzahlGeben()

    def AnzahlFuerKursGeben(self, kurs):
        n = self.nachfolger.AnzahlFuerKursGeben(kurs)
        if self.daten.KursGeben() == kurs:
            n = n + 1
        return n


class Liste:
    def __init__(self):
        self.anfang = Abschluss()

    def HintenEinfuegen(self, d):
        self.anfang = self.anfang.HintenEinfuegen(d)

    def AnzahlGeben(self):
        return self.anfang.AnzahlGeben()

    def AnzahlFuerKursGeben(self, kurs):
        return self.anfang.AnzahlFuerKursGeben(kurs)


l = Liste()
l.HintenEinfuegen(Anmeldung("Mia", "Yoga"))
l.HintenEinfuegen(Anmeldung("Ole", "Fußball"))
l.HintenEinfuegen(Anmeldung("Ben", "Yoga"))
print(l.AnzahlGeben(), l.AnzahlFuerKursGeben("Yoga"))
--- tests
def liste(*paare):
    l = Liste()
    for n, k in paare:
        l.HintenEinfuegen(Anmeldung(n, k))
    return l

def namen(l):
    out = []
    e = l.anfang
    while isinstance(e, Knoten):
        out.append(e.daten.name)
        e = e.nachfolger
    return out

@test("Hinten einfügen behält die Reihenfolge")
def _():
    l = liste(("Mia", "Yoga"), ("Ole", "Fußball"), ("Ben", "Yoga"))
    eq(namen(l), ["Mia", "Ole", "Ben"], "Reihenfolge")
    ok(isinstance(l.anfang.nachfolger.nachfolger.nachfolger, Abschluss), "Am Ende muss ein Abschluss stehen")

@test("AnzahlGeben")
def _():
    eq(Liste().AnzahlGeben(), 0, "leere Liste")
    eq(liste(("Mia", "Yoga"), ("Ole", "Fußball"), ("Ben", "Yoga")).AnzahlGeben(), 3, "drei Anmeldungen")

@test("AnzahlFuerKursGeben")
def _():
    l = liste(("Mia", "Yoga"), ("Ole", "Fußball"), ("Ben", "Yoga"), ("Ida", "Tanz"))
    eq(l.AnzahlFuerKursGeben("Yoga"), 2, "Yoga")
    eq(l.AnzahlFuerKursGeben("Tanz"), 1, "Tanz")
    eq(l.AnzahlFuerKursGeben("Schach"), 0, "Schach")

@test("Rekursiv, ohne Schleife in den Listenklassen")
def _():
    teil = SOURCE[SOURCE.index("class Abschluss"):SOURCE.index("class Liste:")]
    ok("while " not in teil and "for " not in teil, "In Abschluss und Knoten soll keine Schleife stehen (Rekursion verwenden)")
--- hint
`Abschluss.HintenEinfuegen` gibt einen neuen Knoten zurück, dessen Nachfolger der Abschluss selbst ist: `return Knoten(d, self)`.
--- hint
`Knoten.AnzahlFuerKursGeben`: Antwort des Nachfolgers holen und um 1 erhöhen, wenn der eigene Kurs passt.
--- explain
Mit dem Kompositum braucht keine Methode zu prüfen, ob ein Nachfolger existiert. Für das Sportverein-Projekt zeigt das auch den agilen Gedanken: Diese Iteration liefert eine kleine, aber lauffähige und getestete Version, die der Vorstand sofort ausprobieren kann.
:::


## [exam] Klausurtraining

:::exam title="Schülerzeitungs-App" points=4 kind=N
Die Schülerzeitung lässt eine App nach dem Wasserfallmodell entwickeln. Die Redaktion weiß noch nicht genau, welche Funktionen sie will, und ändert ihre Wünsche ständig. Erläutere, warum das Wasserfallmodell hier ungeeignet ist, und schlage eine Verbesserung vor.
--- solution
Im Wasserfallmodell werden die Anforderungen am Anfang in Lasten- und Pflichtenheft festgelegt; jede spätere Änderung erfordert ein teures Zurückgehen in frühere Phasen (1 P). Die Redaktion sieht erst bei der Abnahme ein lauffähiges Produkt, Missverständnisse fallen also spät auf (1 P). Verbesserung: agiles Vorgehen mit kurzen Iterationen (z. B. zwei Wochen); nach jeder Iteration ein lauffähiger Prototyp, den die Redaktion im Review ausprobiert; die Wünsche stehen als User-Storys im Backlog und werden vor jeder Iteration neu priorisiert (2 P).
:::

:::exam title="Notenberechnung nach der Schulordnung" points=3 kind=N
Für die Berechnung der Abiturnoten nach der fest vorgegebenen Schulordnung schlägt jemand ebenfalls ein agiles Vorgehen vor. Entscheide dich begründet für ein Vorgehen.
--- solution
Beide Entscheidungen sind möglich, die Begründung zählt. Für das Wasserfallmodell spricht: Die Anforderungen sind durch die Schulordnung vollständig bekannt und ändern sich nicht; das Ergebnis muss nachweisbar korrekt und dokumentiert sein; eine Abnahme durch die Schulleitung am Ende genügt; der Aufwand lässt sich gut planen (2 P). Klares Fazit (1 P). (Wer agil wählt, muss z. B. mit frühem Testen durch die Schulleitung begründen und den Nachteil der schlechteren Planbarkeit nennen.)
:::

:::exam title="Agil, aber schlecht umgesetzt" points=3 kind=N
Ein Start-up entwickelt eine Fitness-App nach eigener Aussage „agil“. Es veröffentlicht aber nur alle sechs Monate eine neue Version und spricht in der Zwischenzeit nicht mit den Nutzern. Nenne drei Verbesserungen.
--- solution
Je 1 P, z. B.: kürzere Iterationen (zwei bis vier Wochen) mit lauffähigem Zwischenstand; nach jeder Iteration Rückmeldung von Nutzern bzw. Kunden (Review) und Neupriorisierung des Backlogs; Anforderungen als User-Storys sammeln und priorisieren; tägliche kurze Stand-ups; Retrospektive am Ende jeder Iteration.
:::

:::exam title="Sicherheitskritische Steuerung" points=3 kind=N
Für die Steuerung eines Bahnübergangs gelten feste Normen, und die Software muss vor dem Einsatz zugelassen werden. Wähle ein Vorgehen, begründe deine Wahl und nenne einen Nachteil.
--- solution
(Erweitertes) Wasserfallmodell (1 P): klare Phasen mit dokumentierten, prüfbaren Ergebnissen; vollständige Spezifikation vor der Implementierung; umfassender Gesamttest und Abnahme vor dem Einsatz (1 P). Nachteil: Fehler in der Spezifikation fallen spät auf und sind teuer zu korrigieren; bis zum ersten lauffähigen Produkt vergeht viel Zeit (1 P).
:::

:::exam title="Vor- und Nachteile" points=4 kind=N
Nenne je zwei Vor- und Nachteile des Wasserfallmodells und des agilen Vorgehens.
--- solution
Wasserfall: + klare Struktur und gute Planbarkeit, + gute Dokumentation; − unflexibel bei geänderten Anforderungen, − Kunde sieht das Ergebnis erst spät (2 P). Agil: + flexibel, früh lauffähige Prototypen, + Fehler und Missverständnisse fallen früh auf; − schwerer planbar, − braucht viel Mitarbeit des Kunden, mehr Umbauten der Schnittstellen (2 P).
:::

:::exam title="Welches Vorgehen passt?" points=3 kind=N
Entscheide jeweils begründet: (i) Software für eine Ampelkreuzung nach fester Norm, Laufzeit drei Monate; (ii) eine neue Social-Media-App, bei der noch unklar ist, was die Nutzer wollen; (iii) die Erweiterung einer bestehenden Vereinsverwaltung um eine Funktion, die der Vorstand genau beschrieben hat.
--- solution
(i) Wasserfall: Anforderungen fest und bekannt, kurze Laufzeit, Prüfung vor Einsatz (1 P). (ii) Agil: Anforderungen unklar, Nutzerrückmeldung entscheidend, häufige Änderungen (1 P). (iii) Wasserfall vertretbar, weil die Anforderung klar und klein ist; agil ebenso möglich, wenn der Vorstand früh testen will (1 P, mit Begründung).
:::

:::exam title="User-Story und Tasks" points=3 kind=N
Formuliere für eine App der Schulbibliothek eine User-Story und zwei passende Tasks. Erkläre den Unterschied.
--- solution
User-Story, z. B. „Ausleihe verlängern: Schülerinnen und Schüler können die Ausleihfrist eines Buchs um zwei Wochen verlängern.“ (1 P) Tasks, z. B. „Methode FristVerlängern(tage) in AUSLEIHE implementieren“, „in BINBAUM die Methode Suchen(buchnummer) ergänzen und testen“ (1 P). Die User-Story beschreibt aus Nutzersicht ohne Fachbegriffe, was möglich sein soll; Tasks sind Arbeitspakete aus Entwicklersicht mit Fachbegriffen (1 P).
:::

:::exam title="Stand-up und Pair Programming" points=3 kind=N
Beschreibe den Ablauf eines Stand-up-Meetings und die beiden Rollen beim Pair Programming.
--- solution
Stand-up: höchstens 7 Minuten im Stehen; jedes Paar sagt, was seit dem letzten Treffen erledigt wurde, was als Nächstes kommt und welche Probleme es gab; keine Diskussion, bei Problemen wird ein Ansprechpartner für danach gefunden (1,5 P). Pair Programming: Der Driver bedient Tastatur und Maus, schreibt den Code und denkt laut; der Navigator stellt Fragen, achtet auf Lesbarkeit, Namen, Struktur und den Fokus auf die User-Story; die Rollen wechseln regelmäßig (1,5 P).
:::

:::exam title="Erweitertes Wasserfallmodell" points=2 kind=N
Erkläre, welches Problem das erweiterte Wasserfallmodell löst und warum es trotzdem Nachteile hat.
--- solution
Stellt sich spät heraus, dass eine Anforderung oder Schnittstelle nicht passt, kann man gezielt in eine frühere Phase zurückgehen und dabei möglichst viel bereits geleistete Arbeit behalten, statt neu zu beginnen (1 P). Jedes Zurückgehen kostet aber Zeit und Geld; sorgfältige Planung soll es selten machen (1 P).
:::

:::exam title="Anwendungsaufgabe: Kundenverwaltung nach Lastenheft" points=6 kind=N
Auszug aus einem Lastenheft: *Ausgangssituation:* Ein kleiner Betrieb verwaltet seine Kundendaten unsystematisch in Tabellen. *Ziel:* Kunden sollen schnell über den Nachnamen gefunden werden. *Funktionale Anforderungen:* Kunden mit Vorname, Nachname und Kundennummer aufnehmen; nach dem Nachnamen suchen; alle Kunden anzeigen. *Nicht-funktionale Anforderungen:* übersichtlich und erweiterbar; die Suche muss schneller als ein Durchgehen aller Kunden sein, Einfügen darf langsamer sein. *Abgrenzung:* keine grafische Oberfläche, keine dauerhafte Speicherung.

a) Nenne eine funktionale und eine nicht-funktionale Anforderung und erkläre den Unterschied. (2 P)
b) Wähle eine Datenstruktur und begründe die Wahl mit dem Lastenheft. (2 P)
c) Nenne zwei Diagrammarten, die in der Entwurfsphase sinnvoll sind, und eine, die es hier nicht ist. (2 P)
--- solution
a) Funktional (*was* das Programm tut): nach dem Nachnamen suchen. Nicht-funktional (*wie gut*, Eigenschaften): Suche schneller als linear (1 P je Teil, Unterschied inklusive).
b) Ein nach dem Nachnamen geordneter, möglichst ausgeglichener Binärbaum: Suche mit höchstens so vielen Vergleichen wie Ebenen statt aller Kunden; mit dem Kompositum und getrennter Datenklasse KUNDE bleibt er erweiterbar (2 P).
c) Sinnvoll: Klassendiagramm (Struktur, Aufgabenverteilung), Sequenzdiagramm (Ablauf von Suchen), Struktogramm für Algorithmen. Nicht sinnvoll: z. B. Datenflussdiagramm oder Zustandsdiagramm, weil es keine echten Datenflüsse bzw. Zustände gibt (2 P).
:::

:::exam title="Anwendungsaufgabe: Sportverein" points=7 kind=N:3,S:4
Ein Sportverein will eine Software für Anmeldungen zu Kursen. Der Vorstand möchte möglichst schnell eine erste Version nutzen und dann Wünsche der Mitglieder einarbeiten.

a) Wähle ein Vorgehen und begründe. (3 P)
b) In der ersten Iteration werden die Anmeldungen in Ankunftsreihenfolge in einer Liste mit dem Kompositum gespeichert (ANMELDUNG erbt von DATENELEMENT). Gib `AnzahlGeben()` für LISTE, KNOTEN und ABSCHLUSS in Pseudocode an und begründe, warum keine Prüfung auf „nichts“ nötig ist. (4 P)
--- solution
a) Agiles Vorgehen (1 P): Nach der ersten kurzen Iteration gibt es einen lauffähigen Prototyp, den der Verein sofort nutzt; die Wünsche der Mitglieder kommen als User-Storys ins Backlog und werden für die nächsten Iterationen priorisiert (2 P).

b)
```pseudo
// LISTE
methode GANZZAHL AnzahlGeben()
  return anfang.AnzahlGeben()
endemethode

// KNOTEN
methode GANZZAHL AnzahlGeben()
  return 1 + nachfolger.AnzahlGeben()
endemethode

// ABSCHLUSS
methode GANZZAHL AnzahlGeben()
  return 0
endemethode
```
(3 P.) Mit dem Kompositum hat jeder Knoten immer einen Nachfolger (KNOTEN oder ABSCHLUSS); der ABSCHLUSS beendet die Rekursion mit 0 (1 P).
:::
