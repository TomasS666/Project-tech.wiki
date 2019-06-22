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

Values worden weergeven door **<%= %>**, andere stukken JS kun je schrijven binnen <% %> zoals hierboven te zien is. Daarbuiten heb je nog veel meer opening en closing tags van EJS met bijbehorende effecten, maar van <%= %> en <% %> heb ik het meest gebruik gemaakt. Als je niet meer nodig hebt ben ik ook van mening dat je er niet meer in moet forceren. De gebruikte Javascript behoudt al genoeg complexiteit.