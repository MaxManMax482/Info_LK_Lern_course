---
id: d5
num: D5
part: D
title: Datenkomprimierung mit Bäumen
short: Komprimierung
lead: Bilder und Texte sollen wenig Speicher brauchen, ohne dass Information verloren geht. Ein Quadtree zerlegt ein Bild rekursiv in Viertel und speichert einfarbige Flächen als ein einziges Blatt. Diese Lektion behandelt den Quadtree ausführlich, denn genau den hat deine Lehrkraft für die Klausur angekündigt, und danach als Vertiefung die Huffman-Codierung für Texte (12_III_5).
minutes: 90
uses: [d4, d1, b1]
goals:
  - zu einer Pixelgrafik den Quadtree zeichnen (Reihenfolge oben links, oben rechts, unten rechts, unten links)
  - den Algorithmus zum Erstellen eines Quadtrees in Worten und in Pseudocode beschreiben und begründen, dass er rekursiv ist
  - Speicherbedarf von Quadtree und Pixeldarstellung vergleichen und erklären, für welche Bilder sich das Verfahren lohnt
  - einen Quadtree dekomprimieren und erkennen, wann ein Quadtree unvollständig ist
  - (Vertiefung) einen Huffman-Baum aufbauen, Codes ablesen und eine Nachricht dekodieren
---

## [logic] Verlustfrei komprimieren (12_III_5_Einstieg)

In der medizinischen Diagnostik oder in Spielen sollen Bilder **wenig Speicher** brauchen, aber **kein Pixel** darf sich verändern. Ein solches Verfahren heißt **verlustfreie Kompression**: Aus den komprimierten Daten lässt sich das Original exakt wiederherstellen. (Verlustbehaftete Verfahren wie JPEG verändern das Bild dagegen ein wenig.)

Die Einstiegsaufgabe zeigt die Landschaft eines 2D-Spiels von oben: grünes Land, blaues Wasser. Für einen 8×8-Ausschnitt genügt eine Schwarz-Weiß-Darstellung (schwarz = Land, weiß = Wasser), denn es gibt nur zwei Farben, und jede steht eindeutig für eine (Aufgabe a).

:::diagram pixels caption="Der 8×8-Ausschnitt; die roten Linien zeigen die Teilung in vier und sechzehn Bereiche"
SSSSSSS.
SSSSSS..
SSSS....
SSSS....
..SS....
...S....
........
........
teilung: ja
nummern: ja
:::

## [logic] Der Quadtree

Das Bild wird in **vier gleich große Bereiche** geteilt. Für jeden Bereich wird geprüft, ob er nur eine Farbe enthält:

- **einfarbig** → ein **Blatt** in dieser Farbe (S = schwarz, W = weiß), fertig;
- **gemischt** → ein **grauer Knoten G**; der Bereich wird wieder in vier Bereiche geteilt, und für jeden geschieht dasselbe.

Die vier Nachfolger eines grauen Knotens stehen immer in derselben Reihenfolge, im Uhrzeigersinn: **1 oben links, 2 oben rechts, 3 unten rechts, 4 unten links**. So ist der Einstiegsabbildung deiner Lehrkraft nummeriert.

:::diagram bintree caption="Quadtree des Ausschnitts: 21 Knoten (G = grau, S = schwarz, W = weiß)"
nary: ja
ebenen: ja
G(S,G(S,G(S,W,W,W),W,W),W,G(W,G(S,S,S,W),W,W))
:::

- **4×4-Ebene (Aufgabe b):** Bereich 1 ist komplett schwarz → Blatt S. Bereich 3 ist komplett weiß → Blatt W. Die Bereiche 2 und 4 sind gemischt → grau.
- **2×2-Ebene (Aufgabe c):** In Bereich 2 ist das linke obere Viertel schwarz, das rechte obere gemischt, die unteren beiden weiß. In Bereich 4 ist nur das rechte obere Viertel gemischt.
- **1×1-Ebene (Aufgabe d):** unter dem grauen Knoten von Bereich 2: S, W, W, W; unter dem grauen Knoten von Bereich 4: S, S, S, W.
- **Rekursiv (Aufgabe e):** Jeder gemischte Bereich wird mit **demselben** Verfahren behandelt wie das ganze Bild. Die Rekursion endet bei einfarbigen Bereichen, spätestens bei einem einzelnen Pixel.
- **Verlustfrei (Aufgabe f):** Jedes Pixel liegt in genau einem Blatt, und das Blatt nennt seine Farbe. Das Bild lässt sich deshalb exakt rekonstruieren. Gespart wird, weil eine einfarbige Fläche nur einen Knoten braucht.
- **Zoom (Aufgabe g, für Schnelle):** Zum Herauszoomen genügen die oberen Ebenen des Baums; Details muss man erst berechnen, wenn man hineinzoomt.

:::key title="Speicherbedarf"
Ein Knoten hat drei mögliche Zustände (S, W, G) und braucht deshalb **2 Bit**. Der Einstiegsbaum braucht 21 · 2 = **42 Bit**, die Pixel einzeln 64 · 1 = **64 Bit**. Das Verhältnis 64 : 21 ist also **nicht** der Kompressionsfaktor (Aufgabe 7 d).
:::

:::viz quadtree
{"preset": "einstieg"}
:::

## [logic] Der Algorithmus in Worten und in Pseudocode (Aufgabe 7 b)

*Prüfe, ob der Bereich nur eine Farbe enthält. Wenn ja, ist der Knoten ein Blatt mit dieser Farbe. Wenn nein, ist er ein grauer Knoten; teile den Bereich in vier gleich große Teilbereiche und erstelle für jeden Teilbereich in der Reihenfolge oben links, oben rechts, unten rechts, unten links auf dieselbe Weise einen Teilbaum.*

```pseudo
methode KNOTEN QuadtreeErstellen(bereich)
  falls bereich enthält nur schwarze Pixel dann
    return neu BLATT(schwarz)
  endefalls
  falls bereich enthält nur weiße Pixel dann
    return neu BLATT(weiß)
  endefalls
  k = neu GRAUERKNOTEN()
  für jeden teil in [oben links, oben rechts, unten rechts, unten links] von bereich
    k.NachfolgerHinzufügen(QuadtreeErstellen(teil))
  endefür
  return k
endemethode
```

## [logic] Wann lohnt sich ein Quadtree? (Aufgabe 7 c, d)

