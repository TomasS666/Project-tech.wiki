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

#### GIT - Commit en Push

#### GitHub | GIT - Branch 
Niet heel succesvol, later 

#### .gitignore
Een ```.gitignore``` is een dot file waarin je de namen van bestanden en folders kunt noteren waarvan je graag wilt dat GIT ze negeert bij commits en pushes. De eerste belangrijke folder die je niet wilt uploaden is bijvoorbeeld je node_modules. Daarin staan alle node packages. Die folder kan erg groot worden en het is onnodig om deze mee te pushen. Je hebt namelijk een package.json waarin alle dependencies staan voor jouw node project. Dus als iemand anders jouw code cloned, dan kan hij of zij het command ```npm install``` invoeren en dan worden alle benodigde packages automatisch ge

---

#### Wat heb ik verder gebruikt bij het teamonderdeel?

#### GitHub - Branches
#### GitHub - Pull requests
#### GitHub Projects