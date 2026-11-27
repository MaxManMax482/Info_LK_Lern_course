---
id: f1
num: F1
part: F
title: Spickzettel und Glossar
short: Spickzettel
lead: Alles aus den Kapiteln I, II, III und VII auf einer Seite, dazu das Klausurformat, die Operatoren und was deine Lehrkraft zur Klausur angekündigt hat. Jedes Thema steht mit seiner Idee, seinem Muster in Pseudocode und Python und den Fehlern, die Punkte kosten. Das Glossar am Ende erklärt jeden Fachbegriff des Kurses. Nutz die Seite zum Wiederholen; jeder Abschnitt verweist auf die Lektion, in der das Thema ausführlich erklärt ist.
minutes: 45
uses: [b1, b2, b3, b4, c1, c2, c3, c4, c5, d1, d2, d3, d4, d5, e1, e2, e3]
goals:
  - das Muster jedes Algorithmus aus den Kapiteln I bis III und VII abrufen und aus dem Gedächtnis aufschreiben
  - jedem Fachbegriff seine Bedeutung zuordnen
  - die typischen Fehler kennen und wissen, wie man sie vermeidet
---

## [intro] So benutzt du diese Seite

Lies einen Abschnitt, deck die rechte Spalte jeder Brücke ab und schreib die Python-Version selbst; vergleiche dann. Kommt dir ein Abschnitt fremd vor, geh zurück zu der Lektion, die in seiner Überschrift verlinkt ist. Die Kurztests zwischen den Abschnitten mischen die Themen absichtlich, so wie die Klausur.

## [logic] I.1 Rekursion ([B1](#b1))

Eine Methode ist **rekursiv**, wenn sie sich selbst für ein **kleineres Problem derselben Art** aufruft.

| Teil | Frage | Beispiel `Fakultät(n)` |
|---|---|---|
| **Rekursionsende** | Welcher Fall wird direkt gelöst? | `n == 0` → 1 |
| **Rekursionsschritt** | Wie wird das Problem verkleinert? | `n * Fakultät(n - 1)` |
| **Abbruchbedingung** | Warum wird das Ende sicher erreicht? | n wird um 1 kleiner, erreicht also 0 |

:::bridge title="Die Form jeder rekursiven Methode"
methode Löse(problem)                     || def loese(problem):
    falls problem einfach dann            ||     if problem_ist_einfach:
        return direkte Lösung             ||         return direkte_loesung
    sonst                                 ||     else:
        teil = Löse(kleineres problem)    ||         teil = loese(kleineres_problem)
        return Lösung aus teil            ||         return loesung_aus(teil)
>> **Abstieg**: Die Aufrufe stapeln sich auf dem Aufrufstapel, jeder Rahmen wartet. **Aufstieg**: Die Rahmen kehren nacheinander zurück, jeder beendet seine Rechnung mit der Antwort von oben.
:::

- **linear rekursiv**: höchstens ein rekursiver Aufruf pro Ausführung (Fakultät, ggT). **mehrfach / baumartig rekursiv**: mehrere Aufrufe (Fibonacci, Hanoi), der Aufrufbaum verzweigt sich.
- **endrekursiv**: Der rekursive Aufruf ist die letzte Aktion, und sein Ergebnis wird unverändert zurückgegeben (`return GGT(b, a % b)`); `return n * F(n - 1)` ist **nicht** endrekursiv.
- Rekursion gegen Iteration: Rekursion ist kürzer und natürlich für verzweigte Probleme, braucht aber einen Rahmen pro aktivem Aufruf (`RecursionError`, wenn zu tief).
- Code, der **vor** dem rekursiven Aufruf steht, läuft beim Abstieg; Code **danach** läuft beim Aufstieg, in umgekehrter Reihenfolge.

:::quiz
Was gibt `f(3)` aus?

```python
def f(n):
    if n > 0:
        print(n)
        f(n - 1)
        print(n)
```
- [ ] 3 2 1
- [ ] 3 2 1 3 2 1
- [x] 3 2 1 1 2 3
- [ ] 1 2 3 3 2 1
--- explain
Das erste `print` läuft auf dem Weg nach unten (3, 2, 1). `f(0)` gibt nichts aus. Das zweite `print` läuft auf dem Weg zurück nach oben, der tiefste Rahmen zuerst (1, 2, 3).
:::

## [logic] I.2 Backtracking ([B2](#b2))

Bau eine Lösung **Schritt für Schritt** auf. Probier auf jeder Stufe jede Möglichkeit; ist sie zulässig, trag sie ein und geh eine Stufe tiefer. Hat eine Stufe keine Möglichkeit mehr, kehr zurück und **nimm** den letzten Eintrag **zurück**: Das ist das „Back“ im Backtracking.

:::bridge title="Backtracking-Schema"
methode SchrittAusführen(stufe)              || def schritt(stufe):
    für jede Möglichkeit m                   ||     for m in moeglichkeiten(stufe):
        falls m zulässig dann                ||         if zulaessig(m, stufe):
            m eintragen                      ||             eintragen(m, stufe)
            falls Lösung vollständig dann    ||             if vollstaendig(stufe):
                Lösung ausgeben              ||                 ausgeben()
            sonst                            ||             else:
                SchrittAusführen(stufe + 1)  ||                 schritt(stufe + 1)
            m wieder austragen               ||             austragen(m, stufe)
>> Damenproblem: Stufe = Spalte, Möglichkeit = Zeile. Sudoku: Stufe = leere Zelle, Möglichkeit = Ziffer 1–9. Rucksack: Stufe = Gegenstand, Möglichkeiten = nehmen / nicht nehmen. Für nur die **erste** Lösung gib `True` zurück, sobald eine Lösung vollständig ist, und beende alle Schleifen mit `if schritt(...): return True`.
:::

- Um die **beste** Lösung aufzuheben, speichere eine **Kopie** (`list(...)`, `[zeile[:] for zeile in feld]`), nie die Arbeitsliste selbst.
- Der Aufwand wächst exponentiell; **Abschneiden** (Zweige beenden, die nicht besser werden können) hilft.

## [logic] I.3 Graphen und Tiefensuche ([B3](#b3))