Ein Quadtree spart dann viel, wenn das Bild **große einfarbige Flächen** hat, die genau auf die Viertel passen: Grundrisse, Karten, Logos, Spielfelder aus Kacheln, Masken in der Medizin. Bei feinen Mustern oder Rauschen ist fast jeder Bereich gemischt, und der Baum wird **größer** als die Pixeldaten.

::::cols
#### Aufgabe 7: 25 Knoten = 50 Bit
:::diagram pixels
..SSSS..
..SSSS..
.SSS....
.SSS....
..SSSSSS
...SSSSS
....SSSS
....SSSS
teilung: ja
:::
--- col
#### Schachbrett: 85 Knoten = 170 Bit
:::diagram pixels
S.S.S.S.
.S.S.S.S
S.S.S.S.
.S.S.S.S
S.S.S.S.
.S.S.S.S
S.S.S.S.
.S.S.S.S
teilung: ja
:::
::::

Beim Schachbrett ist kein Bereich größer als ein Pixel einfarbig: Der Baum ist voll besetzt mit 1 + 4 + 16 + 64 = 85 Knoten, also 170 Bit statt 64 Bit. Der Quadtree ist hier **schlechter** als gar keine Kompression.

:::diagram bintree caption="Quadtree zu Aufgabe 7 a"
nary: ja
G(G(W,S,S,G(W,S,S,W)),G(S,W,W,W),S,G(W,G(S,S,S,W),W,W))
:::

## [logic] Dekomprimieren und unvollständige Quadtrees (Aufgabe 7 e, f)

Zum **Dekomprimieren** liest man den Baum von der Wurzel aus: Ein Blatt färbt seinen ganzen Bereich, ein grauer Knoten verteilt die vier Viertel auf seine Nachfolger.

In Aufgabe 7 ist ein Quadtree abgebildet, dessen vierter Wurzelnachfolger **grau** ist, aber **keine Nachfolger** hat:

:::diagram bintree caption="Der unvollständige Quadtree aus Aufgabe 7 e"
nary: ja
G(S,W,G(S,G(S,S,S,W),W,G(W,S,S,S)),G{red})
:::

Ein grauer Knoten bedeutet „gemischt, siehe Nachfolger“. Ohne Nachfolger fehlt die Information über diesen Bereich: Der Baum ist **nicht vollständig** (Aufgabe e). Dekomprimieren lassen sich nur die drei anderen Viertel (Aufgabe f):

:::diagram pixels caption="Soweit möglich dekomprimiert; grau = unbekannt"
SSSS....
SSSS....
SSSS....
SSSS....
????SSSS
????SS.S
????.S..
????SS..
teilung: ja
:::

## [logic] Selbst üben: Quadtrees zeichnen

Deine Lehrkraft hat angekündigt, in der Klausur eine „richtig hässliche Pixelgrafik“ zu geben, zu der du den Quadtree zeichnen sollst. Hol dir hier beliebig viele Zufallsbilder. Schreib den Baum in Klammerschreibweise, z. B. `G(W,S,G(S,W,W,W),S)`, und lass ihn prüfen. Mit einem Klick auf ein Pixel änderst du das Bild.

:::viz quadtree
{"mode": "train", "preset": "zufall"}
:::

:::warn title="Typische Fehler"
Die Reihenfolge der Nachfolger vertauscht (es ist **im Uhrzeigersinn**: oben links, oben rechts, unten rechts, unten links). Einen einfarbigen Bereich trotzdem weiter geteilt. Bei einem grauen Knoten nicht genau vier Nachfolger gezeichnet. Im Zweifel schreibst du die Reihenfolge, die du verwendest, in der Klausur dazu.
:::

:::note title="Mehr als zwei Farben (Vertiefung)"
Das Verfahren funktioniert mit beliebig vielen Farben: Ein Blatt speichert dann seine Farbe, ein Knoten ist grau, sobald mehr als eine Farbe vorkommt. Bei drei Farben gibt es vier Zustände (drei Farben und grau), also weiterhin 2 Bit pro Knoten; die Pixel einzeln brauchen dann 2 Bit pro Pixel.
:::

## [logic] Huffman-Codierung (Vertiefung)

:::note title="Vertiefung"
Die Huffman-Codierung kam im Unterricht vor (12_III_5 Aufgaben 1 und 3). Deine Lehrkraft hat für die Klausur aber ausdrücklich **den Quadtree und nicht den Huffman-Baum** angekündigt.
:::

Texte bestehen aus Zeichen, die verschieden häufig vorkommen. Mit 8 Bit für jedes Zeichen verschenkt man Platz. Die **Huffman-Codierung** gibt häufigen Zeichen **kurze** und seltenen Zeichen **lange** Codes:

1. Zähle, wie oft jedes Zeichen vorkommt. Jedes Zeichen ist zunächst ein eigener Baum mit seiner Häufigkeit.
2. Fasse die **zwei Bäume mit den kleinsten Häufigkeiten** zu einem neuen Baum zusammen; seine Häufigkeit ist die Summe.
3. Wiederhole Schritt 2, bis nur noch ein Baum übrig ist.
4. Beschrifte jede Kante nach links mit **0**, nach rechts mit **1**. Der Code eines Zeichens ist der Weg von der Wurzel zu seinem Blatt.

:::viz huffman
{"text": "Treffen uns in Eisdiele"}
:::

Für „Treffen uns in Eisdiele“ (23 Zeichen, e 4-mal, n, i und Leerzeichen je 3-mal, f und s je 2-mal, sechs Zeichen je einmal) bekommen e, n, i und das Leerzeichen 3-Bit-Codes, alle anderen 4-Bit-Codes: **79 Bit** statt 184 Bit, also rund **3,43 Bit je Zeichen** (Aufgabe 1 c). Ordnet man die Blätter anders an (Aufgabe 1 a), ändern sich die einzelnen Bitmuster, **die Codelängen aber nicht** (Aufgabe 1 b).

**Präfixfrei.** Kein Code ist der Anfang eines anderen, denn Zeichen stehen nur in Blättern. Deshalb braucht eine Bitfolge keine Trennzeichen: Man läuft von der Wurzel los und ist an einem Blatt genau dann, wenn ein Zeichen fertig ist.

:::diagram bintree caption="Der Huffman-Baum aus Aufgabe 3 (zwei Häufigkeiten fehlen)"
labels: 0|1
13(5("S|2","A|3"),"?"(4("M|2","R|2"),4("?"("Y|1","E|1"),2("I|1","␣|1"))))
:::

