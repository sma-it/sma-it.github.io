---
title: Classes, fields en properties
---
<div class="header1" id="top" markdown = "1"># Classes, fields en properties
</div>

<div class="header2" markdown = "1">## 1 Wat is een class?
</div>

Een `class` is een verzameling van gegevens en functies die conceptueel bij mekaar horen. Je gebruikte al classes, zoals `Console` en `String`. De class `String` heeft bijvoorbeeld de property `Length` en de methods (functies) `Contains()`, `IndexOf()` en `Substring()`. Ze hebben allemaal te maken met het concept *tekst*.

Die samenhang houdt een programma overzichtelijk: wat niet duidelijk verwant is, plaatsen we niet in dezelfde class. Een programma dat opgebouwd is uit zulke onderdelen noemen we **objectgeoriënteerd** (OOP).

<div class="header2" markdown = "1">## 2 Een class maken
</div>

Een class kan bijna overal staan, maar het is een goede gewoonte om ze binnen een namespace te zetten:

```csharp
namespace MijnProgramma
{
    public class Speler
    {
        // hier komt de inhoud van je class
    }
}
```

_(De namespace laten we vanaf nu weg om de voorbeelden kort te houden.)_

<div class="note protip">
<p>Je kan meerdere classes in één bestand zetten, maar in een echt programma maak je bijna altijd één bestand per class, met dezelfde naam als de class.</p>
</div>

<div class="header2" markdown = "1">## 3 Fields
</div>

Een **field** is een variabele die in een class staat. Zo onthoudt een object zijn gegevens.

```csharp
public class Speler
{
    public string Naam;          // field
    public int Levens = 100;     // field met een beginwaarde
}
```

<div class="header2" markdown = "1">## 4 Objecten
</div>

Een class is een **blauwdruk**. Om ze te gebruiken maak je een **object** (ook **instance** genoemd) met `new`. Elk object heeft zijn **eigen** gegevens.

```csharp
Speler speler1 = new Speler();
speler1.Naam = "Mila";

Speler speler2 = new Speler();
speler2.Naam = "Tom";

speler1.Levens = 70;

Console.WriteLine(speler1.Levens);   // 70
Console.WriteLine(speler2.Levens);   // 100
```

`Speler` is de class (het type), `speler1` is de naam van het object. Met `objectNaam.naam` spreek je een onderdeel van het object aan.

<div class="header2" markdown = "1">## 5 public en private
</div>

Het woord vooraan is de **access modifier**. Het bepaalt wie iets mag gebruiken.

| Access modifier | Wie mag eraan? |
|-----------------|----------------|
| `public`        | iedereen: de class zelf, `Main` en andere classes |
| `private`       | alleen de class zelf |

Iedereen mag een public field veranderen, ook op een manier die niet klopt:

```csharp
speler1.Levens = -50;   // Een speler met -50 levens?
```

Daarom maken we fields `private`. Dit zorgt ervoor dat een field enkel in de class zelf gewijzigd kan worden en dat we in de class het nodige kunnen voorzien om de wijziging gecontroleerd te doen.

De naam van een private field begint met een underscore en een kleine letter. Zo zie je meteen dat het een private field is. Het voorbeeld wordt dan:

```csharp
private int _levens = 100;    // private field
```

<div class="header2" markdown = "1">## 6 Functies in een class
</div>

Een class kan ook **functies** (methods) bevatten. Die voeren acties uit op een object. Een functie van de class kan aan de private fields.
De functie `NeemSchade` is een voorbeeld van hoe je een private field **gecontroleerd** wijzigt: van buiten de class kan je `_levens` niet rechtstreeks aanpassen, alleen via deze functie, en die bewaakt de regels (geen negatieve schade, nooit minder dan 0 levens).

Opmerkingen: 
* Aangezien we de functies nu op objecten zullen toepassen, is het niet meer nodig om het keyword ´static` te gebruiken zoals je dat bij de functies van het Basics deel deed.
* De functies kunnen rechtstreeks de waarde van properties en fields wijzigen. Zoals je hieronder kan zien is er geen return nodig, de wijziging is immers reeds al in de functie gebeurd omdat we deze functie rechtstreeks op het object toepassen.

```csharp
public class Speler
{
    private int _levens = 100;