**Graph** = Knoten + Kanten; gerichtet/ungerichtet, gewichtet, zusammenhängend, zyklisch. **Adjazenzmatrix**: `matrix[i][j]` = Gewicht der Kante i → j, **−1** = keine Kante (in deinen Vorlagen). Ungerichtete Kanten kommen zweimal vor, die Matrix ist symmetrisch.

:::bridge title="Tiefensuche (rekursiv) und Breitensuche (Warteschlange)"
methode KnotenBesuchen(aktuell)              || def KnotenBesuchen(self, aktuell):
    aktuell markieren                        ||     self.besuchteKnoten.append(aktuell)
    für jeden Knoten nummer                  ||     for nummer in range(len(self.knoten)):
        falls Kante und nicht markiert dann  ||         if self.matrix[aktuell][nummer] > 0 and nummer not in self.besuchteKnoten:
            KnotenBesuchen(nummer)           ||             self.KnotenBesuchen(nummer)
methode Breitensuche(start)                  || def BreitensucheAusführen(self, start):
    start markieren, in Schlange             ||     besucht = [start]; schlange = [start]
    solange Schlange nicht leer              ||     while len(schlange) > 0:
        k = vorne entfernen; ausgeben        ||         k = schlange.pop(0)
        für jeden Nachbarn n von k           ||         for n in range(len(self.knoten)):
            falls n nicht markiert dann      ||             if self.matrix[k][n] > 0 and n not in besucht:
                n markieren, hinten anhängen ||                 besucht.append(n); schlange.append(n)
>> Tiefensuche: zuerst so tief wie möglich, der Aufrufstapel merkt sich den Rückweg. Breitensuche: zuerst alle Nachbarn (Entfernung 1, 2, …), eine Warteschlange ersetzt den Aufrufstapel. Die Nachbarn werden immer in **Matrixreihenfolge** geprüft.
:::

- Die Tiefensuche besucht jeden erreichbaren Knoten **genau einmal**; Markierungen werden nie entfernt.
- **Zusammenhang testen**: Tiefensuche von einem beliebigen Knoten; der Graph ist zusammenhängend, wenn danach alle Knoten markiert sind.

## [logic] I.4 Optimale Lösungen ([B4](#b4))

Finde **alle** Wege start → ziel und behalte den besten. Zwei Änderungen an der Tiefensuche: **auf dem Rückweg die Markierung entfernen**, **am Ziel anhalten**.

:::bridge title="KnotenBesuchen2: alle Wege und der kürzeste"
methode KnotenBesuchen(aktuell, ziel, länge)  || def KnotenBesuchen2(self, aktuell, ziel, länge):
    aktuell markieren, an Weg anhängen        ||     self.besuchteKnoten.append(aktuell); self.aktuellerWeg.append(self.knoten[aktuell])
    falls aktuell == ziel dann                ||     if aktuell == ziel:
        falls länge < optimaleLänge dann      ||         if länge < self.optimaleLänge:
            optimalerWeg = KOPIE von Weg      ||             self.optimalerWeg = list(self.aktuellerWeg)
            optimaleLänge = länge             ||             self.optimaleLänge = länge
    sonst                                     ||     else:
        für jeden Nachbarn nummer             ||         for nummer in range(len(self.knoten)):
            falls nicht markiert dann         ||             if self.matrix[aktuell][nummer] > 0 and nummer not in self.besuchteKnoten:
                KnotenBesuchen(nummer, ziel,  ||                 self.KnotenBesuchen2(nummer, ziel,
                    länge + Gewicht)          ||                     länge + self.matrix[aktuell][nummer])
    Markierung entfernen, Weg kürzen          ||     self.besuchteKnoten.remove(aktuell); self.aktuellerWeg.pop()
>> `optimaleLänge` beginnt bei ∞ (`float('inf')`). `länge` ist ein **Parameter**: Jeder Rahmen hat seinen eigenen Wert, auf dem Rückweg muss nichts abgezogen werden. Abschneiden: `if länge >= self.optimaleLänge: return` am Anfang.
:::

- **Labyrinth, irgendein Weg hinaus**: keine Markierung entfernen, am Ziel `return True` und nach oben weiterreichen; den Knoten nur in einer Sackgasse aus `weg` entfernen.
- **Handlungsreisender**: „vollständig“ heißt, alle Knoten sind besucht; den Rückweg nach Hause addieren; (n − 1)! Reihenfolgen.

:::quiz
Nach einer vollständigen Suche nach dem kürzesten Weg ist `optimalerWeg` leer, obwohl ein Weg gefunden wurde. Was ist der wahrscheinlichste Fehler?
- [ ] die Markierungen wurden auf dem Rückweg nicht entfernt
- [x] `self.optimalerWeg = self.aktuellerWeg` statt einer Kopie
- [ ] `optimaleLänge` wurde mit ∞ belegt
- [ ] `länge` wurde als Parameter übergeben
--- explain
Ohne Kopie ist `optimalerWeg` nur ein zweiter Name für die Arbeitsliste `aktuellerWeg`, die auf dem Rückweg wieder geleert wird. `list(self.aktuellerWeg)` erzeugt eine unabhängige Kopie.
:::

## [logic] II.1 Warteschlange ([C1](#c1))

**FIFO** (first in, first out): Einfügen am Ende, Entfernen am Anfang. Referenzen `anfang` und `ende`; jedes Element kennt seinen `nachfolger`.

:::bridge title="Einfügen und Entfernen mit allen Sonderfällen"
methode Einfügen(neu)                    || def Einfügen(self, neu):
    falls anfang == nichts dann          ||     if self.anfang is None:
        anfang = neu                     ||         self.anfang = neu
    sonst                                ||     else:
        ende.NachfolgerSetzen(neu)       ||         self.ende.NachfolgerSetzen(neu)
    ende = neu                           ||     self.ende = neu
methode Entfernen()                      || def Entfernen(self):
    falls anfang == nichts dann          ||     if self.anfang is None:
        return nichts                    ||         return None
    alt = anfang                         ||     alt = self.anfang
    anfang = anfang.NachfolgerGeben()    ||     self.anfang = self.anfang.NachfolgerGeben()
    falls anfang == nichts dann          ||     if self.anfang is None:
        ende = nichts                    ||         self.ende = None
    return alt                           ||     return alt