Die fehlenden Häufigkeiten sind **8** (rechter Nachfolger der Wurzel, 13 − 5) und **2** (1 + 1). Die Nachricht `1000110111100000011111 1000111001101101` ergibt **MARISSA MAYER** (Aufgabe 3 b).

**Nachteile (Aufgabe 1 d):** Der Baum bzw. die Häufigkeitstabelle muss mitgespeichert werden, bei kurzen Texten lohnt es sich kaum; der Text muss zweimal gelesen werden (zählen, dann kodieren); ein einziges falsches Bit verschiebt alle folgenden Zeichen.

## [bridge] Vom Pseudocode zu Python

:::bridge title="Quadtree erstellen"
methode QuadtreeErstellen(bild, zeile, spalte, größe) || def Quadtree(bild, zeile, spalte, groesse):
  farben = alle Farben im Bereich ||     farben = set()
>> Eine Python-Menge (`set`) speichert jede Farbe nur einmal. Zwei Schleifen laufen über alle Pixel des Bereichs.
  ||     for i in range(zeile, zeile + groesse):
  ||         for j in range(spalte, spalte + groesse):
  ||             farben.add(bild[i][j])
  falls nur eine Farbe dann ||     if len(farben) == 1:
    return BLATT(diese Farbe) ||         return bild[zeile][spalte]
  h = größe / 2 ||     h = groesse // 2
  return GRAU(QuadtreeErstellen(oben links), … ) ||     return ("G", Quadtree(bild, zeile, spalte, h),
  ||                  Quadtree(bild, zeile, spalte + h, h),
  ||                  Quadtree(bild, zeile + h, spalte + h, h),
  ||                  Quadtree(bild, zeile + h, spalte, h))
>> Statt eigener Klassen BLATT und GRAUERKNOTEN verwenden die Python-Blöcke einfache Werte: ein Blatt ist die Zeichenkette `"S"` oder `"W"`, ein grauer Knoten das Tupel `("G", ol, or, ur, ul)`.
:::

## [python] Python-Blöcke

:::exercise id=d5-quadtree title="Quadtree erstellen (Aufgabe 7 a, b)" level=2
Ein Bild ist eine Liste gleich langer Zeichenketten aus `S` (schwarz) und `W` (weiß). Schreibe `Quadtree(bild, zeile, spalte, groesse)` für den quadratischen Bereich mit der linken oberen Ecke (`zeile`, `spalte`): Ist er einfarbig, gib die Farbe zurück, sonst das Tupel `("G", ol, or, ur, ul)` mit den vier Teilbäumen in der Reihenfolge **oben links, oben rechts, unten rechts, unten links**. Schreibe außerdem `KnotenZaehlen(q)`.
--- starter
def Quadtree(bild, zeile, spalte, groesse):
    # Gib "S" oder "W" zurück, wenn der Bereich einfarbig ist,
    # sonst ("G", oben_links, oben_rechts, unten_rechts, unten_links).
    pass


def KnotenZaehlen(q):
    pass


einstieg = ["SSSSSSSW",
            "SSSSSSWW",
            "SSSSWWWW",
            "SSSSWWWW",
            "WWSSWWWW",
            "WWWSWWWW",
            "WWWWWWWW",
            "WWWWWWWW"]
q = Quadtree(einstieg, 0, 0, 8)
print(q)
print("Knoten:", KnotenZaehlen(q))
--- solution
def Quadtree(bild, zeile, spalte, groesse):
    farben = set()
    for i in range(zeile, zeile + groesse):
        for j in range(spalte, spalte + groesse):
            farben.add(bild[i][j])
    if len(farben) == 1:
        return bild[zeile][spalte]
    h = groesse // 2
    return ("G",
            Quadtree(bild, zeile, spalte, h),
            Quadtree(bild, zeile, spalte + h, h),
            Quadtree(bild, zeile + h, spalte + h, h),
            Quadtree(bild, zeile + h, spalte, h))


def KnotenZaehlen(q):
    if isinstance(q, str):
        return 1
    return 1 + KnotenZaehlen(q[1]) + KnotenZaehlen(q[2]) + KnotenZaehlen(q[3]) + KnotenZaehlen(q[4])


einstieg = ["SSSSSSSW",
            "SSSSSSWW",
            "SSSSWWWW",
            "SSSSWWWW",
            "WWSSWWWW",
            "WWWSWWWW",
            "WWWWWWWW",
            "WWWWWWWW"]
q = Quadtree(einstieg, 0, 0, 8)
print(q)
print("Knoten:", KnotenZaehlen(q))
--- tests
import random

def tx(q):
    return q if isinstance(q, str) else "G(" + ",".join(tx(k) for k in q[1:]) + ")"

def ref(b, z, s, g):
    v = {b[i][j] for i in range(z, z + g) for j in range(s, s + g)}
    if len(v) == 1:
        return v.pop()
    h = g // 2
    return ("G", ref(b, z, s, h), ref(b, z, s + h, h), ref(b, z + h, s + h, h), ref(b, z + h, s, h))

EIN = ["SSSSSSSW", "SSSSSSWW", "SSSSWWWW", "SSSSWWWW", "WWSSWWWW", "WWWSWWWW", "WWWWWWWW", "WWWWWWWW"]
A7 = ["WWSSSSWW", "WWSSSSWW", "WSSSWWWW", "WSSSWWWW", "WWSSSSSS", "WWWSSSSS", "WWWWSSSS", "WWWWSSSS"]
SCHACH = ["SWSWSWSW", "WSWSWSWS"] * 4

def zufall(n):
    return ["".join(random.choice("SW") if random.random() < 0.3 else "S" for _ in range(n)) for _ in range(n)]

@test("Einstieg (mebis): richtiger Baum mit 21 Knoten")
def _():
    q = Quadtree(EIN, 0, 0, 8)
    eq(tx(q), "G(S,G(S,G(S,W,W,W),W,W),W,G(W,G(S,S,S,W),W,W))", "Baum in Klammerschreibweise")
    eq(KnotenZaehlen(q), 21, "Knoten")

@test("Aufgabe 7 (mebis): 25 Knoten")
def _():
    q = Quadtree(A7, 0, 0, 8)
    eq(tx(q), "G(G(W,S,S,G(W,S,S,W)),G(S,W,W,W),S,G(W,G(S,S,S,W),W,W))", "Baum")
    eq(KnotenZaehlen(q), 25, "Knoten")

