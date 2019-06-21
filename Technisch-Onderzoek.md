## Technisch Onderzoek

### Code Editor

Er zijn verschillende code editors waarmee ik heb gewerkt tijdens mijn studie, stage, werk en persoonlijk.
Ooit ben ik begonnen met **Notepad++**. Toen ik aan de slag ging op werk, maakte iedereen gebruik van **Netbeans**. Best een mooi programma maar ik vond het lastig om er helemaal in te komen aan het begin. Ik vind dat het best een grote leercurve had. Tenminste als je het optimaal wilt gebruiken. Ik kon de noodzakelijke dingen in elk geval doen. 


Met inleiding programmeren op school, begon vrijwel iedereen met **Brackets**. Dat voelde wel als een stap terug omdat **Netbeans** veel uitgebreider was. Veel klasgenoten inclusief de docent maakte veel gebruik van de live-preview van **Brackets** die ik ondertussen verafschuwde omdat wijzigingen vaak niet werden opgepakt en omdat je soms problemen kreeg met caching. Toen ik wat directer en efficiënter code wilde uploaden naar een server ben ik aan de slag gegaan met **Atom** omdat een klasgenoot daar gebruik van maakte. **Atom** bevalt mij nog steeds goed. Ik vind het een schone UI hebben en ik kon er precies mee wat ik wilde. Je hebt net zoals bij **Brackets** een marketplace en je kunt alles configureren naar eigen wil. Daarom ben ik een tijd gebleven bij **Atom**.

Op werk waren ze in de tussentijd overgestapt op **PHPStorm** om dat eens uit te proberen. Daar werken ze nog steeds mee in ik heb er ook een paar maanden mee gewerkt. Eigenlijk verschilde niet ook niet superveel met andere editors behalve dat ze een andere UI hebben en meer of minder opties bevatten. Zelf in ben ik in mijn vrije tijd en op school verder gegaan met **Atom** omdat ik mij hier ondertussen prettig bij voelde. Dat kwam puur omdat ik er wat bekender mee werd en omdat ik daar het een en ander heb ingesteld zoals een thema, wat packages zoals **FTP Remote**, **Emmet** en dergelijke. Tijdens Project Tech merkte ik dat een aantal mensen in **Visual Studio Code** aan het werk waren. Dit zag er prettig en overzichtelijk uit. Ik heb het nog een tijdje gedaan met **Atom** en mijn Ubuntu terminal tot ik erachter kwam dat in **VS Code** een ingebouwde terminal zit. Terwijl iemand anders even aan het meehelpen was met sessions vroeg die persoon waarom ik geen **VS Code** gebruik omdat het veel prettiger is. Ik had **VS Code** daarvoor al wel geïnstalleerd, maar eigenlijk verder niet echt gebruikt. Nadat zij dat gezegd had, heb ik het een kans gegeven. Aan het begin ging er wat fout met de instellingen in **VS Code**. Ik heb namelijk Windows als besturingssysteem waarbij de Ubuntu terminal met de Bash shell natuurlijk niet standaard bij zit. Daarom was het even zoeken hoe ik die Ubuntu terminal als default kon zetten in **VS Code**. Uiteindelijk is dat gelukt en nu werkt alles perfect. Ik denk dat ik voorlopig bij **VS Code** blijf omdat de core functionaliteit vrijwel alles bevat wat ik nodig heb en je project structuur overzichtelijk gevisualiseerd is. Zo weet **VS Code** bestanden te herkennen en een toepasselijk icoontje te plaatsen voor de bijhorende bestanden. Dit is een detail, maar het werkt voor mij heel fijn. Daarnaast was het uiteindelijk relatief makkelijk mijn gewenste shell te draaien in de terminal en om een thema toe te voegen waar ik mij fijn bij voel.

### Atom
#### Voordelen
* Ingebouwde GitHub support.
* Zelf in te richten thema.
#### Nadelen
* UI ervaren als té clean. Het duurt vrij lang voordat je weet waar alles precies zit.
* Ervaren dat het programma best zwaar is qua RAM geheugen wat het trekt.
* Geen standaard terminal, daarvoor gebruik je een third-party packages.

### Visual Studio Code
#### Voordelen
* Veel configuratie mogelijkheden
#### Nadelen
* Tot zover was het even zoeken hoe ik op Windows mijn Ubuntu terminal kon koppelen,
voor de rest vind ik het tot zover een top editor.

### Conclusie
Voorlopig ga ik lekker verder met Visual Studio Code om alle mogelijkheden te verkennen en mijn thuis te maken.
Natuurlijk blijf ik wel oriënteren op andere nieuwe technische ontwikkelingen. Ik vind dat het leerzaam is om zo nu en dan een andere editor te gebruiken. Je leert nieuwe mogelijkheden ontdekken en kijkt kritischer naar de software die je gebruikt. En het is nooit verkeerd om je breder te oriënteren.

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