    public void NeemSchade(int schade)
    {
        if (schade > 0)
        {
            _levens = Math.Max(0, _levens - schade);
        }
    }
}
```

```csharp
Speler speler = new Speler();
speler.NeemSchade(30);                // mag
speler._levens = -50;                 // fout: _levens is private
Console.WriteLine(speler._levens);    // fout: ook lezen mag niet
```

De levens zijn nu beschermd, maar we kunnen ze niet meer **lezen**. Dat lossen we op met een property.

<div class="header2" markdown = "1">## 7 Properties
</div>

Een **property** is een toegangspoort tot een gegeven:

- **get**: wat er gebeurt als je de waarde **leest**;
- **set**: wat er gebeurt als je de waarde **verandert**.

```csharp
public class Speler
{
    // In het private field wordt de waarde bewaard
    private int _levens = 100;       

    // Via de public property kan je eraan. De nodige beveiliging is ingebouwd.
    public int Levens                
    {
        get
        {
            return _levens;
        }
        set
        {
            if (value >= 0)
            {
                _levens = value;
            }
        }
    }
}
```

`value` is de waarde die je aan de property probeert te geven.

```csharp
Speler speler = new Speler();

speler.Levens = 80;                  // set: value is 80
speler.Levens = -50;                 // set: wordt geweigerd
Console.WriteLine(speler.Levens);    // get: toont 80
```

### De korte schrijfwijze

Heb je geen controle nodig, dan schrijf je een property korter. **C# maakt dan zelf een verborgen private field aan.**

```csharp
public string Naam { get; set; }
```

| Je schrijft             | Lezen       | Veranderen |
|-------------------------|-------------|------------|
| `{ get; set; }`         | overal      | overal |
| `{ get; private set; }` | overal      | alleen in de class |
| `{ get; }`              | overal      | alleen bij het aanmaken van het object |

Deze tabel geldt voor een `public` property.

```csharp
public class Speler
{
    public string Naam { get; set; }
    public int Levens { get; private set; } = 100;
    public string Spel { get; } = "Dungeon";
}
```

```csharp
Speler speler = new Speler();

speler.Naam = "Mila";                // mag
Console.WriteLine(speler.Levens);    // mag: toont 100
speler.Levens = 500;                 // fout: set is private
speler.Spel = "Race";                // fout: er is geen set
```

<div class="note protip">
<p>In Visual Studio bestaat er een handige werkwijze om een property in te geven: Typ <code>prop</code> en druk twee keer op <em>tab</em>. Typ het type, druk op <em>tab</em>, typ de naam en druk op <em>enter</em>.</p>
</div>

<div class="header2" markdown = "1">## 8 Berekende properties
</div>

Een **berekende property** bewaart niets. Ze berekent haar waarde telkens opnieuw uit andere gegevens. Wat uit andere gegevens berekend of bepaald kan worden, moeten we immers niet apart bewaren. 

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime BirthDate { get; set; }

    public string FullName => FirstName + " " + LastName;

    public void Print()
    {
        Console.WriteLine("Name: {0}", FullName);
        Console.WriteLine("BirthDate: {0}", BirthDate.ToString("dd/MM/yyyy"));
    }
}
```

```csharp
Person person1 = new Person();
person1.FirstName = "Steve";
person1.LastName = "Jobs";
person1.BirthDate = new DateTime(1955, 2, 24);
person1.Print();
```

Heb je meer dan één regel nodig, dan schrijf je een `get`-blok met `return`:

```csharp
public class Rectangle
{
    public double Width { get; set; }
    public double Height { get; set; }

    public double Area => Width * Height;

    public double Perimeter
    {
        get
        {
            double sum = Width + Height;
            return 2 * sum;
        }
    }
}
```

