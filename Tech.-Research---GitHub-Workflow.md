### Github
Ik heb vanaf de start van Project Tech gebruik gemaakt van een Ubuntu terminal die gebruik maakt van de Linux Bash shell. Ik ben hierbij gebleven totdat ik erachter kwam dat ik diezelfde terminal in implementeren in VSCode. Binnen VSCode kon ik alles weer oppakken zoals ik het gewenst was in de Ubuntu terminal, ook al mijn aliases etc.

Ik heb dus alles wat GIT gerelateerd was via de CLI gedaan omdat ik met beide graag bekender mee wilde raken. En ik heb er oprecht heel veel van geleerd. Aan het begin lijkt de CLI best intimiderend, je terminal geeft maar weinig feedback soms waardoor het lastig meetbaar is wat er precies gebeurt of dat een actie wel of niet is geslaagd. Maar gaandeweg wordt het je vriend. 

#### GitHub en Git
GIT is software die gebruikt wordt voor het beheren van code binnen projecten. Je kunt technieken van GIT inzetten voor versiecontrole, om code binnen samenwerkingen te regelen en nog veel meer.

GitHub is de GUI van GIT en is een extensie daarvan. Bij GitHub komt er nog een grafische laag bovenop de functionaliteit en zijn ook nog meer mogelijkheden toegevoegd. Zo kun je een Wiki bijhouden in je repository waarin je het proces kunt weergeven of andere informatie over het project kwijt kunt. Dit wordt geschreven in Markdown wat weer een markup language is. 

#### Wat heb ik individueel veel gebruikt?

#### Github | GIT - Clone
Bij het aanmaken van een GIT repo kun je lokaal naar een map navigeren via de CLI en vervolgens het commando ```git init``` uitvoeren. Hiermee maak je lokaal een project. Daarna kun je ervoor zorgen dat je die repo ook remote hebt staan. Ik vind het persoonlijk makkelijk om eerst een repo aan te maken via GitHub en deze daarna te clonen naar een map die lokaal staat. Als ik een repo moest clonen deed ik dat doorgaans op de volgende manier:

**1. Op GitHub:**

![git repo link](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/cloning.png)

**2. Clone in de gewenste folder:**

![clone](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/gitclone.png)

#### GIT - Status & Add
Een command zoals git status gebruik ik doorgaans om gelijk inzichtelijk te maken welke files er verandert zijn en welke er nog untracked zijn. Dit is erg handig om te doen, zo kun je zien wat je allemaal nog toe kunt voegen met ```git add``` aan je commit en wat je eventueel weg wilt halen of in je .gitignore wilt zetten.

**1. Git status**

![git status](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/gs.png)

**2. Git add**

![git add](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/git-addall.png)

**3. Git status again**

![gs](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/gs-after-adding.png)

#### GIT - Commit en Push
Op het moment dat je gewijzigde, toegevoegde of verwijderde bestanden hebt toegevoegd, dan kun je gaan commiten. Dat doe je door middel van het command: ```git commit```. Daarna moet je een paar stappen doorlopen. Ik kwam erachter dat je ook een argument mee kunt geven. Namelijk ```git commit -m 'new files added'```. Dit is eigenlijk een shortcut. Je geeft gelijk een message mee voor je commit en daarna ben je klaar om te pushen. Vervolgens heb ik nog een alias aangemaakt voor waardoor ik alleen maar ```gcm 'fixed bug'``` hoef te typen om een commit te maken. 

Vervolgens is het tijd om daadwerkelijk te pushen. Dat is eigenlijk vrij simpel. Je typt ```git push``` of in mijn geval de alias ```gp``` en dan verschijnt er een een prompt die om jouw credentials vraagt. Na het correct invullen van jouw gegevens doet GIT de rest en als het goed is, is de push dan geslaagd en staan de wijzigingen nu ook remote.

**1. Git commit**

![gcm](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/gcm.png)

**2. Git Push**

![](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/push.png)

**3. Git prompt**

![git prompt](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/gp.png)

#### GitHub | GIT - Branch 
Tijdens het individuele gedeelte was ik op een goed moment nieuwsgierig naar hoe branches nou werkte. En om eerlijk te zijn was ik bang dat ik in de haast mijn eigen project zou vervuilen. Dus daarom wilde ik zelf een **dev** branch opzetten zodat ik daar eerst naar kon pushen alvorens ik die met de master kon mergen.

Branches zijn erg handig, maar er zijn zoveel mogelijkheden op GIT en GitHub dat ik het af en toe best wel als veel heb ervaren. Om te kijken op welke branch je zit kun je het volgende doen:

![branch](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/git%20branch.png)
![branches](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/branches.png)


#### .gitignore
Een ```.gitignore``` is een dot file waarin je de namen van bestanden en folders kunt noteren waarvan je graag wilt dat GIT ze negeert bij commits en pushes. De eerste belangrijke folder die je niet wilt uploaden is bijvoorbeeld je node_modules. Daarin staan alle node packages. Die folder kan erg groot worden en het is onnodig om deze mee te pushen. Je hebt namelijk een package.json waarin alle dependencies staan voor jouw node project. Dus als iemand anders jouw code cloned, dan kan hij of zij het command ```npm install``` invoeren en dan worden alle benodigde packages automatisch ge