>> Drei Fälle prüfst du jedes Mal: leere Warteschlange, genau ein Element, mehrere Elemente. Feld gegen Warteschlange: Ein Feld hat eine feste Größe und direkten Zugriff über den Index; die Kette wächst und schrumpft, Zugriff aber nur durch Durchlaufen ab `anfang`.
:::

## [logic] II.2 Struktur und Daten trennen ([C2](#c2))

Die Datenklasse (PATIENT) soll nichts von Listen wissen. Ein **KNOTEN** trägt die Struktur (`nachfolger`) und verweist auf ein **DATENELEMENT** (`daten`). Dieselben Listenklassen funktionieren dann für beliebige Daten. Abstrakte Klasse DATENELEMENT: Jede Datenklasse verspricht `InformationAusgeben()`, `SchlüsselIstGleich(s)` (und `IstKleinerAls(d)` zum Sortieren).

## [logic] II.3 Einfach verkettete Liste ([C3](#c3))

Die Methoden arbeiten **rekursiv an den Knoten entlang**: LISTE startet, jeder KNOTEN erledigt seinen Teil und delegiert den Rest. Methoden, die die Kette ändern, verwenden das Muster **den neuen Rest zurückgeben**:

:::bridge title="nachfolger = nachfolger.Methode(…) / return selbst"
// LISTE                                     || # class Liste
anfang = anfang.EinfügenVor(dNeu, dVgl)      || self.anfang = self.anfang.EinfuegenVor(dneu, d_vergleich)
// KNOTEN                                    || # class Knoten
falls daten == dVgl dann                     || if self.daten == d_vergleich:
    return neu KNOTEN(dNeu, selbst)          ||     return Knoten(dneu, self)      # der neue Knoten nimmt meinen Platz ein
nachfolger = nachfolger.EinfügenVor(…)       || self.nachfolger = self.nachfolger.EinfuegenVor(dneu, d_vergleich)
return selbst                                || return self                        # ich bleibe
>> Gib **selbst** zurück, wenn sich hier nichts ändert, einen **neuen Knoten**, um vor dir einzufügen, deinen **nachfolger**, um zu verschwinden. Ohne Kompositum brauchen LISTE und KNOTEN zusätzlich Prüfungen `falls … ≠ nichts`.
:::

## [logic] II.4 Kompositum ([C4](#c4))

Das Ende der Liste ist ein echtes Objekt, der **ABSCHLUSS**. KNOTEN und ABSCHLUSS erben vom abstrakten **LISTENELEMENT**. Der ABSCHLUSS ist das Rekursionsende jeder Methode; Prüfungen auf nichts sind nicht nötig.

:::diagram classes caption="Kompositum: das Klassendiagramm, das du zeichnen können musst"
class LISTE @0,0 | anfang: LISTENELEMENT | 
abstract LISTENELEMENT @1.3,0 | | Methoden {abstract}
class KNOTEN @0.8,1.1 | daten; nachfolger | 
class ABSCHLUSS @1.9,1.1 | | 
abstract DATENELEMENT @0,2.1 | | 
assoc LISTE -> LISTENELEMENT : anfang [1]
inherit KNOTEN -> LISTENELEMENT
inherit ABSCHLUSS -> LISTENELEMENT
assoc KNOTEN -> LISTENELEMENT : nachfolger [1]
assoc KNOTEN -> DATENELEMENT : daten [1]
:::

| Methode | LISTE | KNOTEN | ABSCHLUSS |
|---|---|---|---|
| LängeGeben | anfang.LängeGeben() | nachfolger.LängeGeben() + 1 | 0 |
| HintenEinfügen(d) | anfang = anfang.HintenEinfügen(d) | nachfolger = nachfolger.HintenEinfügen(d); return selbst | return neu KNOTEN(d, selbst) |
| Suchen(s) | return anfang.Suchen(s) | falls daten passt: daten, sonst nachfolger.Suchen(s) | nichts |
| InformationAusgeben | anfang.InformationAusgeben() | daten.InformationAusgeben(); nachfolger.InformationAusgeben() | – |
| AnfangEntfernen | d = anfang.DatenelementGeben(); anfang = anfang.NachfolgerGeben(); return d | – | DatenelementGeben → nichts, NachfolgerGeben → selbst |
| EndeGeben(bisher) | anfang.EndeGeben(nichts) | nachfolger.EndeGeben(daten) | return bisher |
| EndeEntfernen | anfang = anfang.EndeEntfernen() | falls nachfolger.LängeGeben() == 0: return nachfolger; sonst Muster | return selbst |
| KnotenEntfernen(d) | anfang = anfang.KnotenEntfernen(d) | falls daten == d: return nachfolger; sonst Muster | return selbst |

Rollen im Entwurfsmuster: LISTENELEMENT = **Komponente**, KNOTEN = **Kompositum**, ABSCHLUSS = **Blatt**, LISTE = **Klient**.

:::quiz
In welcher Klasse liegt das Rekursionsende von `LängeGeben()`, wenn die Liste ein Kompositum ist?
- [ ] LISTE
- [ ] KNOTEN, in einem falls nachfolger == nichts
- [x] ABSCHLUSS
- [ ] LISTENELEMENT
--- explain
Der ABSCHLUSS antwortet 0, ohne einen weiteren Aufruf. Die Entscheidung zwischen Rekursionsschritt und Rekursionsende trifft die Klasse des empfangenden Objekts (Polymorphie), nicht ein `if`.
:::

## [logic] II.5 Stapel ([C5](#c5))

**LIFO** (last in, first out): Ablegen und Herunternehmen nur **oben**. Der STAPEL **nutzt** eine LISTE (Assoziation, keine Vererbung) und gibt nur zwei Methoden weiter; oben = Anfang der Liste.

:::bridge title="STAPEL delegiert an LISTE"
methode VorneEinfügen(d)              || def VorneEinfuegen(self, dNeu):
    liste.VorneEinfügen(d)            ||     self.liste.VorneEinfuegen(dNeu)
methode AnfangEntfernen()             || def AnfangEntfernen(self):
    return liste.AnfangEntfernen()    ||     return self.liste.AnfangEntfernen()