@test("Einfarbig: ein einziges Blatt")
def _():
    eq(Quadtree(["SSSS"] * 4, 0, 0, 4), "S", "ganz schwarz")
    eq(KnotenZaehlen("W"), 1, "ein Blatt")

@test("Schachbrett: 85 Knoten, und Teilbereiche")
def _():
    eq(KnotenZaehlen(Quadtree(SCHACH, 0, 0, 8)), 85, "Schachbrett 8×8")
    eq(tx(Quadtree(EIN, 0, 4, 4)), "G(S,G(S,W,W,W),W,W)", "nur der Quadrant oben rechts")

@test("30 Zufallsbilder (8×8 und 16×16)")
def _():
    for _ in range(30):
        n = random.choice([8, 16])
        b = zufall(n)
        eq(tx(Quadtree(b, 0, 0, n)), tx(ref(b, 0, 0, n)), "Baum eines Zufallsbilds")
--- hint
Sammle alle Farben des Bereichs in einer Menge: `farben.add(bild[i][j])`. Hat die Menge nur ein Element, ist der Bereich einfarbig.
--- hint
Die vier Teilbereiche haben die halbe Größe `h = groesse // 2` und beginnen bei (zeile, spalte), (zeile, spalte + h), (zeile + h, spalte + h) und (zeile + h, spalte).
--- explain
Die Rekursion endet an einfarbigen Bereichen, spätestens bei einem einzelnen Pixel. Ein grauer Knoten entsteht nur, wenn der Bereich gemischt ist; dann wird jeder Viertelbereich genauso behandelt. Das ist derselbe Algorithmus, den du in Aufgabe 7 b in Worten beschreiben sollst.
:::


:::exercise id=d5-dekomp title="Quadtree dekomprimieren (Aufgabe 7 f)" level=2
`Quadtree` ist fertig. Schreibe `Dekomprimieren(q, bild, zeile, spalte, groesse)`, das die Farben des Quadtrees `q` in den Bereich einer zweidimensionalen Liste `bild` schreibt. Ein Blatt füllt seinen ganzen Bereich, ein grauer Knoten gibt die vier Viertel an seine Nachfolger weiter.
--- starter
def Quadtree(bild, zeile, spalte, groesse):
    farben = set()
    for i in range(zeile, zeile + groesse):
        for j in range(spalte, spalte + groesse):
            farben.add(bild[i][j])
    if len(farben) == 1:
        return bild[zeile][spalte]
    h = groesse // 2
    return ("G",
            Quadtree(bild, zeile, spalte, h),
            Quadtree(bild, zeile, spalte + h, h),
            Quadtree(bild, zeile + h, spalte + h, h),
            Quadtree(bild, zeile + h, spalte, h))


def KnotenZaehlen(q):
    if isinstance(q, str):
        return 1
    return 1 + KnotenZaehlen(q[1]) + KnotenZaehlen(q[2]) + KnotenZaehlen(q[3]) + KnotenZaehlen(q[4])


def Dekomprimieren(q, bild, zeile, spalte, groesse):
    # Schreibe die Farben des Quadtrees q in den Bereich
    # bild[zeile .. zeile+groesse-1][spalte .. spalte+groesse-1].
    pass


q = ("G", "S", ("G", "S", ("G", "S", "W", "W", "W"), "W", "W"), "W", ("G", "W", ("G", "S", "S", "S", "W"), "W", "W"))
bild = [["?"] * 8 for _ in range(8)]
Dekomprimieren(q, bild, 0, 0, 8)
for zeile in bild:
    print("".join(zeile))
--- solution
def Quadtree(bild, zeile, spalte, groesse):
    farben = set()
    for i in range(zeile, zeile + groesse):
        for j in range(spalte, spalte + groesse):
            farben.add(bild[i][j])
    if len(farben) == 1:
        return bild[zeile][spalte]
    h = groesse // 2
    return ("G",
            Quadtree(bild, zeile, spalte, h),
            Quadtree(bild, zeile, spalte + h, h),
            Quadtree(bild, zeile + h, spalte + h, h),
            Quadtree(bild, zeile + h, spalte, h))


def KnotenZaehlen(q):
    if isinstance(q, str):
        return 1
    return 1 + KnotenZaehlen(q[1]) + KnotenZaehlen(q[2]) + KnotenZaehlen(q[3]) + KnotenZaehlen(q[4])


def Dekomprimieren(q, bild, zeile, spalte, groesse):
    if q == "S" or q == "W":
        for i in range(zeile, zeile + groesse):
            for j in range(spalte, spalte + groesse):
                bild[i][j] = q
        return
    h = groesse // 2
    Dekomprimieren(q[1], bild, zeile, spalte, h)
    Dekomprimieren(q[2], bild, zeile, spalte + h, h)
    Dekomprimieren(q[3], bild, zeile + h, spalte + h, h)
    Dekomprimieren(q[4], bild, zeile + h, spalte, h)


q = ("G", "S", ("G", "S", ("G", "S", "W", "W", "W"), "W", "W"), "W", ("G", "W", ("G", "S", "S", "S", "W"), "W", "W"))
bild = [["?"] * 8 for _ in range(8)]
Dekomprimieren(q, bild, 0, 0, 8)
for zeile in bild:
    print("".join(zeile))
--- tests
import random

def tx(q):
    return q if isinstance(q, str) else "G(" + ",".join(tx(k) for k in q[1:]) + ")"

def ref(b, z, s, g):
    v = {b[i][j] for i in range(z, z + g) for j in range(s, s + g)}
    if len(v) == 1:
        return v.pop()
    h = g // 2
    return ("G", ref(b, z, s, h), ref(b, z, s + h, h), ref(b, z + h, s + h, h), ref(b, z + h, s, h))

EIN = ["SSSSSSSW", "SSSSSSWW", "SSSSWWWW", "SSSSWWWW", "WWSSWWWW", "WWWSWWWW", "WWWWWWWW", "WWWWWWWW"]
A7 = ["WWSSSSWW", "WWSSSSWW", "WSSSWWWW", "WSSSWWWW", "WWSSSSSS", "WWWSSSSS", "WWWWSSSS", "WWWWSSSS"]
SCHACH = ["SWSWSWSW", "WSWSWSWS"] * 4

def zufall(n):
    return ["".join(random.choice("SW") if random.random() < 0.3 else "S" for _ in range(n)) for _ in range(n)]

def leer(n):
    return [["?"] * n for _ in range(n)]

