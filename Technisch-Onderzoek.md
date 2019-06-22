## Technisch Onderzoek

---
### Terminal - Shell
Ik heb een Windows, die geen Bash heeft van origine. Daarom heb ik Ubuntu geïnstalleerd waarin ik bash wel kan draaien. Dat was eerst nogal een gedoe. Ik heel erg het gevoel dat ik programma's dubbel aan het installeren was. Uiteindelijk is het mij gelukt en ben ik bij mijn Ubuntu terminal gebleven.

Ik heb de terminal gecustomized om het persoonlijker te maken en om een aantal aliases te maken zodat ik bepaalde commando's sneller kan aanroepen door een korter commando in te typen. Heel handig en dat helpt de workflow binnen de terminal enorm veel sneller waardoor je efficiënter te werkt kunt gaan. Ik liep alleen een lange tijd vast met aliases op een kleine fout van mij. Er stond een spatie tussen de binding name en de assignment operator. Als ik het command intypte ging bash zeuren dat het command niet bestond. Die kleine fout heeft mij 3 uur gekost. Maar goed, daar heb ik ook weer van geleerd en dit specifieke geval gaat mij niet nogmaals overkomen.

![bash alliases](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/nano_bashrc_alliases_.jpg)

#### Customization for fun
Met een image-to-ascii generator (https://www.text-image.com/convert/ascii.html) heb ik van een afbeelding van Neo en Morpheus van de Matrix om laten zetten naar ASCII. Toen heb ik in mijn .bashrc aangegeven dat ik die ASCII elke keer wil printen bij het opstarten van mijn terminal. Super vet! Zie hieronder het resultaat.

![Custom terminal](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Ubuntu_Bash_shell_customization.png)


#### Functional Customization

---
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

---
#### Babel
Omdat niet alle server enviroments ES6 slikken maak ik gebruik van **Babel**. Ik heb **Babel** geïnstalleerd die mijn server-side ES6 omzet naar ES5.

---
## Templating engine
Ik heb gekozen voor **EJS** als view engine. Het leek mij het prettigst werken omdat de syntax erg veel lijkt op gewone HTML. Het implementeren van Javascript is erg makkelijk. Dat doe je bijv. zo: 

```Javascript
<% for(let i = 0; i < data.length; i++) { %>
      <h2>Welcome <%= data[i].name %></h2>
<% } %>
 ```
---

### Linters
Als JS linter heb ik eerst gekozen voor JSHint. Ik wist niet veel af van linters. Daarom ben ik op zoek gegaan naar een vergelijking tussen twee van de meest gebruikte linters. Namelijk JSLint, JSHint en ESLint. Ik heb vernomen dat JSLint erg strikt is en het weinig tot geen configuratie toelaat. JSHint kun je daarentegen wel configureren en heeft basic ES6 support. Daarom ben ik eerst met JSHint verder gegaan. Ik begon mij er alleen steeds meer aan te ergeren. Blijkbaar kun je ook helemaal geen custom rules toevoegen. Voor ES6 moest 

### Github
Ik heb vanaf de start van Project Tech gebruik gemaakt van een Ubuntu terminal die gebruik maakt van de Linux Bash shell. Ik ben hierbij gebleven totdat ik erachter kwam dat ik diezelfde terminal in implementeren in VSCode. Binnen VSCode kon ik alles weer oppakken zoals ik het gewenst was in de Ubuntu terminal, ook al mijn aliases etc.

Ik heb dus alles wat GIT gerelateerd was via de CLI gedaan omdat ik daar graag bekender mee wilde raken.


---
Bron: Slant. (n.d.). jslint vs jshint. Retrieved May 27, 2019, from https://www.slant.co/versus/8626/8627/%7Ejslint_vs_jshint