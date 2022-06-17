## Hoe zetten ze bij Triple een project op?

Chanel Mepschen is een frontend developer bij het digitale bedrijf Triple. Chanel kwam tijdens de weekly nerd wat vertellen over Triple. Ze vertelde hoe zij daar te werk gaan en ze vertelde ook wat over de werksfeer. Het is bij Triple volgens Chanel altijd erg gezellig op kantoor en hangt er niet altijd alleen maar een formele sfeer. Er worden soms zelfs games gespeeld op kantoor met andere collega's.

<img src="https://avatars.githubusercontent.com/u/8983611?v=4" width="350">

### Het begin van een project

Chanel vertelt dat ze beginnen met de basics, hieronder vallen GIT en NPM, dit geldt voor ieder project. NPM is er voor het installeren van packages en worden op deze manier geïnstalleerd: ```npm install <name-package>```. GIT is er voor het pushen van de code die je hebt geschreven naar Github. Github gebruiken ze daar namelijk voor de projecten en dit is handig omdat je hier verschillende branches kan aanmaken en omdat de versie geschiedenis wordt bijgehouden. Zo kan je altijd terugvallen op een oude versie wanneer er iets stuk is gegaan. 

### De setup
* REACT/NEXT.js
 
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/47/React.svg/1200px-React.svg.png" width="100">   <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/8e/Nextjs-logo.svg/1200px-Nextjs-logo.svg.png" width="100">

  Bij Triple maken ze gebruik van REACT en NEXT.js. Dit zijn frameworks waarmee applicaties/websites gebouwd kunnen worden. 