>> Beim leeren Stapel kommt nichts zurück (der ABSCHLUSS liefert None). Die Warteschlange nutzt dieselbe Liste mit HintenEinfügen und AnfangEntfernen (FIFO).
:::

- **Aufrufstapel**: Jeder Methodenaufruf wird mit Objekt, Rücksprungstelle und lokalen Variablen oben abgelegt; nur der oberste arbeitet. Aufbau bis zur Abbruchbedingung, dann Abbau.
- **Anwendungen**: Umkehren einer Reihenfolge, Rückgängig/Zurück, Klammerprüfung (öffnende ablegen, bei schließender die oberste herunternehmen und vergleichen, am Ende muss der Stapel leer sein), Rangiergleis, Patientenakte (neueste Behandlung oben).
- **Ist eine Ausgabereihenfolge möglich?** Simulieren: ablegen, bis das gewünschte Element oben liegt; liegt es schon im Stapel, aber nicht oben, ist die Reihenfolge unmöglich (z. B. 3, 1, 2).

## [logic] III.1 Bäume ([D1](#d1))

- **Begriffe**: Wurzel (kein Vorgänger), Knoten, Kante, Vorgänger/Nachfolger, **Blatt** (kein Nachfolger), **innerer Knoten**, **Teilbaum**, Pfad. **Tiefe** eines Knotens = Kanten von der Wurzel; **Ebene** *i* = alle Knoten der Tiefe *i*; **Höhe** = größte Tiefe. *k* Knoten ⇒ *k* − 1 Kanten; ein Baum ist ein zusammenhängender, kreisfreier Graph.
- **Geordneter Binärbaum**: höchstens zwei Nachfolger; für **jeden** Knoten liegen alle kleineren Schlüssel im linken, alle größeren im rechten **Teilbaum**. Wörter lexikographisch (Zeichen für Zeichen; cake < car; hero < heron).
- **Formen**: **entartet** (jeder Knoten ≤ 1 Nachfolger, wie eine Liste), **vollständig** (alle Ebenen voll, 2ⁿ − 1 Knoten), **balanciert** (bei jedem Knoten unterscheiden sich die Höhen der Teilbäume um höchstens 1).
- **Kapazität und Aufwand**: Ebene *i* fasst 2ⁱ Knoten, *n* Ebenen fassen 2ⁿ − 1. Mindestens nötig: kleinstes *n* mit 2ⁿ − 1 ≥ *k*. Höchstens so viele Vergleiche wie Ebenen (1000 → 10, 10⁶ → 20); eine Liste braucht bis zu *k*.
- **Liste umstrukturieren**: mittleres Element wird Wurzel, rekursiv mit beiden Hälften; bei gerader Anzahl immer dieselbe Mitte wählen.

| Ebenen *n* | 7 | 10 | 11 | 14 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|
| 2ⁿ − 1 | 127 | 1 023 | 2 047 | 16 383 | 131 071 | 262 143 | 524 287 | 1 048 575 |

## [logic] III.2 Suchen und Einfügen ([D2](#d2))

- **Suchen**: an der Wurzel beginnen; gleich → gefunden; kleiner → links, größer → rechts weitersuchen; leerer Teilbaum → nicht gefunden. Endrekursiv, also auch als Schleife (Struktogramm mit `aktuell`).
- **Einfügen**: denselben Weg gehen; wo die Suche enden würde, wird der neue Knoten als **Blatt** angehängt. Vorhandene Schlüssel werden nicht doppelt eingefügt.
- **Reihenfolge**: Der erste Schlüssel wird die Wurzel; ein Knoten kann erst nach allen seinen Vorfahren eingefügt worden sein. Sortiertes Einfügen ⇒ entarteter Baum.
- **Durchläufe**: **Inorder** (links, Knoten, rechts) = sortiert; **Preorder** (Knoten, links, rechts) baut beim Wiedereinfügen denselben Baum; **Postorder** (links, rechts, Knoten), z. B. für die Höhe.

## [logic] III.3 Binärbaum mit Kompositum ([D3](#d3))

:::diagram classes caption="Binärbaum als Kompositum"
class BINBAUM @0,0 | wurzel: BAUMELEMENT | Einfügen(d); Suchen(s): DATENELEMENT
abstract BAUMELEMENT @1.35,0 | | Einfügen(d): BAUMELEMENT {abstract}; Suchen(s): DATENELEMENT {abstract}
class ABSCHLUSS @0.8,1.15 | | 
class KNOTEN @1.95,1.15 | linkerNf; rechterNf; daten | 
abstract DATENELEMENT @1.95,2.2 | | SchlüsselIstGleich(s); SchlüsselIstGrößerAls(s)
assoc BINBAUM -> BAUMELEMENT : hat als Wurzel [1]
inherit ABSCHLUSS -> BAUMELEMENT
inherit KNOTEN -> BAUMELEMENT
assoc KNOTEN -> BAUMELEMENT : hat als Nachfolger [2]
assoc KNOTEN -> DATENELEMENT : verwaltet [1]
:::

| Methode | BINBAUM | KNOTEN | ABSCHLUSS |
|---|---|---|---|
| Einfügen(d) | wurzel = wurzel.Einfügen(d) | Schlüssel gleich: nichts; mein Schlüssel größer: linkerNf = linkerNf.Einfügen(d), sonst rechts; return selbst | return neu KNOTEN(d, neu ABSCHLUSS, neu ABSCHLUSS) |
| Suchen(s) | return wurzel.Suchen(s) | gleich: return daten; größer: return linkerNf.Suchen(s); sonst rechterNf | return nichts |
| IstVorhanden(s) | return wurzel.IstVorhanden(s) | wie Suchen, mit wahr statt daten | falsch |
| AnzahlGeben() | return wurzel.AnzahlGeben() | 1 + links + rechts | 0 |
| HöheGeben() | return wurzel.HöheGeben() | 1 + max(links, rechts) | −1 (Kanten zählen) bzw. 0 (Ebenen zählen) |
| TiefeGeben(s) | return wurzel.TiefeGeben(s) | gleich: 0; sonst t vom passenden Nachfolger; t = −1 ? −1 : t + 1 | −1 |
| InorderAusgeben() | wurzel.InorderAusgeben() | links; daten.InformationAusgeben(); rechts | – |

