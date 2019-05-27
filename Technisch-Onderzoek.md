## Technisch Onderzoek

### Terminal - Shell
Ik heb een Windows, die geen Bash heeft van origine. Daarom heb ik Ubuntu geïnstalleerd waarin ik bash wel kan draaien. Dat was eerst nogal een gedoe. Ik heel erg het gevoel dat ik programma's dubbel aan het installeren was. Uiteindelijk is het mij gelukt en ben ik bij mijn Ubuntu terminal gebleven.

Ik heb de terminal gecustomized om het persoonlijker te maken en om een aantal aliases te maken zodat ik bepaalde commando's sneller kan aanroepen door een korter commando in te typen.

### ES5 of ES6?
Ik heb gekozen om mij te richten op de syntax van ES6 omdat je daar gebruik kunt maken van 'let' & 'const'. Dat zijn variable types die block-scoped zijn. Dat houdt in deze variabelen alleen maar binnen de block-scope leven en daarbuiten niet kunnen worden aangeroepen. Om een klein voorbeeld te geven: 
```Javascript
for(let i = 0; i < 5; i++){
  console.log(i);
} 
console.log(i)
0
1
2
3
4

4 Uncaught ReferenceError: i is not defined
```
de i variable in de for loop leeft alleen maar binnen die for loop en niet meer daarbuiten.
Als je daarom de i probeert te loggen naar console buiten de for loop in dit geval, zal dit resulteren in een reference error. De i variabel is namelijk helemaal niet gedefinieerd in de global scope.

Verder vind ik het gebruik van arrow functions erg prettig in bepaalde gevallen. Het werkt vaak goed als callback function, ik vind de syntax cleaner en zolang je duidelijke namen geeft aan de parameters vind ik het persoonlijk goed leesbaar.

#### Babel
Ik was niet op de hoogte dat Express geen ES6 slikt. Daarom heb ik **Babel** geïnstalleerd die mijn server-side ES6 omzet naar ES5. 

## Templating engine
Ik heb gekozen voor **EJS** als view engine. Het leek mij het prettigst werken omdat de syntax erg veel lijkt op gewone HTML. Het implementeren van Javascript is erg makkelijk. Dat doe je bijv. zo: 

```Javascript
<% for(let i = 0; i < data.length; i++) { %>
      <h2>Welcome <%= data[i].name %></h2>
<% } %>
 ```

### Linters
Als JS linter heb ik gekozen voor JSHint. Ik wist niet veel af van linters. Daarom ben ik op zoek gegaan naar een vergelijking tussen twee van de meest gebruikte linters. Namelijk JSLint & JSHint. Ik heb vernomen dat JSLint erg strikt is en het weinig tot geen configuratie toelaat (Slant, n.d.). JSHint kun je daarentegen wel configureren en heeft basic ES6 support. Daarom ben ik uiteindelijk voor JSHint gegaan en dat bevalt goed.


Bron: Slant. (n.d.). jslint vs jshint. Retrieved May 27, 2019, from https://www.slant.co/versus/8626/8627/%7Ejslint_vs_jshint