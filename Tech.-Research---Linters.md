## Linters
_"Linting is the process of running a program that will analyse code for potential errors."_
-(“What is ‘Linting’?,” 2011)
---

Zoals hierboven al beschreven is een linting een proces waarbij een linter programma een code analyseert op mogelijk fouten. Tegenwoordig bieden linters nog veel meer dan alleen dat. Ze helpen ook bij stijlfouten. Met stijlfouten bedoel ik code die slechter leesbaar is door geen gebruik van indentation, maar verder geen effect hebben op de uitkomst van het de code. 

Linters helpen jouw die ene curly bracket te vinden die net op de verkeerde plek staat waardoor je code bijvoorbeeld niet meer werkt. Wij zijn nu nog bezig met relatief kleine projecten waarin het nog vrij overzichtelijk kan zijn. Maar nu al merk ik dat je soms veel te lang bezig bent met het vinden van een rottige afsluiting (of gebrek daarvan) waardoor jouw webapp in een keer niet meer werkt. Linters kunnen jou daarmee op weg helpen.

Als JS linter heb ik eerst gekozen voor JSHint. Ik wist niet veel af van linters. Daarom ben ik op zoek gegaan naar een vergelijking tussen twee van de meest gebruikte linters. Namelijk JSLint, JSHint en ESLint. 

### JSLint
![JSlint](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/1322663515_JSLInt-little1.png)



Ik heb vernomen dat JSLint erg strikt is en het weinig tot geen configuratie toelaat. Ook heb ik veel gelezen dat Douglas Crockford, de maker van JSLint zijn visie op stijl en hoe Javascript geschreven moet worden erg forceert op de gebruikers van JSLint. Je kunt het hier eens of oneens mee zijn, maar dan zou je verwachten dat je bepaalde opties uit zou kunnen schakelen of aan zou kunnen passen. En ik heb vernomen dat dat niet het geval is.

#### Voordelen
* Stelt hoge eisen aan de geschreven code
#### Nadelen
* Weinig tot geen configuratie (Slant, n.d.-b)
* Erg op basis van iemand van iemand zijn mening. Hoogst eigenzinnig. (Slant, n.d.-b)

### JSHint
![jshint](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/jshint-dark%402x-8.png)

JSHint kun je daarentegen wel configureren en heeft basic ES6 support. Daarom ben ik eerst met JSHint verder gegaan. Ik begon mij er alleen steeds meer aan te ergeren. Blijkbaar kun je ook helemaal geen custom rules toevoegen. Voor ES6 moest

![JSHint](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/atom%20jshint.png) 

Op een goed moment heb ik ES6 verder opgepakt en ben ik callback functions gaan vervangen met arrow functions. Op dat moment kun je dus aangeven in je **.jshintrc** dat je aan het coderen / programmeren bent in ECMAScript 6.
Maar wat geeft de linter weer op het moment dat we in de file. **.jshintrc** ES5 aangeven? Hieronder een voorbeeld:

![es5](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/jshintrc-es5.png) 

![es5 err](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/jshint%20using%20es6%20while%20config%20is%20es5.png)

Ik verander in de **.jhintrc** de ES version naar 6 en het resultaat is direct zichtbaar:

![es6](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/jshintrc-es6.png) 

![es6](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/only%20semicolon%20error%20left.png)

#### Voordelen
* Heeft al veel meer configuratie mogelijkheden dan JSLint.
* Snel.
* Op meerdere manieren te configureren.

#### Nadelen
* Geeft niet gelijk aan hoe je rule voor een error kunt configureren.

### ESLint
![ESLINT](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/eslint%402x-8.png)

ESLint is vrijwel de meeste populaire linter momenteel. De populariteit heeft ESLint te danken aan de flexibiliteit, de mogelijkheid om custom rules aan te maken en aan de behulpzaamheid van ESLint. ESLint heeft een eigen set aan rules en als ESLint iets vind wat niet overeen komt met de regels, dan geeft ESLint dat netjes aan waar dat gebeurt maar ook geeft het gelijk de naam van de regel (mocht je die willen configureren). Dat is super makkelijk en fijn.

