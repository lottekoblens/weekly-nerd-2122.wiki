## TypeScript

Met de Weekly Mingle hebben we een kleine workshop gehad over TypeScript bij Label A. De workshop werd gegeven door twee medewerkers van Label A die zelf ook allebei de minor web design en development hebben gevolgd. Tijdens het kennismaken vertelde ze veel over het bedrijf en hoe ze daar te werk gaan. Maar daarna begonnen ze te vertellen over TypeScript. Ze zeiden dat TypeScript eigenlijk wel bij elke digital agency wordt gebruikt en dat het dus goed is dat we daarmee kennis zouden maken. Ik had zelf echt nog nooit met TypeScript gewerkt en wist dus ook niet zo goed wat ik kon verwachten, maar ik heb veel van de mini workshop geleerd.

<img src="https://github.com/lottekoblens/weekly-nerd-2122/blob/master/images/typescript.png" width="650">

## Wat is TypeScript?

TypeScript is een strikte versie van JavaScript. Het voegt typing en objectgeoriënteerd programmeren toe. TypeScript vangt fouten al op in de editor, waardoor deze niet pas tevoorschijn komen wanneer je je website runt en je ze dus eerder kunt afvangen. Met TypeScript beschrijf je de vorm van objecten en functies, zodat hieraan niet de verkeerde vorm kan worden toegevoegd, waardoor er dan dingen fout zouden gaan.

## Hoe werkt TypeScript?

Voordat je TypeScript daadwerkelijk kan gebruiken moet je deze eerst downloaden. Dit doe je door in de terminal het volgende uit te voeren: ```npm install typescript```. TypeScript is wel een taal die niet gelezen kan worden door de browsers. Dit is dan ook de reden dat TypeScript wordt omgezet naar JavaScript voordat het naar de browser wordt gestuurd. Zodat dit dus door elke browser gewoon gelezen kan worden.

In TypeScript vertel je als het ware wat een variabele voor type is. Dat doe je op de volgende manier: 

```ts
  let a: number;

  // string
  let b: string;

  // boolean
  let c: boolean;

  // undefined
  let d: undefined;

  // null
  let e: null;

  // Array of strings
  let f: string[];

  // Object with properties 'id' and 'name' and value of type string
  let g:{
    id: string,
    name: string
  };
```
Door bovenstaande uit te voeren zeg je bijvoorbeeld dat variabele a een nummer moet zijn. Als je dan een string wil toevoegen aan deze variabele dan krijg je dus in je editor al een error. Dit voorkomt dat je bepaalde fouten laat staan in je code en het dus gaat runnen op de website. Hiermee van je al veel fouten af.

Hetzelfde kun je doen voor functies:
```ts
  // Function that returns a string
  let a: () => string;

  // Function that takes a string parameter, and returns a string
  let b: (parameter: string) => string;

  // Function without parameters that returns nothing (void)
  let c: () => void;

  // Function that takes a person parameter (object with id: string and name: string), and returns nothing
  let d: (person:{id:string, name:string}) => void
```
En zo kan je dat ook doen voor objecten. Deze objecten kan je dan steeds hergebruiken en hiermee zorg je dan dat je niet ineens bij een bepaalde value iets geks kan invullen.

```ts
export type Employee = {name: string, age: number, city: string, interests: string[]};

export function exercise0301() {
  const employee:Employee = {
    name: 'Timothy',
    age: 25,
    city: 'Amsterdam',
    interests: ['React', 'Gatsby'],
  };
```

Het nadeel aan TypeScript kan wel zijn dat je langer bezig bent met de code schrijven, omdat je dus eerst moet zeggen wat voor type iets is en je pas daarna de variabele bijvoorbeeld kan gebruiken. 
Maar aan de andere kant kan het je ook veel tijd schelen, omdat je errors dus al vroeg kan afvangen en niet later nog hoeft te gaan debuggen als je in de console pas ziet dat er een error is.  

Wat ook het mooie is van TypeScript is dat je als het ware een soort van componenten maakt die je in de hele applicatie/website kan hergebruiken. Dit zorgt ervoor dat je minder code hoeft te schrijven en dat je dus minder fouten maakt. 

Al met al was deze cursus over TypeScript erg nuttig en ben ik zeker van plan om mij hier meer in te verdiepen in de toekomst.