@test("Der Quadtree aus dem Einstieg ergibt wieder das Bild")
def _():
    b = leer(8)
    Dekomprimieren(Quadtree(EIN, 0, 0, 8), b, 0, 0, 8)
    eq(["".join(r) for r in b], EIN, "dekomprimiertes Bild")

@test("Ein einzelnes Blatt füllt alles")
def _():
    b = leer(4)
    Dekomprimieren("W", b, 0, 0, 4)
    eq(["".join(r) for r in b], ["WWWW"] * 4, "Bild")

@test("Rundreise für Aufgabe 7, Schachbrett und 30 Zufallsbilder")
def _():
    for bild in [A7, SCHACH] + [zufall(random.choice([8, 16])) for _ in range(30)]:
        n = len(bild)
        b = leer(n)
        Dekomprimieren(ref(bild, 0, 0, n), b, 0, 0, n)
        eq(["".join(r) for r in b], bild, "dekomprimiertes Bild")
--- hint
Blatt (`q` ist `"S"` oder `"W"`): zwei verschachtelte Schleifen setzen `bild[i][j] = q`.
--- hint
Grauer Knoten: viermal `Dekomprimieren(q[k], bild, …, h)` mit denselben vier Ecken wie in `Quadtree`.
--- explain
Dekomprimieren ist das Spiegelbild von `Quadtree`: Dort entscheidet das Bild, ob geteilt wird, hier entscheidet der Baum. Weil ein Blatt seinen Bereich vollständig beschreibt, geht keine Information verloren: Das Verfahren ist **verlustfrei**.
:::


Die folgenden Blöcke gehören zur Vertiefung Huffman.

:::exercise id=d5-haeufig title="Häufigkeiten und Speicherbedarf (Huffman)" level=1 extra=1
Schreibe `Haeufigkeiten(text)` (ein dict Zeichen → Anzahl) und `GesamtBits(text, codes)`, das die Länge der kodierten Nachricht berechnet.
--- starter
def Haeufigkeiten(text):
    # dict: Zeichen -> Anzahl
    pass


def GesamtBits(text, codes):
    # codes: dict Zeichen -> Bitfolge als Zeichenkette, z. B. {"e": "000"}
    pass


codes = {"e": "000", "n": "001", " ": "010", "i": "011", "f": "1000", "s": "1001",
         "T": "1010", "r": "1011", "u": "1100", "E": "1101", "d": "1110", "l": "1111"}
text = "Treffen uns in Eisdiele"
print(Haeufigkeiten(text))
print(GesamtBits(text, codes), "Bit statt", 8 * len(text))
--- solution
def Haeufigkeiten(text):
    h = {}
    for zeichen in text:
        if zeichen in h:
            h[zeichen] = h[zeichen] + 1
        else:
            h[zeichen] = 1
    return h


def GesamtBits(text, codes):
    summe = 0
    for zeichen in text:
        summe = summe + len(codes[zeichen])
    return summe


codes = {"e": "000", "n": "001", " ": "010", "i": "011", "f": "1000", "s": "1001",
         "T": "1010", "r": "1011", "u": "1100", "E": "1101", "d": "1110", "l": "1111"}
text = "Treffen uns in Eisdiele"
print(Haeufigkeiten(text))
print(GesamtBits(text, codes), "Bit statt", 8 * len(text))
--- tests
CODES = {"e": "000", "n": "001", " ": "010", "i": "011", "f": "1000", "s": "1001",
         "T": "1010", "r": "1011", "u": "1100", "E": "1101", "d": "1110", "l": "1111"}

@test("Häufigkeiten für „Treffen uns in Eisdiele“")
def _():
    h = Haeufigkeiten("Treffen uns in Eisdiele")
    eq(h, {"T": 1, "r": 1, "e": 4, "f": 2, "n": 3, " ": 3, "u": 1, "s": 2, "i": 3, "E": 1, "d": 1, "l": 1}, "Häufigkeiten")
    eq(Haeufigkeiten(""), {}, "leerer Text")

@test("79 Bit für die Nachricht")
def _():
    eq(GesamtBits("Treffen uns in Eisdiele", CODES), 79, "GesamtBits")
    eq(GesamtBits("", CODES), 0, "leerer Text")
    eq(GesamtBits("ee", CODES), 6, "zweimal e")
--- hint
`if zeichen in h:` erhöhen, sonst mit 1 anlegen.
--- hint
`len(codes[zeichen])` ist die Länge des Codes eines Zeichens.
--- explain
Der Huffman-Code ordnet häufigen Zeichen kurze Codes zu. Mit 3 Bit für e, n, i und das Leerzeichen und 4 Bit für den Rest braucht die Nachricht 79 Bit statt 184 Bit mit 8 Bit je Zeichen.
:::


:::exercise id=d5-dekodieren title="Eine Nachricht dekomprimieren (Aufgabe 3 b)" level=2 extra=1
Der Huffman-Baum aus Aufgabe 3 ist als verschachteltes Tupel gegeben: Ein innerer Knoten ist ein Paar `(links, rechts)`, ein Blatt ist ein Zeichen. Schreibe `Dekodieren(baum, bits)`.
--- starter
def Dekodieren(baum, bits):
    # 0 = nach links (Index 0), 1 = nach rechts (Index 1).
    # An einem Blatt (Zeichenkette) das Zeichen anhängen und wieder bei der Wurzel beginnen.
    pass


# Huffman-Baum aus Aufgabe 3: innere Knoten sind Paare (links, rechts), Blätter sind Zeichen
baum = (("S", "A"), (("M", "R"), (("Y", "E"), ("I", " "))))
print(Dekodieren(baum, "1000110111100000011111" + "1000111001101101"))
--- solution
def Dekodieren(baum, bits):
    ergebnis = ""
    k = baum
    for b in bits:
        if b == "0":
            k = k[0]
        else:
            k = k[1]
        if isinstance(k, str):
            ergebnis = ergebnis + k
            k = baum
    return ergebnis


# Huffman-Baum aus Aufgabe 3: innere Knoten sind Paare (links, rechts), Blätter sind Zeichen
baum = (("S", "A"), (("M", "R"), (("Y", "E"), ("I", " "))))
print(Dekodieren(baum, "1000110111100000011111" + "1000111001101101"))
--- tests
# Huffman-Baum aus Aufgabe 3: innere Knoten sind Paare (links, rechts), Blätter sind Zeichen
baum = (("S", "A"), (("M", "R"), (("Y", "E"), ("I", " "))))

