---
title: UML klassendiagrammen
---

<div class="header1" id="top" markdown = "1"># UML klassendiagrammen
</div>

<div class="header2" markdown = "1">## 1. Wat is een klassendiagram?
</div>

**UML** staat voor *Unified Modeling Language*. Het is een standaardmanier om software te tekenen. Een **klassendiagram** toont welke classes er zijn, wat ze bevatten en hoe ze samenhangen.

Je gebruikt het om eerst na te denken en dan pas te programmeren. Een diagram is ook niet gebonden aan C#: programmeurs in andere talen kunnen het ook lezen.

<div class="header2" markdown = "1">## 2. Een class tekenen
</div>

Een class is een rechthoek met drie vakken:

```text
+---------------------------+
|          Speler           |   naam van de class
+---------------------------+
| - _levens : int           |   fields en properties
+---------------------------+
| + NeemSchade(schade : int)|   functies
+---------------------------+
```

<div class="header2" markdown = "1">## 3. public en private
</div>

| Teken | Betekenis |
|-------|-----------|
| `+`   | public    |
| `-`   | private   |

<div class="header2" markdown = "1">## 4. Hoe schrijf je de onderdelen?
</div>

In UML staat eerst de **naam** en dan het **type**, andersom dan in C#.

| C#                                        | UML                                     |
|-------------------------------------------|-----------------------------------------|
| `private int _levens;`                    | `- _levens : int`                       |
| `public string Naam { get; set; }`        | `+ Naam : string`                       |
| `public int Score { get; private set; }`  | `+ Score : int {private set}`      |
| `public string Spel { get; }`             | `+ Spel : string {readOnly}`            |
| `public int Leeftijd => ...;`             | `+ /Leeftijd : int`                     |
| `public void Print()`                     | `+ Print()`                             |
| `public bool IsSterker(Speler ander)`     | `+ IsSterker(ander : Speler) : bool`  |

De schuine streep `/` betekent dat de waarde **berekend** wordt. Een functie met `void` krijgt geen type achteraan.

<div class="note protip">
<p>Voor properties bestaan verschillende schrijfwijzen. In deze cursus gebruiken we die uit de tabel.</p>
</div>

<div class="header2" markdown = "1">## 5. Van diagram naar code
</div>

```text
+--------------------------------+
|              Hond              |
+--------------------------------+
| + Naam : string                |
| + Honger : int {private set}   |
+--------------------------------+
| + Eet()                        |
+--------------------------------+
```

```csharp
public class Hond
{
    public string Naam { get; set; } = "";
    public int Honger { get; private set; } = 5;

    public void Eet()
    {
        Honger = Math.Max(0, Honger - 1);
    }
}
```

Het diagram toont **wat** een class heeft en kan, niet **hoe** een functie werkt.

<div class="header2" markdown = "1">## 6. Relaties tussen classes
</div>

### Een class gebruikt een andere class

Een `Baasje` krijgt een `Hond` als parameter, maar bewaart die niet. Dit tekenen we met een **stippellijn** met een pijl (*afhankelijkheid*).

```text
+---------------------+              +--------+
|       Baasje        |              |  Hond  |
+---------------------+ - - - - - - >+--------+
| + Voeder(hond: Hond)|
+---------------------+
```

### Een class onthoudt een andere class

Bewaart een class een object van een andere class in een field of property, dan teken je een **volle lijn** met een pijl (*associatie*).

```text
+------------------------+            +--------+
|         Baasje         |            |  Hond  |
+------------------------+ ---------->+--------+
| + Huisdier : Hond      |
+------------------------+
```

<div class="header2" markdown = "1">## Oefeningen
</div>

<div class="note oefening">
<p>1. Teken het klassendiagram van je class <code>Dier</code> uit de oefeningen.</p>
<p>2. Teken de classes <code>Telefoon</code> en <code>Powerbank</code> met de juiste relatie.</p>
<p>3. Schrijf de code voor een class <code>Boek</code> met <code>+ Titel : string</code>, <code>+ AantalPaginas : int {private set}</code>, <code>+ HuidigePagina : int {private set}</code>, <code>+ /IsUitgelezen : bool</code> en <code>+ Lees(paginas : int)</code>.</p>
</div>

<div class="toTop"><a href="#top">Omhoog</a></div>