* TypeScript

  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Typescript_logo_2020.svg/640px-Typescript_logo_2020.svg.png" width="100"> 

  Ze maken ook gebruik van TypeScript, omdat je hiermee snel errors afvangt (meer hierover in [dit artikel](https://github.com/lottekoblens/weekly-nerd-2122/wiki/TypeScript)).
* ESLint en Prettier

  <img src="https://d33wubrfki0l68.cloudfront.net/204482ca413433c80cd14fe369e2181dd97a2a40/092e2/assets/img/logo.svg" width="100"><img src="https://prettier.io/icon.png" width="100"> 

  Om ervoor te zorgen dat het formatting e.d. bij iedereen binnen Triple gelijk is, maken ze gebruik van ESLint en Prettier. Hiermee kan je namelijk zelf instellen hoe je code eruit moet zien, of er bijvoorbeeld wel of geen ; worden neergezet en of er voor spacing gebruik wordt gemaakt van spaces of tabs. ESLint en Prettier passen de code dan helemaal aan naar hoe dat is ingesteld.
* Sass

  <img src="https://sass-lang.com/assets/img/logos/logo-b6e1ef6e.svg" width="100">

  Sass gebruiken ze bij Triple om de styling mee te schrijven. In Sass kan je namelijk dingen gebruiken die in CSS niet bestaan, zoals variabelen, geneste regels, mixins, imports, overerving, ingebouwde functies en nog meer. Met Sass maak je het dus makkelijk om de code voor de styling te schrijven.
* Webpack/Vite

  <img src="https://webpack.js.org/site-logo.1fcab817090e78435061.svg" width="100"><img src="https://vitejs.dev/logo.svg" width="100">

  Aan het eind van een project maken ze nog gebruik van Webpack of Vite. Hiermee zorg je er namelijk voor dat je de grootte van je code verkleint. Dit zorgt er dan weer voor dat de website sneller wordt en daarbij dus dat de performance beter wordt.
* Babel 
  
  <img src="https://d33wubrfki0l68.cloudfront.net/7a197cfe44548cc1a3f581152af70a3051e11671/78df8/img/babel.svg" width="100">

  Verder gebruiken ze nog Babel om ervoor te zorgen dat browsers die geen ES6 ondersteunen wel jouw code kunnen lezen. De code wordt namelijk omgezet naar een versie die oudere browsers ook nog kunnen lezen.

### Omgevingen

Omdat aanpassingen niet direct live mogen komen te staan, maar ze eerst nog getest moeten worden en moeten worden goedgekeurd door de klant is het van belang om meerdere omgevingen te hebben. Daarom hebben ze bij Triple meerdere omgevingen. Aanpassingen komen bijvoorbeeld op de DEV omgeving en zijn de bekijken door collega's en door de klant via bijvoorbeeld dev.<naam-project>. Dit is dan een omgeving die je alleen via die link kan bekijken en die niet echt live staat. Pas wanneer alle aanpassingen zijn getest en gecontroleerd worden deze naar de live omgeving gezet.

### Hoe zou ik zelf een project opzetten? 

Ik zou over het algemeen een redelijk vergelijkbare opzet gebruiken. Maar bij Triple gebruiken ze ook tools e.d. waar ik zelf nog geen ervaring heb, dus daar kan ik nog niet over zeggen of ik dat prettig vind om te gebruiken of niet.
Ik zou zelf ook Github gebruiken om mijn project op te zetten en daarbij is het handig om in branches te werken (dit doe ik zelf nu nog te weinig). Daarbij vind ik het gebruik van React ook fijn, omdat de opzet van je project daarmee makkelijk kan worden gedaan en je componenten makkelijk kan hergebruiken. TypeScript heb ik bij een Weekly Mingle mee kennis gemaakt en het lijkt mij een hele goede toevoeging aan mijn projecten, aangezien je er al veel eerder errors mee kunt afvangen. Dit is dan iets wat ik in de toekomst zeker wil gaan gebruiken. 

Verder maak ik nu al gebruik van Prettier in mijn projecten.
Sass, Webpack en Babel heb ik nog helemaal geen ervaring mee en dit lijken mij zeker handige dingen om toe te voegen aan projecten, maar omdat ik hier nog geen ervaring mee heb zou ik daar eerst eens mee moeten gaan oefenen om te kijken of dat voor mij ook goed werkt. Maar ik denk dat ik Babel zeker wel ga toevoegen aan mijn projecten, omdat dit ervoor zorgt dat alle browsers je JavaScript code kunnen lezen. 

Al met al heb ik tijdens deze weekly nerd kennis gemaakt met nieuwe tools. Deze tools wil ik zelf zeker gaan uittesten, omdat ik denk dat dit goede toevoegingen zullen zijn voor mijn projecten in de toekomst.

### Bronnen: 
* Mepschen, C. (z.d.). ChanelZM - Overview. GitHub. Geraadpleegd op 10 juni 2022, van https://github.com/ChanelZM
* W3schools. (z.d.). Sass Introduction. Geraadpleegd op 10 juni 2022, van https://www.w3schools.com/sass/sass_intro.php
* Babel. (z.d.). Babel · The compiler for next generation JavaScript. Geraadpleegd op 10 juni 2022, van https://babeljs.io/
* Webpack. (z.d.). Getting Started. Geraadpleegd op 10 juni 2022, van https://webpack.js.org/guides/getting-started/
* Vite. (z.d.). Vite. Geraadpleegd op 10 juni 2022, van https://vitejs.dev/
* ESLint. (z.d.). ESLint. Geraadpleegd op 10 juni 2022, van https://eslint.org/
* Prettier. (z.d.). Prettier · Opinionated Code Formatter. Geraadpleegd op 10 juni 2022, van https://prettier.io/
* Wikipedia-bijdragers. (2021, 31 december). React. Wikipedia. Geraadpleegd op 10 juni 2022, van https://nl.wikipedia.org/wiki/React
* Wikipedia contributors. (2022, 30 mei). Next.js. Wikipedia. Geraadpleegd op 10 juni 2022, van https://en.wikipedia.org/wiki/Next.js
* Wikipedia-bijdragers. (2022, 13 januari). TypeScript. Wikipedia. Geraadpleegd op 10 juni 2022, van https://nl.wikipedia.org/wiki/TypeScript