---
title: Constructors
---

<div class="header1" id="top" markdown = "1"># Constructors
</div>

<div class="header2" markdown = "1">## Wat is een constructor?
</div>

In het hoofdstuk over classes, in het voorbeeld van de class Point, werd er op de volgende manier een nieuw object van de class Point gemaakt:

```csharp
    Point point1 = new Point();
```

Als we dit even goed analyseren, dan merken we op dat deze instructie eindigt met een functieaanroep, namelijk `Point()`.
Als we de class Point, die in het voorbeeld uitgewerkt is, overlopen vinden we echter nergens een functie met de naam Point. Aangezien Point een naam is die we zelf kozen voor de class, kan deze functie ook geen ingebouwde functie van C# zijn.

Wat is het dan wel? 

De functie `Point()` is de __default constructor__ van de class Point.

Een constructor is een speciale functie die enkel uitgevoerd wordt __op het moment dat je een object van je class maakt__. Deze functie heeft __de naam van de class__ en heeft __geen resultaat__ (dus geen returntype, zelfs geen void). Bovendien is een constructor meestal __public__.

We kunnen twee soorten constructors onderscheiden:

### De default constructor
Wanneer de compiler je code compileert, en je schreef zelf geen constructor, dan voegt de compiler er op de achtergrond zelf een toe. Dit noemen we de _default constructor_. Deze constructor heeft geen argumenten en initialiseert niets, maar is nodig om een object te kunnen maken van een class.

De algemene syntax van een default constructor ziet er als volgt uit:
```csharp
public NameOfClass() {}
```

Toegepast op de class Point wordt dit:
```csharp
public Point() {}
```

Je kan dus een class maken zonder een constructor te voorzien aangezien C# er standaard eentje voorziet. Toch kan een eigen constructor handig zijn. We kunnen deze functie immers gebruiken om een object bij het maken __al te initialiseren__. Om dit te doen schrijf je een non-default constructor. Vanaf nu gebruiken we voor deze non-default constructor gewoon de naam constructor en laten we de non-default weg.

### De (non-default, maar zelfgeschreven) constructor
Indien we bij het maken van een nieuw object van de class Point de properties X en Y reeds willen initialiseren, kunnen we hiervoor een constructor schrijven. Deze constructor plaatsen we in de class Point en ziet er als volgt uit: 

```csharp
class Point
{
    //Properties
    public int X { get; set; }
    public int Y { get; set; }

    
    // De constructor
    public Point(int x, int y) {
        X = x;
        Y = y;
    }

    ....
}
```

Nu kan je op de volgende manier een nieuw object van de class Point maken:

```csharp
Point punt = new Point(10, 20);
```

De property punt.X krijgt hier de waarde 10 en de property punt.Y krijgt de waarde 20.


<div class="header2" markdown = "1">## Combinatie van default constructors en eigen constructor
</div>
Van zodra je een eigen constructor in de class plaatst, zal de default constructor niet meer werken.
Toegepast op het voorbeeld van de class Point kunnen we zeggen dat, van zodra we de constructor toevoegen aan onze class, het niet meer zal lukken om op onderstaande manier een niet-geïnitialiseerd object te maken. Omdat we een constructor met 2 argumenten gemaakt hebben en de default constructor zonder argumenten hierdoor vervalt, is het dus niet meer mogelijk dit niet-geïnitialiseerde object te maken.

```csharp
Point point1 = new Point();
```

Oplossing: Indien het toch nodig zou zijn om een niet-geïnitialiseerd object van de class te maken, voegen we de default constructor als extra constructor aan de class toe.

```csharp
public class Point {
    public int X { get; set; }
    public int Y { get; set; }

    // Default constructor
    public Point() {}

    // Eigen constructor met argumenten
    public Point(int x, int y) {
        X = x;
        Y = y;
    }
}
```

Op die manier kan je beide constructors gebruiken:

```csharp
Point point1 = new Point(); // default constructor
Point point2 = new Point(3, 30); // Eigen constructor
```

<div class="header2" markdown = "1">## Andere vormen van constructors
</div>

### Een constructor met slechts 1 argument

De onderstaande constructor maakt een nieuw object van de class Point, hierbij wordt X geïnitialiseerd op het argument, Y krijgt steeds de waarde 0.

```csharp
public Point(int x) {
        X = x;
        Y = 0;
    }
```

### Een constructor met default argumenten

De onderstaande constructor initialiseert X en Y op de argumenten indien er hiervoor waarden meegegeven worden. Indien de waarden niet meegegeven worden, initialiseert de constructor beide properties op 0 aangezien dit meegegeven wordt als __default waarde in de argumentenlijst__.

```csharp
public Point(int x=0, int y=0) {
        X = x;
        Y = y;
    }
```
Met bovenstaande constructor is het mogelijk om objecten op de volgende manier te maken:

```csharp
Point point1 = new Point(); // X en Y krijgen beide de waarde 0
Point point2 = new Point(3, 30); // X krijgt de waarde 3, Y krijgt de waarde 30
Point point3 = new Point(3); // X krijgt de waarde 3, Y krijgt de waarde 0
```

<div class="header2" markdown = "1">## Properties verplicht initialiseren bij het maken van een nieuw object.
</div>
Heeft een class enkel een constructor met parameters, dan moet je bij het maken van een object die waarden meegeven. Op die manier is het verplicht om een object bij het maken reeds te initialiseren.

Voorbeeld:
Hieronder vinden we de class Person. Deze class bevat 2 properties: FirstName en LastName.
Door enkel een eigen (niet-default) constructor met argumenten te voorzien, kan er enkel een nieuw object gemaakt worden als er zowel voor FirstName als voor LastName een waarde opgegeven wordt.

```csharp
public class Person {
    public string FirstName { get; private set;}

    public string LastName { get; private set;}

    public Person(string firstName, string lastName) {
        FirstName = firstName;
        LastName = lastName;
    }
}
```

<div class="note oefening">
    <p>Open het project <a href="https://github.com/sma-it/oefening-constructors-1" target="_blank">oefening-constructors-1</a> en maak de oefeningenreeks.</p>
</div>

<div class="toTop"><a href="#top">Omhoog</a></div>