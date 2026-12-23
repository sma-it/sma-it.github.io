---
title: Properties
---

<div class="header1" id="top" markdown = "1"># Properties
</div>

In het vorige hoofdstuk leerde je al dat *Properties* een belangrijk onderdeel van classes vormen. Kijk nog even naar deze class:

```csharp
public class Person {
    public string FirstName { get; set; }
    public string LastName { get; set; }
    ...
}
```
Van een object van deze class kunnen we de FirstName en de LastName in stringformaat bijhouden. We gebruiken properties dus een beetje zoals variabelen. 
Als we het voorbeeld van hierboven bekijken zien we echter een aantal verschillen met de variabelen die we tot nu toe gebruikten:

- Er staat een extra woord vooraan, namelijk `public`. Dit wordt in dit hoofdstuk besproken in het puntje Access modifiers.
- Achteraan is er een stukje tussen accolades bijgekomen. Dit wordt besproken in dit hoofdstuk bij het puntje Getters en Setters.

<div class="header2" markdown = "1">## Access modifiers
</div>

Een access modifier geeft aan in welke mate een property toegankelijk is. De access modifier is het eerste woord dat je bij de declaratie van de property vindt. 

Voorbeeld: In onderstaande lijn code is `public` de access modifier.

```csharp
public string FirstName { get; set; }
```

Een volledige lijst van deze access modifiers vind je onder volgende [link](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)

Twee modifiers die veel gebruikt worden zijn `public` en `private`.

- `public`: een property die `public` als modifier meekreeg is van overal toegankelijk. Deze property is als volgt toegankelijk: 
    - De property kan rechtstreeks uitgelezen worden of rechtstreeks een waarde krijgen in de class zelf.
    - Van buitenaf (bv. in Main of vanuit een andere class) wordt de toegankelijkheid (ReadWrite, ReadOnly) bepaald door de access modifiers bij `get`en `set`. (zie verder)
- `private`: een property die `private` als modifier meekreeg is enkel toegankelijk vanuit de class waartoe hij behoort. Vanuit Main of vanuit andere classes kan deze property niet rechtstreeks aangesproken worden.

Door gebruik te maken van `public`en `private` kan je dus bepalen waar een property rechtstreeks aangesproken kan worden en waar niet. 

<div class="note waarschuwing">
<p>In de voorbeelden, oefeningen, taken en testen zullen we steeds gebruik maken van de `public` access modifier voor een property. De reden hiervoor is dat C# over een handige manier beschikt om voor een property via de accessors get en set de mogelijke toegang tot deze property in te stellen.
In andere programmeertalen is deze handige manier van werken vaak niet voorzien. In dit geval geeft men de properties vaak `private` als access modifier en bepaalt men de toegang door het al of niet voorzien van functies voor het uitlezen of initialiseren van de property. C# maakt het ons op dit gebied eenvoudiger (zie hieronder 'Toegang van een property instellen via de accessors get en set').</p>
</div>

<div class="header2" markdown = "1">## Toegang van een property instellen via de accessors get en set
</div>

Met een property kan je twee dingen doen:

- **get**: de waarde **lezen**
- **set**: de waarde **veranderen**

```csharp
speler.Levens = 100;                // set
Console.WriteLine(speler.Levens);   // get
```

### Waarom zijn dat twee aparte zaken?

Omdat niet iedereen alles mag veranderen. Kijk naar deze class:

```csharp
public class Speler
{
    public int Levens { get; set; }
}
```

Iedereen mag `Levens` lezen én veranderen. Dan kan dit ook:

```csharp
speler.Levens = -50;   // Dit is niet de bedoeling in een game!
```

### De oplossing: private set

```csharp
public class Speler
{
    public int Levens { get; private set; } = 100; // Merk op: initialisatie op 100

    public void NeemSchade(int schade)
    {
        if (schade > 0)
        {
            Levens = Math.Max(0, Levens - schade);
        }
    }
}
```

Nu mag iedereen `Levens` **lezen**, maar alleen de class `Speler` mag ze **veranderen**.

```csharp
Console.WriteLine(speler.Levens);   // mag
speler.Levens = -50;                // fout: set is private
speler.NeemSchade(30);              // mag
```

Wie de levens wil veranderen, moet dus langs `NeemSchade`. Daar staan de regels.

### Samengevat

| Je schrijft              | Lezen  | Veranderen                             |
|--------------------------|--------|----------------------------------------|
| `{ get; set; }`          | overal | overal                                 |
| `{ get; private set; }`  | overal | alleen in de class                     |
| `{ get; }`               | overal | alleen bij het aanmaken van het object |