---

#### Wat heb ik verder gebruikt bij het teamonderdeel?

#### GitHub - Branches
Tijdens het teamgedeelte zijn we pas echt met branches gaan werken. Het leek best goed te gaan, maar ik heb het concept van branches wel onderschat. Af en toe ging het nog mis. Dan kwam bijvoorbeeld de branch naam niet overeen met een aangemaakte branch binnen GitHub of dan zat ik of iemand anders per ongeluk nog steeds op een bepaalde branch waarop we eigenlijk niet hoorde te werken. Dat kan natuurlijk gebeuren en daar hebben we alleen maar weer van geleerd. 

**We hadden de conventie branch namen als volgt te schrijven:**

(in geval van een feature): **feature/loginValidation**

(in geval van een fix): **fix/profileUpload**

We kwamen er al snel achter dat Git en github dashes en spaces niet erg op prijs stelt. Daarom hadden we ervoor gekozen om de namen kort te houden en waar nodig camelCase toe te passen.

Wij gebruikte liever meer branches dan te weinig. Voor elke feature, ook best kleine soms, werd een branch aangemaakt. En op een goed moment leek het ons toch ook een goed idee om een **dev** branch als extra laag veiligheid. Nu was dev de default branch waarmee je moest mergen en zowel **dev** als **master** waren beiden protected. Dat houdt in dat alleen een bevoegde iemand binnen het project een merge mag toestaan nadat hij of zij een review heeft achtergelaten op een pull-request. Achteraf gezien hadden we wel vaker de dev branch met de master moeten mergen, wat uiteindelijk was **dev** een soort van absolute waarheid en liep **master** flink achter de feiten aan.

### GitHub - Issues
Op GitHub bestaat er iets genaamd issues. Issues kun je inschieten bij jouw eigen project of bij iemand anders zijn of haar project. Issues zijn gemaakt om fouten of verbeteringen aan te kaarten in een project. Het mooie van issues is dat dit weer in relatie staat functies zoals GitHub Projects. Als je dit samen gaat gebruiken met de andere technieken die GitHub biedt kun je het jouw project tot in detail volgen en managen. Je kunt als contributor ook andere mensen toewijzen om een issue op te lossen en je kunt uitgebreid reageren op issues. Je kunt issues ook labels meegeven om te categoriseren en je als een issue is opgelost kun je het afsluiten, maar wel altijd terugvinden.

Tijdens deze periode heb ik zelf minder gebruik gemaakt van issues. Best wel zonde achteraf gezien, want dan mis je een stuk kracht waar GitHub juist zo goed in is. Gezamenlijk hebben we eigenlijk maar minimaal gebruik gemaakt van issues terwijl het ook kan helpen bij een meer heldere takenverdeling waar nu een beetje een gebrek aan was. Daarom wil ik mij in het vervolg meer bezig houden met issues zodat er een duidelijkere projectstructuur ontstaat.

#### GitHub - Pull requests
Je wilt voorkomen dat iedereen maar lukraak data en code kan pushen naar de master. Want als het eenmaal in de master zit, dan kun je het wel verwijderen, maar dan zal alles altijd nog in je commit history terug kunnen vinden. En het publiek kan dat dus ook zien. Daarom hebben we ingesteld dat de master protected is en dat je bij wijzigingen een pull-request moet openen. Eenmaal iemand daar een review op geeft en het goedkeurt kan er pas een merge plaatsvinden.

Een pull request is kort gezegd een soort van aanvraag. Eigenlijk zeg je "Hé, ik heb een nieuwe feature toegevoegd, zou iemand anders er misschien naar willen kijken." En als iemand anders er na heeft gekeken kan die persoon wellicht nog vragen of jij iets wilt wijzigen. Als iedereen tevreden is kan er een merge plaatsvinden met de master branch of een andere branch. Daarna kun je niet zomaar terug, daarom is het van belang dat iemand de tijd en aandacht neemt om een pull request door te nemen.

#### GitHub Projects
We hebben ook gebruik gemaakt van GitHub projects. GitHub projects is een hulpmiddel binnen GitHub waarin je jouw project kan beheren en de voorgang inzichtelijk kan maken. Een gebruikelijke vorm is bijvoorbeeld een kanban board. Kanban betekent ruw vertaald _visueel bord_  -https://whatis.techtarget.com/definition/kanban

Op dit visuele bord kun je tickets/kaarten aanmaken waarin je taken beschrijft en toewijst. Het mooie aan GitHub is dat je issues kunt koppelen aan het kanban bord. Dit doe je door middel van het nummer van de issue. Die kun je gewoon invoeren op je kanban bord en dan is jouw issue gekoppeld aan een taak. Als deze taak voltooid is en je hebt de issue opgelost, kun je de issue zelfs binnen het kanban bord sluiten. Dit is het mooie van GitHub en het is zonde dat wij van dit stuk meer gebruik hadden moeten maken. We hebben wel in een kanban bord gewerkt maar niet in relatie met issues dus dat was niet de meest effectieve aanpak. Maar daar hebben we van geleerd en in het vervolg wil ik daar echt meer tijd en energie in gaan stoppen omdat het enorm helpt het overzicht te bewaren en het project te beheren.