Ein Baum mit *k* Knoten hat *k* + 1 Abschlüsse. Einfügen erzeugt einen Knoten und zwei Abschlüsse; ein Abschluss fällt weg. Die Vergleiche stehen im DATENELEMENT, damit der Baum für beliebige Daten funktioniert.

:::quiz
Was gibt ein ABSCHLUSS bei `HöheGeben()` zurück, wenn die Höhe als größte Tiefe (Anzahl der Kanten) definiert ist?
- [ ] 0
- [x] −1
- [ ] 1
- [ ] nichts
--- explain
Ein Blatt (Knoten mit zwei Abschlüssen) soll Höhe 0 haben: 1 + max(−1, −1) = 0. Gibt der Abschluss 0 zurück, zählt die Methode die Ebenen statt der Kanten.
:::

## [logic] III.4 Binärbaum durchlaufen ([D4](#d4))

- **Pre / In / Post** = vor / zwischen / nach den beiden Teilbäumen: Preorder Knoten–links–rechts, Inorder links–Knoten–rechts, Postorder links–rechts–Knoten. Postorder leitet man aus dem Namen her.
- **Wofür:** Inorder → sortierte Ausgabe; Preorder → Baum sichern und identisch wiederherstellen, Struktur eingerückt ausgeben (`StrukturAusgeben(tiefe)`); Postorder (Vertiefung) → Wert eines Termbaums.
- **Keine Bedingung nötig**, weil jeder Knoten besucht wird; das Ende übernimmt der ABSCHLUSS.
- **Zählen statt Ausgeben:** KNOTEN `1 + links + rechts` (ggf. nur zählen, wenn die Daten passen), ABSCHLUSS 0. Das Alter hat nichts mit der Ordnung nach der ID zu tun → alle Knoten besuchen.
- Inorder-Ausgabe neu eingefügt → entartete Kette; Preorder-Ausgabe neu eingefügt → derselbe Baum.

## [logic] III.5 Datenkomprimierung ([D5](#d5))

- **Quadtree:** Bereich einfarbig → Blatt (S/W); sonst grauer Knoten G mit **vier** Nachfolgern in der Reihenfolge **oben links, oben rechts, unten rechts, unten links**; rekursiv bis einfarbig (spätestens 1×1). **Verlustfrei**, weil jedes Pixel in genau einem Blatt liegt.
- **Speicher:** 2 Bit pro Knoten (S, W, G). Einstieg: 21 Knoten = 42 Bit statt 64 Bit. Knotenanzahl : Pixelanzahl ist **nicht** der Kompressionsfaktor. Gut bei großen einfarbigen Flächen, schlecht bei feinen Mustern (Schachbrett: 85 Knoten = 170 Bit).
- **Unvollständig:** ein grauer Knoten ohne Nachfolger; dieser Bereich lässt sich nicht dekomprimieren.
- **Huffman (Vertiefung):** immer die zwei kleinsten Häufigkeiten zusammenfassen, links 0, rechts 1; präfixfrei, daher keine Trennzeichen; Codelängen hängen nur von den Häufigkeiten ab. „Treffen uns in Eisdiele“: 79 Bit, ≈ 3,43 Bit je Zeichen.

## [logic] VII.1 Wasserfall und agil ([E1](#e1))

- **Wasserfall:** Phasen nacheinander, jede abgeschlossen vor der nächsten (Analyse mit Lasten- und Pflichtenheft → Entwurf → Implementierung und Komponententest → Gesamttest und Abnahme → Installation und Wartung). **Erweitert:** gezieltes Zurückgehen, kostet trotzdem Zeit und Geld.
- **Agil:** Iterationen (z. B. 2 Wochen), jede liefert einen Prototyp; Backlog mit priorisierten **User-Storys** (Nutzersicht, ohne Fachbegriffe) → **Tasks** (Entwicklersicht, mit Fachbegriffen); Project Board, Stand-up (≤ 7 min, drei Fragen), Pair Programming (Driver/Navigator), Review, Retrospektive; Agiles Manifest.
- **Wann was:** feste, klare Anforderungen, kurze Laufzeit, sicherheitskritisch → Wasserfall. Unklare oder sich ändernde Anforderungen, Nutzerrückmeldung wichtig → agil.
- **Klausur:** keine Abfrage der Phasen, sondern Vor- und Nachteile und Anwendungsaufgaben (warum ungeeignet, Verbesserungen, begründet entscheiden).

## [logic] VII.2 Testen und Prototyping ([E2](#e2))

- **Fehlerarten:** Kompilierzeit-, Laufzeit-, logischer Fehler; logische sind am schwersten zu finden (keine Fehlermeldung).
- **Testfälle:** erwartetes Ergebnis vorher festlegen; Sonderfälle leer, ein Element, mehrere, Anfang, Ende, nicht vorhanden, doppelt.
- **Automatisierte Tests** (Testklasse wie LISTENTEST, `unittest`, `assert`) nach jeder Änderung wiederholen (Regressionstest).
- **Prototyping:** in Iterationen lauffähige, getestete Zwischenstände; Vorteile: früh Vorzeigbares, Feedback, Fehler früh und leicht zu finden, Blick auf das Wesentliche.

## [logic] Entwurfsmuster ([E3](#e3))

- **Entwurfsmuster:** bewährte, wiederverwendbare Lösungsschablone für ein wiederkehrendes Entwurfsproblem; gemeinsames Vokabular, erprobt, wartbar.
- **Kompositum:** Komponente (abstrakt), Kompositum, Blatt, Klient. Vorteil: keine Prüfung auf `nichts`, das Blatt beendet die Rekursion.
- **Trennung von Struktur und Daten:** KNOTEN → abstraktes DATENELEMENT ← PATIENT, HANDBALLSPIEL …; Wiederverwendung, unabhängige Änderung, Datenschutz.
- **MVC:** Model (Daten, Logik), View (Darstellung), Controller (Eingaben); Trennung nach Aufgabenbereichen.

## [logic] Was die Lehrkraft zur Klausur angekündigt hat

