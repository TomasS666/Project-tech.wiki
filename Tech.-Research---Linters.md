### Linters
Als JS linter heb ik eerst gekozen voor JSHint. Ik wist niet veel af van linters. Daarom ben ik op zoek gegaan naar een vergelijking tussen twee van de meest gebruikte linters. Namelijk JSLint, JSHint en ESLint. 

### JSLint
Ik heb vernomen dat JSLint erg strikt is en het weinig tot geen configuratie toelaat. Ook heb ik veel gelezen dat Douglas Crockford, de maker van JSLint zijn visie op stijl en hoe Javascript geschreven moet worden erg forceert op de gebruikers van JSLint. Je kunt het hier eens of oneens mee zijn, maar dan zou je verwachten dat je bepaalde opties uit zou kunnen schakelen of aan zou kunnen passen. En ik heb vernomen dat dat niet het geval is.

#### Voordelen
* Stelt hoge eisen aan de geschreven code
#### Nadelen
* Weinig tot geen configuratie (Slant, n.d.-b)
* Erg op basis van iemand van iemand zijn mening. Hoogst eigenzinnig. (Slant, n.d.-b)

### JSHint
JSHint kun je daarentegen wel configureren en heeft basic ES6 support. Daarom ben ik eerst met JSHint verder gegaan. Ik begon mij er alleen steeds meer aan te ergeren. Blijkbaar kun je ook helemaal geen custom rules toevoegen. Voor ES6 moest 

#### Voordelen
#### Nadelen

### ESLint
...

#### Voordelen
* Je kunt het zelf uitbreiden.
* Je kunt custom rules schrijven.
* Is flexibel.
#### Nadelen
* Je moet zelf wat moeite doen om een configuratie file te maken.
* Blijkt langzamer te zijn, maar ik ervaar daar geen last van.

#### Met welke linter wil ik nu verder? 
Ik ben verder gaan lezen waarom mensen bepaalde linters wel en niet gebruiken. Er is niet per definitie iets wat beter is, het hangt erg af van jouw persoonlijke stijl, de software, talen en versies daarvan, hoe snel je een linter wilt gaan gebruiken. Misschien is het zelfs zo dat het een conventie of protocol is om een bepaalde linter te gebruiken. Bijvoorbeeld als je ergens gaat werken waar ze consistente code op willen leveren en waar ze standaard alleen maar met bepaalde talen en software werken. Het hangt dus van de volgende factoren af:

* Hoe veel moeite wil ik in de linter stoppen?
* Hoe flexibel wil ik dat de linter kan zijn?
* Biedt de linter de opties die ik nodig heb binnen een project?
* Hoe streng moet de linter kunnen zijn?
* Heb ik custom rules nodig?
* En ga zo maar door.

Na JSLint uit te hebben gesloten omdat ik meer flexibiliteit wil, ben ik gaan kijken naar JSHint en ESLint. Ik kwam er achter dat JS 

### Conclusie


### Bronnen:

1. Slant. (n.d.). jslint vs jshint. Retrieved May 27, 2019, from https://www.slant.co/versus/8626/8627/%7Ejslint_vs_jshint

2. Slant. (n.d.-a). jshint_vs_eslint. Retrieved June 20, 2019, from https://www.slant.co/versus/8627/8628/%7Ejshint_vs_eslint

3. Hartikainen, J. (2015, March 15). A Comparison of JavaScript Linting Tools. Retrieved June 23, 2019, from https://www.sitepoint.com/comparison-javascript-linting-tools/

4. npm Trends. (n.d.). eslint vs jshint vs jslint | npm trends. Retrieved June 23, 2019, from https://www.npmtrends.com/eslint-vs-jshint-vs-jslint

5. Led, S. (2018, September 25). From JSHint to ESLint. Retrieved June 20, 2019, from https://medium.com/@sheldonled/from-jshint-to-eslint-8a0a135fa2bf

6. calebcartwright , -. (2017, February 12). Linters ESLint vs. JSHint vs. Both · Issue #38 · swellaby/generator-swell. Retrieved June 23, 2019, from https://github.com/swellaby/generator-swell/issues/38

7. Netbeans. (n.d.). JSLint - NetBeans Plugin detail. Illustration. Retrieved from http://plugins.netbeans.org/plugin/40893/jslint