<div class="note waarschuwing">
<p>In grotere programma's houden we de weergave (bv. <code>Console.WriteLine</code>) best gescheiden van classes zoals <code>Person</code>. Zo kan je dezelfde class ook in een app met vensters of op een website gebruiken. Om de oefeningen eenvoudig te houden, gebruiken we voorlopig toch een <code>Print()</code>-functie.</p>
</div>

<div class="note oefening">
<p>Open het project <a href="https://github.com/sma-it/oefening-classes-1" target="_blank">oefening-classes-1</a> via GitHub en maak oefening 1a en 1b.</p>
</div>

<div class="header2" markdown = "1">## 9 Een groter voorbeeld: class Point
</div>

`Point` is een positie in 2D. Let op de verschillende manieren waarop functies met parameters en resultaten werken. Functies met dezelfde naam maar andere parameters heet **overloading**.

```csharp
public class Point
{
    public float X { get; set; }
    public float Y { get; set; }

    // X en Y op 0 zetten
    public void Zero()
    {
        X = Y = 0f;
    }

    // Set: één waarde, twee waarden of een ander punt
    public void Set(float value)
    {
        X = Y = value;
    }

    public void Set(float x, float y)
    {
        X = x;
        Y = y;
    }

    public void Set(Point other)
    {
        X = other.X;
        Y = other.Y;
    }

    // Add: één waarde, twee waarden of een ander punt
    public void Add(float value)
    {
        X += value;
        Y += value;
    }

    public void Add(float x, float y)
    {
        X += x;
        Y += y;
    }

    public void Add(Point other)
    {
        X += other.X;
        Y += other.Y;
    }

    // Geeft een getal terug, namelijk het gemiddelde van de 2 coördinaten
    public float Average()
    {
        return (X + Y) / 2F;
    }

    // Geeft een nieuw punt terug met omgekeerde coördinaten
    public Point Reversed()
    {
        Point result = new Point();
        result.X = Y;
        result.Y = X;
        return result;
    }
}
```

```csharp
Point point1 = new Point();
Point point2 = new Point();
Point point3 = new Point();

point1.Set(3);                        // (3, 3)
point2.Set(10, 16);                   // (10, 16)
point3.Set(point1);                   // kopie van point1
Point point4 = point2.Reversed();     // (16, 10)
```

<div class="header2" markdown = "1">## 10 Stijlafspraken
</div>

<div class="note protip">
<p>Let op de hoofdletters en op hoe je spaties opvangt.</p>
<ul style="font-size: 11px;color: white" >
<li><strong>Class:</strong> PascalCase en enkelvoud. bv. Person, OnlineBestelling (niet Persons)</li>
<li><strong>Object:</strong> camelCase. bv. person, eersteSpeler, mijnBoek</li>
<li><strong>Private field:</strong> underscore en camelCase. bv. _levens, _aantalPunten</li>
<li><strong>Public field:</strong> PascalCase. bv. Levens (gebruik liever een property)</li>
<li><strong>Property:</strong> PascalCase. bv. FirstName</li>
<li><strong>Method (functie):</strong> PascalCase. bv. BepaalPrijs()</li>
<li><strong>Lokale variabele en parameter:</strong> camelCase. bv. prijsZonderBtw</li>
</ul>
</div>

<div class="header2" markdown = "1">## 11 Wat gebruik je wanneer?
</div>

| Je wil...                                   | Gebruik |
|---------------------------------------------|---------|
| een gegeven dat alleen de class gebruikt    | een private field |
| een gegeven dat je van buitenaf kan lezen   | een property |
| een eenvoudige waarde uit andere gegevens   | een berekende property |
| iets **doen** (een actie)                   | een functie |


Kies ook een functie als een berekening iets aanpast, veel werk doet (bijvoorbeeld een array maken) of andere functies van de class nodig heeft.

<div class="note oefening">
<p>Maak volgende oefening die je op Smartschool vindt: Oefeningen classes, fields en properties</p>
</div>

<div class="toTop"><a href="#top">Omhoog</a></div>