@test("Aufgabe 3: der Name")
def _():
    eq(Dekodieren(baum, "10001101111000000111111000111001101101"), "MARISSA MAYER", "dekodiert")

@test("Weitere Nachrichten")
def _():
    eq(Dekodieren(baum, "000110000"), "SAMS", "SAMS")
    eq(Dekodieren(baum, ""), "", "leere Bitfolge")
    eq(Dekodieren(baum, "1101110111011101"), "EEEE", "EEEE")

@test("Unvollständige Bits am Ende werden ignoriert")
def _():
    eq(Dekodieren(baum, "0111"), "A", "01 = A, danach 11 ohne Blatt")
--- hint
Merke dir den aktuellen Knoten `k`, am Anfang die Wurzel. Bei `"0"` gehst du zu `k[0]`, bei `"1"` zu `k[1]`.
--- hint
Ist `k` eine Zeichenkette (`isinstance(k, str)`), bist du an einem Blatt: Zeichen anhängen und `k = baum` setzen.
--- explain
Weil kein Code der Anfang eines anderen ist (präfixfrei), braucht die Bitfolge keine Trennzeichen: Sobald man an einem Blatt ankommt, ist ein Zeichen vollständig.
:::


:::exercise id=d5-codes title="Codes ablesen und kodieren" level=2 extra=1
Schreibe die rekursive Methode `CodesAblesen(knoten, praefix, tabelle)`, die für jedes Blatt seinen Code in das dict `tabelle` einträgt (links 0, rechts 1), und `Kodieren(text, tabelle)`.
--- starter
def CodesAblesen(knoten, praefix, tabelle):
    # rekursiv: an einem Blatt tabelle[zeichen] = praefix eintragen,
    # sonst links mit praefix + "0" und rechts mit praefix + "1" weitermachen
    pass


def Kodieren(text, tabelle):
    pass


# Huffman-Baum aus Aufgabe 3: innere Knoten sind Paare (links, rechts), Blätter sind Zeichen
baum = (("S", "A"), (("M", "R"), (("Y", "E"), ("I", " "))))
tabelle = {}
CodesAblesen(baum, "", tabelle)
print(tabelle)
print(Kodieren("MARISSA MAYER", tabelle))
--- solution
def CodesAblesen(knoten, praefix, tabelle):
    if isinstance(knoten, str):
        tabelle[knoten] = praefix
        return
    CodesAblesen(knoten[0], praefix + "0", tabelle)
    CodesAblesen(knoten[1], praefix + "1", tabelle)


def Kodieren(text, tabelle):
    bits = ""
    for zeichen in text:
        bits = bits + tabelle[zeichen]
    return bits


# Huffman-Baum aus Aufgabe 3: innere Knoten sind Paare (links, rechts), Blätter sind Zeichen
baum = (("S", "A"), (("M", "R"), (("Y", "E"), ("I", " "))))
tabelle = {}
CodesAblesen(baum, "", tabelle)
print(tabelle)
print(Kodieren("MARISSA MAYER", tabelle))
--- tests
# Huffman-Baum aus Aufgabe 3: innere Knoten sind Paare (links, rechts), Blätter sind Zeichen
baum = (("S", "A"), (("M", "R"), (("Y", "E"), ("I", " "))))

@test("Codetabelle zu Aufgabe 3")
def _():
    t = {}
    CodesAblesen(baum, "", t)
    eq(t, {"S": "00", "A": "01", "M": "100", "R": "101", "Y": "1100", "E": "1101", "I": "1110", " ": "1111"}, "Tabelle")

@test("Kodieren")
def _():
    t = {}
    CodesAblesen(baum, "", t)
    eq(Kodieren("MARISSA MAYER", t), "10001101111000000111111000111001101101", "MARISSA MAYER")
    eq(Kodieren("", t), "", "leerer Text")

@test("Präfixfrei: kein Code ist der Anfang eines anderen")
def _():
    t = {}
    CodesAblesen((("a", ("b", "c")), ("d", (("e", "f"), "g"))), "", t)
    for x in t.values():
        for y in t.values():
            ok(x == y or not y.startswith(x), "%s ist Anfang von %s" % (x, y))
    eq(t["f"], "1101", "Code von f")
--- hint
Blatt: `tabelle[knoten] = praefix`. Innerer Knoten: zweimal `CodesAblesen` mit `praefix + "0"` bzw. `praefix + "1"`.
--- hint
`Kodieren`: die Codes aller Zeichen hintereinanderhängen.
--- explain
Der Code eines Zeichens ist der Weg von der Wurzel zu seinem Blatt. Die Rekursion trägt den bisherigen Weg als Parameter `praefix` mit, so wie `StrukturAusgeben` in D4 die Tiefe mitträgt.
:::


:::exercise id=d5-huffbau title="Für Schnelle: den Huffman-Baum bauen" level=3 extra=1
Schreibe `HuffmanBauen(text)`: Jedes Zeichen ist zuerst ein eigener Baum mit seiner Häufigkeit. Fasse immer die zwei Bäume mit den kleinsten Häufigkeiten zu einem neuen Baum `(kleinerer, größerer)` zusammen, bis nur einer übrig ist. Gib den Baum zurück. (Bei Gleichstand ist jede Wahl richtig; geprüft wird die Gesamtlänge.)
--- starter
def HuffmanBauen(text):
    # Gib den Huffman-Baum zurück: innere Knoten (links, rechts), Blätter Zeichen.
    pass


b = HuffmanBauen("Treffen uns in Eisdiele")
print(b)
--- solution
def HuffmanBauen(text):
    h = {}
    for z in text:
        h[z] = h.get(z, 0) + 1
    wald = [(anzahl, nr, zeichen) for nr, (zeichen, anzahl) in enumerate(h.items())]
    nr = len(wald)
    while len(wald) > 1:
        wald.sort()
        a = wald.pop(0)
        b = wald.pop(0)
        wald.append((a[0] + b[0], nr, (a[2], b[2])))
        nr = nr + 1
    return wald[0][2]


b = HuffmanBauen("Treffen uns in Eisdiele")
print(b)
--- tests
def codes(k, p, t):
    if isinstance(k, str):
        t[k] = p
        return t
    codes(k[0], p + "0", t)
    codes(k[1], p + "1", t)
    return t

def bits(text):
    t = codes(HuffmanBauen(text), "", {})
    return sum(len(t[z]) for z in text), t