| Thema | Schwerpunkt |
|---|---|
| Rekursion | auch als **eigene Aufgabe ohne Liste oder Baum**, damit man dort unabhängig von Bäumen Punkte holen kann |
| Listen | vor allem das **Warum**: Trennung von Struktur und Daten (abstraktes DATENELEMENT im Hintergrund), keine Ende-Referenz nötig (Rekursion), Kompositum spart die Prüfungen auf `nichts`; FIFO/LIFO mit je drei Alltagsbeispielen |
| Stapel | unsicher, ob er drankommt |
| Bäume | Einfügen und Suchen mit Implementierung; **Preorder und Inorder** und wofür; Postorder nur aus dem Namen herleiten; Begriffe Höhe/Ebene (ab 0), vollständig, balanciert, entartet |
| Datenkomprimierung | **Quadtree** zeichnen oder erklären, **kein Huffman-Baum** |
| Softwareentwicklung | oberflächlich: Vor- und Nachteile Wasserfall/agil, was wann; **Anwendungsaufgabe** statt Phasenabfrage |

Die Klausur besteht dabei aus eigenen Teilaufgaben zu Rekursion, Liste und Baum.

## [logic] Klausurformat und Bewertung

**Format:** 40 BE, 60 Minuten Bearbeitung plus 20 Minuten Einlese- und Überarbeitungszeit. Ungefähr 60 % Text- und Diagrammaufgaben, 20 % Python, 20 % Pseudocode. Code in Python oder in Python-artigem Pseudocode, wenn nichts anderes verlangt ist. Die äußere Form geht in die Bewertung ein.

Was Lehrkräfte in korrigierten Klausuren angestrichen haben:

1. **Strings in Objektdiagrammen in Anführungszeichen**, Referenzen als Pfeile, nicht als Attributwert.
2. **Multiplizitäten** an jeder Assoziation (sonst −½ BE).
3. Sequenzdiagramm: **Akteur als Strichmännchen**; bei Kompositum **alle** Knoten und den Abschluss als eigene Lebenslinien; Rückgaben gestrichelt **mit Wert**.
4. **Aussagekräftige Methodennamen**.
5. **Rekursionsende robust**: `n <= 1` statt `n == 0`, wenn negative Eingaben möglich sind.
6. **`return`** vor dem rekursiven Aufruf nicht vergessen.
7. **Sonderfälle**: leere Liste (Division durch 0); 0 als Ergebnis für „leer“ ist falsch, wenn 0 ein echter Wert sein kann (Temperatur) → `nichts`.
8. **Vollständige Sätze**; bei „Bewerten / Beurteilen / Stellung nehmen“ ein **klares Urteil**.
9. Rand einhalten, sauber schreiben, im Zweifel neu schreiben.
10. Fachlich passende Klassennamen (DRUCKWERT, nicht DRUCKSENSOR, wenn ein Messwert gemeint ist).

## [logic] Operatoren

| Operator | Was erwartet wird |
|---|---|
| Nennen, Geben Sie an | Fakten ohne Begründung (z. B. Ausgabe eines Durchlaufs) |
| Beschreiben | Sachverhalt strukturiert in eigenen Worten (z. B. einen Algorithmus) |
| Erklären, Erläutern | mit Begründung und Zusammenhang, gern mit Beispiel |
| Begründen | eine Aussage mit Argumenten stützen (warum Liste statt Feld) |
| Entscheiden Sie begründet | eine klare Entscheidung **und** ihre Begründung |
| Bewerten, Beurteilen, Nehmen Sie Stellung | Kriterien abwägen und ein **Urteil** formulieren |
| Vergleichen, Stellen Sie gegenüber | Gemeinsamkeiten **und** Unterschiede |
| Analysieren | Code oder Diagramm untersuchen und die Funktionsweise herausarbeiten |
| Berechnen | Rechenweg nachvollziehbar angeben |
| Zeichnen, Modellieren, Stellen Sie dar | normgerechtes Diagramm |
| Implementieren, Geben Sie in Pseudocode an | lauffähiger bzw. eindeutiger Code mit allen nötigen Methoden |

## [logic] Diagramme in der Klausur

| Diagramm | Muss enthalten | Typische Punktverluste |
|---|---|---|
| **Objektdiagramm** | Kästen `name: KLASSE` (unterstrichen), Attributwerte, Referenzen als Pfeile | eine Referenz als Wert gezeichnet; den ABSCHLUSS vergessen; zwei ABSCHLUSS-Objekte |
| **Klassendiagramm** | Klassenname, Attribute, Methoden; Assoziationen mit Name und **Multiplizität**; Vererbung als hohles Dreieck; abstrakt *kursiv* / «abstract» | KNOTEN → KNOTEN statt KNOTEN → LISTENELEMENT; fehlende Multiplizitäten |
| **Sequenzdiagramm** | Objekte oben mit gestrichelten **Lebenslinien**, Aktivierungsbalken, Aufruf = durchgezogener Pfeil mit Methodenname, Rückgabe = gestrichelter Pfeil **mit dem zurückgegebenen Wert** | fehlende Rückgabewerte; das Objekt, das eine Nachricht empfängt, muss die nächste Nachricht von seiner eigenen Lebenslinie aus zeichnen |
| **Aufrufbaum** | ein Kasten pro Aufruf mit seinen Parametern, Ergebnisse an die Kanten geschrieben | vergessen, dass Ergebnisse nach oben zurückwandern |
| **Struktogramm** | Sequenz, falls (zwei Zweige), wiederhole solange / für | falsche Verschachtelung |
| **Binärbaum** | Knoten als Kästchen mit Schlüssel, Kanten als Pfeile, linker und rechter Nachfolger eindeutig unterscheidbar (auch bei nur einem Nachfolger); im Kompositum-Objektdiagramm jeden Abschluss als eigenes Objekt | Einfügereihenfolge ignoriert; einen einzelnen Nachfolger mittig gezeichnet; nur die direkten Nachfolger statt des ganzen Teilbaums verglichen |

## [logic] Die teuersten Fehler