#### Voordelen
* Je kunt het zelf uitbreiden.
* Je kunt custom rules schrijven.
* Is flexibel.
* Geeft direct aan bij een error wat de rule naam is zodat je die kunt aanpassen als je dat wenst.

![](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/github%20comment%20on%20Eslint.png)
-(calebcartwright , 2017)
#### Nadelen
* Je moet zelf wat moeite doen om een configuratie file te maken.
* Blijkt langzamer te zijn, maar ik ervaar daar geen last van.

#### Met welke linter wil ik nu verder? 
![linter comparison](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Linters/download.png)
-(npm Trends, n.d.)

JSLint viel bij mij snel af omdat ik graag van meer flexibiliteit en vrijheid wil genieten.
Ik ben verder gaan lezen waarom mensen bepaalde linters wel en niet gebruiken. Er is niet per definitie iets wat beter is, het hangt erg af van jouw persoonlijke stijl, de software, talen en versies daarvan, hoe snel je een linter wilt gaan gebruiken. Misschien is het zelfs zo dat het een conventie of protocol is om een bepaalde linter te gebruiken. Bijvoorbeeld als je ergens gaat werken waar ze consistente code op willen leveren en waar ze standaard alleen maar met bepaalde talen en software werken. Het hangt dus van de volgende factoren af:

* Hoe veel moeite wil ik in de linter stoppen?
* Hoe flexibel wil ik dat de linter kan zijn?
* Biedt de linter de opties die ik nodig heb binnen een project?
* Hoe streng moet de linter kunnen zijn?
* Heb ik custom rules nodig?
* En ga zo maar door.

Na JSLint uit te hebben gesloten omdat ik meer flexibiliteit wil, ben ik gaan kijken naar JSHint en ESLint. Ik kwam er achter dat ESLint toch populairder was om boven benoemde redenen. Dus na JSHint kort te hebben gebruikt ben ik verder gegaan met ESLINt. Vooral om de reden dat ESLint gelijk bij een error de naam mee geeft van hoe je de regel kunt configureren.

### Conclusie
De keuze van een linter is afhankelijk van persoonlijke voorkeur of voorkeur van jouw werkgever of projectmanager etc.
Er is dus niet per definitie een betere keuze. Het gaat erom dat je weet wat de sterke en minder sterke kanten zijn van verschillende soorten linters en wat voor functionaliteit jij daarin zoekt. Kijk naar wat het beste aansluit op jouw project. Alleen op die manier haal je het meeste uit jouw linter. Ik ben voor nu gebleven bij ESLint omdat ik de vrijheid en flexibiliteit erg prettig vind.


### Bronnen:

1. Slant. (n.d.). jslint vs jshint. Retrieved May 27, 2019, from https://www.slant.co/versus/8626/8627/%7Ejslint_vs_jshint

2. Slant. (n.d.-a). jshint_vs_eslint. Retrieved June 20, 2019, from https://www.slant.co/versus/8627/8628/%7Ejshint_vs_eslint

3. Hartikainen, J. (2015, March 15). A Comparison of JavaScript Linting Tools. Retrieved June 23, 2019, from https://www.sitepoint.com/comparison-javascript-linting-tools/

4. npm Trends. (n.d.). eslint vs jshint vs jslint | npm trends. Retrieved June 23, 2019, from https://www.npmtrends.com/eslint-vs-jshint-vs-jslint

5. Led, S. (2018, September 25). From JSHint to ESLint. Retrieved June 20, 2019, from https://medium.com/@sheldonled/from-jshint-to-eslint-8a0a135fa2bf

6. calebcartwright , -. (2017, February 12). Linters ESLint vs. JSHint vs. Both · Issue #38 · swellaby/generator-swell. Retrieved June 23, 2019, from https://github.com/swellaby/generator-swell/issues/38

7. Netbeans. (n.d.). JSLint - NetBeans Plugin detail. Illustration. Retrieved from http://plugins.netbeans.org/plugin/40893/jslint

8. What is “Linting”? (2011, December 14). Retrieved June 23, 2019, from https://stackoverflow.com/questions/8503559/what-is-linting

9. Buddy. (2018). New action: ESLint. Illustration. Retrieved from https://buddy.works/blog/introducing-javascript-eslint