@test("„Treffen uns in Eisdiele“: 79 Bit")
def _():
    n, t = bits("Treffen uns in Eisdiele")
    eq(sorted(t), sorted(set("Treffen uns in Eisdiele")), "jedes Zeichen hat einen Code")
    eq(n, 79, "Gesamtlänge")

@test("Weitere Texte: optimale Länge")
def _():
    eq(bits("aaaabbc")[0], 10, "aaaabbc")
    eq(bits("MARISSA MAYER")[0], 38, "MARISSA MAYER")
    eq(bits("ab")[0], 2, "ab")
--- hint
Speichere den Wald als Liste von Tupeln `(anzahl, nummer, baum)`. `sort()` bringt dann die kleinsten Häufigkeiten nach vorne; die laufende `nummer` verhindert, dass Python Bäume vergleichen muss.
--- hint
Zwei Mal `pop(0)`, dann `(a[0] + b[0], nr, (a[2], b[2]))` anhängen.
--- explain
Das gierige Zusammenfassen der beiden seltensten Bäume liefert immer einen optimalen präfixfreien Code. Die konkreten Bitmuster hängen von der Wahl bei Gleichstand ab, die Gesamtlänge nicht (Aufgabe 1 b).
:::


## [exam] Klausurtraining

:::exam title="Quadtree im Einstieg (12_III_5_Einstieg)" points=6 kind=N
Für den 8×8-Ausschnitt aus dem Einstieg (siehe oben) gilt die Teilung in vier Bereiche, nummeriert 1 oben links, 2 oben rechts, 3 unten rechts, 4 unten links.

a) Begründe die Farben der Knoten auf der 4×4-Ebene. (2 P)
b) Gib die Farben auf der 1×1-Ebene an. (1 P)
c) Begründe, dass das Verfahren rekursiv ist. (1 P)
d) Erkläre, warum die Kompression verlustfrei ist, und berechne den Speicherbedarf im Vergleich zur Pixeldarstellung. (2 P)
--- solution
a) Bereich 1 ist ganz schwarz → Blatt schwarz, Bereich 3 ganz weiß → Blatt weiß; die Bereiche 2 und 4 enthalten beide Farben → grau, sie werden weiter geteilt.
b) Unter dem grauen Knoten in Bereich 2: schwarz, weiß, weiß, weiß; unter dem in Bereich 4: schwarz, schwarz, schwarz, weiß.
c) Jeder gemischte Teilbereich wird mit demselben Verfahren weiterbehandelt wie das ganze Bild; Abbruch bei einfarbigen Bereichen (spätestens 1×1).
d) Jedes Pixel gehört zu genau einem Blatt, dessen Farbe gespeichert ist; das Bild lässt sich exakt wiederherstellen. 21 Knoten · 2 Bit = 42 Bit statt 64 Bit.
:::

::::exam title="Quadtree erstellen (Aufgabe 7 a, d)" points=4 kind=N
:::diagram pixels
..SSSS..
..SSSS..
.SSS....
.SSS....
..SSSSSS
...SSSSS
....SSSS
....SSSS
:::
a) Erstelle den Quadtree (Reihenfolge oben links, oben rechts, unten rechts, unten links). (3 P)
b) Begründe, warum das Verhältnis von Pixelanzahl zu Knotenanzahl nicht der Kompressionsfaktor ist. (1 P)
--- solution
a) 25 Knoten:
:::diagram bintree
nary: ja
G(G(W,S,S,G(W,S,S,W)),G(S,W,W,W),S,G(W,G(S,S,S,W),W,W))
:::
b) Ein Pixel braucht 1 Bit, ein Knoten aber 2 Bit (drei Zustände S, W, G). 25 · 2 = 50 Bit gegenüber 64 Bit, das ist weit weniger als der Faktor 64 : 25.
::::

::::exam title="Unvollständiger Quadtree (Aufgabe 7 e, f)" points=3 kind=N
:::diagram bintree
nary: ja
G(S,W,G(S,G(S,S,S,W),W,G(W,S,S,S)),G)
:::
a) Begründe, dass der Quadtree nicht vollständig ist. (1 P)
b) Dekomprimiere ihn so weit wie möglich (8×8). (2 P)
--- solution
a) Der vierte Nachfolger der Wurzel ist grau, hat aber keine Nachfolger. Grau heißt „gemischt“; welche Pixel dort welche Farbe haben, ist nicht gespeichert.
b) Das Viertel unten links bleibt unbekannt:
:::diagram pixels
SSSS....
SSSS....
SSSS....
SSSS....
????SSSS
????SS.S
????.S..
????SS..
:::
::::

::::exam title="Hässliche Pixelgrafik" points=4 kind=N
:::diagram pixels
SS......
SSS.....
.SSS....
..SS..SS
....SSSS
....SSSS
SS..SS..
SS......
:::
a) Zeichne den Quadtree. (2 P)
b) Berechne den Speicherbedarf bei 2 Bit pro Knoten und vergleiche mit 1 Bit pro Pixel. (1 P)
c) Begründe, warum sich die Kompression hier nicht lohnt. (1 P)
--- solution
a) 37 Knoten:
:::diagram bintree
nary: ja
G(G(S,G(W,W,W,S),S,G(W,S,W,W)),G(W,W,G(W,W,S,S),W),G(S,S,W,G(S,S,W,W)),G(W,W,W,S))
:::
b) 37 · 2 = 74 Bit, die Pixel einzeln nur 64 Bit.
c) Die schwarzen Flächen sind klein und liegen nicht passend zu den Vierteln; fast jeder größere Bereich ist gemischt und muss bis zur 2×2- oder 1×1-Ebene geteilt werden.
::::

::::exam title="Rahmen mit Loch" points=3 kind=N
:::diagram pixels
SSSSSSSS
SSSSSSSS
SS....SS
SS.S..SS
SS....SS
SS....SS
SSSSSSSS
SSSSSSSS
:::
Zeichne den Quadtree und gib den Speicherbedarf an.
--- solution
25 Knoten, 50 Bit statt 64 Bit:
:::diagram bintree
nary: ja
G(G(S,S,G(W,W,S,W),S),G(S,S,S,W),G(W,S,S,S),G(S,W,S,S))
:::
::::