<div class="header3" markdown = "1">## Het gebruik van ReadOnly properties
</div>

Soms is het echt niet de bedoeling om een property aan te passen nadat deze bij het maken van het object een waarde gekregen heeft (zie hoofdstuk constructors). Door `set` weg te laten is het niet meer mogelijk om de property aan te passen. Men kan dit bijvoorbeeld doen om fouten te voorkomen.

<div class="header2" markdown = "1">## Het gebruik van ReadOnly berekende properties
</div>

<div class="header3" markdown = "1">## Wat is een berekende property?
</div>

Je kan  _readonly_ berekende properties maken die het gebruik van je class vereenvoudigen. Onderstaande voorbeelden verduidelijken dit.

### Voorbeeld 1: properties combineren
Als voorbeeld nemen we terug even de class Person. Veronderstel dat we heel vaak de volledige naam van een persoon in ons programma nodig hebben. We kunnen dan steeds de twee properties (FirstName en LastName) gaan opvragen en ze tonen met een spatie ertussen. Maar, we kunnen hier ook een handige berekende property voor maken. In het onderstaande voorbeeld zie je de berekende property Name. De berekende property is ReadOnly, want er is enkel een getter voorzien (enkel het keyword `get` staat vermeld bij de berekende property). Maar, er is meer aan de hand. Na het keyword `get` geven we aan wat er moet uitgelezen worden als de berekende property Name opgevraagd wordt. In dit geval zal het opvragen van Name dus de volledige naam als resultaat geven. Handig!

```csharp
public class Person 
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string Name { get => FirstName + " " + LastName; }  // De berekende property combineert 
                                                               // FirstName en LastName en 
                                                               // zet er een spatie tussen.
}
```

### Voorbeeld 2: een berekening
Je kan ook _readonly_ berekende properties maken voor eenvoudige berekeningen. Zo bijvoorbeeld het oppervlak van een rechthoek:

```csharp 
public class Rectangle 
{
    public double Width { get; set; }
    public double Height { get; set; }
    public double Area { get => Width * Height; }
    public double Perimeter
	{
        get 
        { 
            var sum = Width + Height;
            return 2 * sum;
        }
    }
}
```
Het bovenstaande voorbeeld bevat nog een kleine nieuwigheid. Als je get property uit meer dan 1 statement bestaat, dan kan je de eerder gebruikte schrijfwijze met het pijltje niet gebruiken. In zo'n geval werk je je statements uit zoals in een normale functie. En gebruik je return om het resultaat aan te duiden. _(In dit geval hadden we de berekening natuurlijk ook makkelijk in een enkel statement kunnen doen, maar bij wijze van voorbeeld gebruiken we een wat langere schrijfwijze.)_

<div class="note protip">
<p>Een simpele manier om het onderscheid te maken tussen een gewone property en een berekende property is de volgende: Als je een gewone property verwijdert uit de class, dan verlies je data. Als je een berekende property verwijdert uit je class, dan behoud je nog wel alle data.
Kijk maar naar het voorbeeld hierboven. We kunnen de berekende property Name probleemloos verwijderen en de volledige naam van de persoon zit nog steeds in de gewone properties FirstName en LastName. Maar, als we de gewone property FirstName verwijderen, dan kennen we de hele naam van de persoon niet meer. We zijn dus data kwijt. Hetzelfde geldt voor de gewone property LastName.</p>
</div>

<div class="header3" markdown = "1">## Wanneer gebruik je _geen_ berekende property maar een functie?
</div>
Met de bovenstaande informatie zou je heel wat functies kunnen omzetten naar berekende properties. Toch is dat niet de bedoeling. 

### Acties
In het algemeen kan je stellen dat je van acties nooit een berekende property maakt. 

### Complexe berekeningen
Als je een berekening gebruikt in een berekende property, dan hoort dat een eenvoudige berekening te zijn. Maar wanneer is een berekening te complex? Dat is voor interpretatie vatbaar, maar je kan de volgende regels gebruiken:

- Wanneer een berekening andere variabelen in de class gaat __aanpassen__, dan hoort het geen berekende property te zijn.
- Wanneer een berekening __complexe extra variabelen (array, ...)__ moet declareren, dan is ze te complex. Een enkel primitief type, zoals een int of float, dat kan nog. Maar instanties van classes maken, of een nieuwe array declareren, dat hoort niet thuis in een berekende property.
- Wanneer je in je berekening __andere functies__ van je class oproept, dan maak je ook beter een functie.


<div class="note oefening">
<p>Maak de taak over classes en properties die je op Smartschool vindt.</p>
</div>

<div class="toTop"><a href="#top">Omhoog</a></div>