1. Kein Rekursionsende oder eines, das nie erreicht wird → `RecursionError` ([B1](#b1)).
2. `return` vor dem rekursiven Aufruf vergessen → das Ergebnis geht verloren, `None` kommt zurück ([B1](#b1), [C3](#c3)).
3. Backtracking ohne **Zurücknehmen** → spätere Zweige sehen ein belegtes Feld ([B2](#b2)).
4. Die beste Lösung ohne **Kopie** speichern ([B4](#b4)).
5. In der normalen Tiefensuche Markierungen entfernen (sie besucht Knoten dann mehrfach) oder bei der Suche nach allen Wegen **nicht** entfernen ([B3](#b3), [B4](#b4)).
6. Warteschlange: die Sonderfälle „leer“ und „ein Element“ vergessen, besonders `ende = nichts` nach dem Entfernen des letzten ([C1](#c1)).
7. Mit `nichts` in der falschen Reihenfolge prüfen: `anfang.NachfolgerGeben()`, bevor `anfang ≠ nichts` geprüft ist → AttributeError ([A8](#a8)).
8. Beim Muster „neuen Rest zurückgeben“: `return self` vergessen oder `return self.nachfolger`, wo `return self` nötig ist ([C3](#c3), [C4](#c4)).
9. Kompositum: die Assoziation KNOTEN → KNOTEN statt KNOTEN → LISTENELEMENT, oder mehrere ABSCHLUSS-Objekte ([C4](#c4)).
10. Python: `self.` vor Attributen und Methoden vergessen, `=` statt `==`, falsche Einrückung ([A2](#a2), [A7](#a7)).

Und für Stapel und Bäume:

11. Stapel und Warteschlange verwechseln: Der Stapel fügt **vorne** ein (LIFO), die Warteschlange **hinten** (FIFO) ([C5](#c5)).
12. Geordnet nur an den direkten Nachfolgern geprüft statt am ganzen Teilbaum ([D1](#d1)).
13. Höhe und Anzahl der Ebenen verwechselt; 2ⁿ − 1 mit 2ⁿ verwechselt ([D1](#d1)).
14. Beim Einfügen die Zuweisung `linkerNf = linkerNf.Einfügen(d)` oder das `return selbst` vergessen ([D3](#d3)).
15. Bei `TiefeGeben` zu −1 noch 1 addiert ([D3](#d3)).

Und für die neuen Kapitel:

16. Quadtree: Nachfolger in falscher Reihenfolge oder einen einfarbigen Bereich weiter geteilt; grauer Knoten mit weniger als vier Nachfolgern ([D5](#d5)).
17. Knotenanzahl und Pixelanzahl als Kompressionsfaktor angegeben (2 Bit pro Knoten vergessen) ([D5](#d5)).
18. Bei Wasserfall/agil nur Begriffe aufgezählt statt auf das beschriebene Projekt bezogen; bei „Entscheide dich“ kein klares Urteil ([E1](#e1)).
19. Testfälle ohne erwartetes Ergebnis oder ohne Sonderfall „leer“ ([E2](#e2)).

## [intro] Glossar

Die englischen Begriffe helfen dir, Pythons Fehlermeldungen und Dokumentation zu lesen.

| Begriff | Englisch | Bedeutung | Lektion |
|---|---|---|---|
| **Rekursion**, rekursiv | recursion | eine Methode ruft sich selbst für ein kleineres Problem derselben Art auf | B1 |
| **Rekursionsende** | base case | Fall, der direkt gelöst wird, ohne weiteren Aufruf | B1 |
| **Rekursionsschritt** | recursive step | Zurückführen des Problems auf ein kleineres, mit einem rekursiven Aufruf | B1 |
| **Abbruchbedingung** | termination condition | Garantie, dass das Rekursionsende erreicht wird | B1 |
| **Abstieg / Aufstieg** | winding / unwinding | Aufrufe stapeln sich / kehren nacheinander zurück | B1 |
| **Aufrufbaum** | call tree | Zeichnung aller Aufrufe mit Parametern und Ergebnissen | B1 |
| **Aufrufstapel** (Stack) | call stack | die Rahmen aller aktiven Aufrufe, der neueste oben | A5, B1 |
| **linear / mehrfach rekursiv** | linear / tree recursion | höchstens ein / mehrere rekursive Aufrufe pro Ausführung | B1 |
| **endrekursiv** | tail recursive | rekursiver Aufruf ist die letzte Aktion, Ergebnis wird unverändert weitergegeben | B1 |
| **iterativ** | iterative | mit einer Schleife statt mit Rekursion | B1 |
| **Backtracking** | backtracking | systematisches Ausprobieren mit Zurücknehmen | B2 |
| **zurücknehmen / austragen** | undo | den letzten Eintrag beim Zurückgehen entfernen | B2 |
| **Graph, Knoten, Kante** | graph, node (vertex), edge | | B3 |
| **gerichtet / ungerichtet** | directed / undirected | Kanten in einer / beiden Richtungen benutzbar | B3 |
| **gewichtet** | weighted | Kanten tragen Zahlen | B3 |
| **zusammenhängend** | connected | jeder Knoten ist von jedem anderen aus erreichbar | B3 |
| **zyklisch** | cyclic | enthält einen Zyklus | B3 |
| **Adjazenzmatrix** | adjacency matrix | Tabelle mit den Kantengewichten, −1 = keine Kante | B3 |
| **Tiefensuche** | depth-first search | rekursiver Besuch aller erreichbaren Knoten, zuerst in die Tiefe | B3 |
| **Breitensuche** | breadth-first search | Besuch nach Entfernung, mit einer Warteschlange | B3 |
| **optimaler Weg / optimale Länge** | optimal path / length | beste bisher gefundene vollständige Lösung | B4 |
| **Abschneiden** | pruning (branch and bound) | einen Zweig beenden, der nicht besser werden kann | B4 |
| **Handlungsreisender** | travelling salesman | kürzeste Rundreise durch alle Knoten | B4 |
| **Warteschlange** | queue (FIFO) | hinten einfügen, vorne entfernen | C1 |
| **Feld** | array | Folge fester Größe mit Zugriff über den Index | C1 |
| **Referenz / Verweis** | reference | ein Attribut, das auf ein Objekt zeigt | A8 |
| **nichts** | None / null | kein Objekt | A8 |
| **Nachfolger** | successor | das nächste Element in einer Kette | C1 |
| **Trennung von Struktur und Daten** | separation of structure and data | KNOTEN trägt die Kette, DATENELEMENT den Inhalt | C2 |
| **KNOTEN** (Liste) | node | Element der Kette mit `daten` und `nachfolger` | C2 |
| **DATENELEMENT** | data element | abstrakte Klasse für beliebige gespeicherte Daten | C2 |
| **einfach verkettete Liste** | singly linked list | jeder Knoten kennt nur seinen Nachfolger | C3 |
| **Entwurfsmuster** | design pattern | bewährte Lösungsschablone für ein wiederkehrendes Entwurfsproblem | C4 |
| **Kompositum** | composite pattern | Komponente, Kompositum, Blatt | C4 |
| **LISTENELEMENT** | list element | abstrakte Komponente der Liste | C4 |
| **ABSCHLUSS** | end object (terminator) | Blatt der Liste, Rekursionsende aller Methoden | C4 |
| **Klasse, Objekt, Attribut, Methode** | class, object, attribute, method | | A7 |
| **Konstruktor** | constructor | `__init__`, setzt die Attribute eines neuen Objekts | A7 |
| **Vererbung, Ober-/Unterklasse** | inheritance, super-/subclass | | A9 |
| **überschreiben** | override | eine geerbte Methode neu definieren | A9 |
| **Polymorphie** | polymorphism | dieselbe Nachricht, unterschiedliches Verhalten je nach Objekt | A9 |
| **abstrakte Klasse** | abstract class | kann nicht instanziiert werden, beschreibt, was Unterklassen bereitstellen müssen | A9 |
| **Schnittstelle** | interface | nur abstrakte Methoden | A9 |
| **Multiplizität** | multiplicity | wie viele Objekte an einer Assoziation beteiligt sind | A7, C4 |
| **Rückgabewert** | return value | Ergebnis, das mit `return` zurückgegeben wird | A5 |
| **Parameter / lokale Variable** | parameter / local variable | Werte, die zu einem Aufruf gehören | A5 |
| **Stapel** | stack (LIFO) | vorne (oben) einfügen und vorne entfernen | C5 |
| **LIFO / FIFO** | last in, first out / first in, first out | Prinzip des Stapels / der Warteschlange | C5 |
| **Baum** | tree | zusammenhängender, kreisfreier Graph mit einer Wurzel | D1 |
| **Wurzel** | root | einziger Knoten ohne Vorgänger | D1 |
| **Blatt / innerer Knoten** | leaf / inner node | Knoten ohne / mit Nachfolger | D1 |
| **Teilbaum** | subtree | ein Knoten mit allen Knoten unter ihm | D1 |
| **Tiefe, Ebene, Höhe** | depth, level, height | Kanten bis zur Wurzel; alle Knoten gleicher Tiefe; größte Tiefe | D1 |
| **Binärbaum** | binary tree | jeder Knoten hat höchstens zwei Nachfolger (links, rechts) | D1 |
| **geordneter Binärbaum** | binary search tree | links kleinere, rechts größere Schlüssel, für jeden Teilbaum | D1 |
| **lexikographisch** | lexicographic | Ordnung wie im Wörterbuch, Zeichen für Zeichen | D1 |
| **entartet / vollständig / balanciert** | degenerate / perfect / balanced | Kette / alle Ebenen voll / Höhenunterschied der Teilbäume höchstens 1 | D1 |
| **Inorder / Preorder / Postorder** | in-order / pre-order / post-order traversal | Durchlaufreihenfolgen links–Knoten–rechts / Knoten zuerst / Knoten zuletzt | D2 |
| **BAUMELEMENT** | tree element | abstrakte Komponente des Baum-Kompositums | D3 |
| **Durchlauf, Traversierung** | traversal | jeden Knoten eines Baums genau einmal besuchen | D4 |
| **StrukturAusgeben** | – | Preorder-Ausgabe, eingerückt nach Tiefe | D4 |
| **Termbaum** | expression tree | Rechenterm als Baum, Zahlen in den Blättern | D4 |
| **verlustfreie Kompression** | lossless compression | Original lässt sich exakt wiederherstellen | D5 |
| **Quadtree** | quadtree | Baum, dessen innere Knoten genau vier Nachfolger haben; zerlegt ein Bild in Viertel | D5 |
| **Huffman-Code, präfixfrei** | Huffman code, prefix-free | kurze Codes für häufige Zeichen; kein Code ist Anfang eines anderen | D5 |
| **Wasserfallmodell** | waterfall model | Phasen nacheinander, jede abgeschlossen vor der nächsten | E1 |
| **Lastenheft / Pflichtenheft** | requirements / specification | was der Kunde will / wie der Auftragnehmer es umsetzt | E1 |
| **agil, Iteration, Prototyp** | agile, iteration, prototype | in festen Zeitfenstern lauffähige Zwischenstände entwickeln | E1, E2 |
| **Backlog, User-Story, Task** | backlog, user story, task | priorisierte Anforderungen; Anforderung aus Nutzersicht; Arbeitspaket aus Entwicklersicht | E1 |
| **Stand-up, Review, Retrospektive** | stand-up, review, retrospective | Kurzbesprechung; Vorstellen der Ergebnisse; Rückblick auf den Arbeitsprozess | E1 |
| **Pair Programming (Driver, Navigator)** | pair programming | zu zweit programmieren: einer schreibt, einer prüft und lenkt | E1 |
| **Kompilierzeit-, Laufzeit-, logischer Fehler** | syntax, runtime, logic error | Fehler vor dem Start / Absturz während des Laufs / falsches Ergebnis ohne Meldung | E2 |
| **Testfall, Regressionstest** | test case, regression test | Eingabe mit erwartetem Ergebnis; alle Tests nach jeder Änderung wiederholen | E2 |
| **Test-Driven Development** | TDD | erst der Test, dann der Code | E2 |
| **Entwurfsmuster** | design pattern | bewährte Lösungsschablone für ein wiederkehrendes Entwurfsproblem | E3 |
| **Model, View, Controller** | MVC | Daten und Logik, Darstellung, Eingaben getrennt | E3 |
| **GANZZAHL, KOMMAZAHL, ZEICHENKETTE, WAHRHEITSWERT** | int, float, str, bool | Datentypen in der Notation deines Kurses | A1 |