:::exam title="Prinzip erklären (Aufgabe 7 b, c)" points=3 kind=N
Erkläre, wie ein Quadtree eine Schwarz-Weiß-Grafik speichert, und nenne je ein Beispiel für eine Grafik, für die das Verfahren gut bzw. schlecht geeignet ist.
--- solution
Ist ein Bereich einfarbig, wird er als Blatt in seiner Farbe gespeichert; sonst als grauer Knoten, dessen Bereich in vier gleich große Viertel geteilt wird, die rekursiv genauso behandelt werden (2 P). Gut: große einfarbige Flächen (Grundriss, Landkarte, Logo, Spielfeld); schlecht: feine Muster, Schachbrett, Rauschen (1 P).
:::

:::exam title="Quadtree-Algorithmus in Pseudocode (Aufgabe 7 b)" points=4 kind=S
Gib den Algorithmus zum Erstellen eines Quadtrees für einen quadratischen Bildbereich in Pseudocode an. Verwende eine Methode, die für einen Bereich prüft, ob er nur eine Farbe enthält.
--- solution
```pseudo
methode KNOTEN QuadtreeErstellen(bereich)
  falls bereich.IstEinfarbig() dann
    return neu BLATT(bereich.FarbeGeben())
  endefalls
  k = neu GRAUERKNOTEN()
  für jeden teil in [oben links, oben rechts, unten rechts, unten links] von bereich
    k.NachfolgerHinzufügen(QuadtreeErstellen(teil))
  endefür
  return k
endemethode
```
Bewertung: Abbruch bei einfarbigem Bereich mit Blatt (1 P), grauer Knoten (1 P), Teilung in vier Viertel in fester Reihenfolge (1 P), rekursiver Aufruf und Anhängen (1 P).
:::

:::exam title="Quadtree auswerten" points=4 kind=S
Ein Quadtree ist als Kompositum umgesetzt: Die abstrakte Klasse QUADKNOTEN hat die Unterklassen BLATT (Attribut `farbe`) und GRAUERKNOTEN (Feld `nachfolger` mit vier QUADKNOTEN). Gib in Pseudocode die Methode `SchwarzePixelZählen(größe)` für beide Unterklassen an; `größe` ist die Seitenlänge des Bereichs, den der Knoten beschreibt. Gib den Aufruf für ein 8×8-Bild an.
--- solution
```pseudo
// BLATT
methode GANZZAHL SchwarzePixelZählen(größe)
  falls farbe == schwarz dann
    return größe · größe
  endefalls
  return 0
endemethode

// GRAUERKNOTEN
methode GANZZAHL SchwarzePixelZählen(größe)
  summe = 0
  für jeden k in nachfolger
    summe = summe + k.SchwarzePixelZählen(größe / 2)
  endefür
  return summe
endemethode
```
Aufruf: `wurzel.SchwarzePixelZählen(8)`. Für den Einstieg ergibt das 24. Bewertung: Blatt (1 P), Summe über vier Nachfolger (1 P), halbe Größe (1 P), Aufruf (1 P).
:::

::::exam title="Drei Farben" points=3 kind=N extra=1
:::diagram pixels
RRRRBB..
RRRRBB..
RRRR....
RRRR..B.
BBBBRRRR
BBBBRRRR
BB..RRRR
BB..RRRR
:::
Zeichne den Quadtree (R = rot, B = blau, W = weiß) und vergleiche den Speicherbedarf mit der Pixeldarstellung.
--- solution
`G(R,G(B,W,G(W,W,W,B),W),R,G(B,B,W,B))`, 17 Knoten. Vier Zustände (R, B, W, grau) → 2 Bit pro Knoten: 34 Bit. Pixel einzeln: drei Farben brauchen 2 Bit pro Pixel → 128 Bit.
::::

:::exam title="Huffman-Varianten (Aufgabe 1)" points=5 kind=N extra=1
Für die Nachricht „Treffen uns in Eisdiele“:

a) Gib die Häufigkeiten der Zeichen an. (1 P)
b) Begründe, warum zwei verschiedene Huffman-Bäume (anders angeordnete Blätter) verschiedene Codes, aber dieselben Codelängen liefern. (2 P)
c) Berechne den mittleren Speicherbedarf pro Zeichen und nenne einen Nachteil der Huffman-Codierung. (2 P)
--- solution
a) e 4; n, i, Leerzeichen je 3; f, s je 2; T, r, u, E, d, l je 1 (23 Zeichen).
b) Die Codelänge ist die Tiefe des Blatts. Sie hängt nur davon ab, wann ein Baum beim Zusammenfassen gewählt wird, also von den Häufigkeiten; die Anordnung der Blätter vertauscht nur 0 und 1 an den Kanten.
c) 4 · 3 + 3 · 3 · 3 Bit (3-Bit-Codes) + 2 · 2 · 4 + 6 · 4 Bit (4-Bit-Codes) = 79 Bit, 79 / 23 ≈ 3,43 Bit je Zeichen. Nachteil: Der Baum muss mitgespeichert werden; bei kurzen Texten lohnt es sich kaum; ein falsches Bit verfälscht den Rest.
:::

::::exam title="Nachricht dekomprimieren (Aufgabe 3)" points=4 kind=N extra=1
:::diagram bintree
labels: 0|1
13(5("S|2","A|3"),"?"(4("M|2","R|2"),4("?"("Y|1","E|1"),2("I|1","␣|1"))))
:::
a) Nenne die beiden fehlenden Häufigkeiten. (1 P)
b) Dekodiere `10001101111000000111111000111001101101`. (3 P)
--- solution
a) 8 und 2.
b) 100 M · 01 A · 101 R · 1110 I · 00 S · 00 S · 01 A · 1111 ␣ · 100 M · 01 A · 1100 Y · 1101 E · 101 R → **MARISSA MAYER**.
::::

:::exam title="Dekodieren in Pseudocode" points=4 kind=S extra=1
Beschreibe in Pseudocode, wie eine Bitfolge mit einem Huffman-Baum dekodiert wird, und begründe, warum keine Trennzeichen zwischen den Codes nötig sind.
--- solution
```pseudo
methode ZEICHENKETTE Dekodieren(bits)
  ergebnis = ""
  k = wurzel
  für jedes b in bits
    falls b == 0 dann
      k = k.linkerNf
    sonst
      k = k.rechterNf
    endefalls
    falls k ist ein Blatt dann
      ergebnis = ergebnis + k.zeichen
      k = wurzel
    endefalls
  endefür
  return ergebnis
endemethode
```
(3 P.) Zeichen stehen nur in Blättern, deshalb ist kein Code Anfang eines anderen (präfixfrei); das Ende eines Codes erkennt man daran, dass man ein Blatt erreicht (1 P).
:::
