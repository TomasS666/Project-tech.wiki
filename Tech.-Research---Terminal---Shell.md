## Technisch Onderzoek

---
### Terminal - Shell
Ik heb een Windows, die geen Bash heeft van origine. Daarom heb ik Ubuntu geïnstalleerd waarin ik bash wel kan draaien. Dat was eerst nogal een gedoe. Ik heel erg het gevoel dat ik programma's dubbel aan het installeren was. Uiteindelijk is het mij gelukt en ben ik bij mijn Ubuntu terminal gebleven.

#### Functional Customization
Ik heb de terminal gecustomized om het persoonlijker te maken en om een aantal aliases te maken zodat ik bepaalde commando's sneller kan aanroepen door een korter commando in te typen. **Aliases** zijn eigenlijk een soort shortcuts. Je kunt in je **.bash_profile** of in mijn geval een **.bashrc** aliases aanmaken. Dat doe je door het keyword alias te typen gevolgd door het de shortcut commando (naam die je wilt typen in plaats van het lange commando) en daarna zonder spaties een assignment operator gevolgd door het uit te voeren commando tussen quotes. Hieronder een paar stappen die je kunt doorlopen als je een alias aan wilt maken. **Let op!:** Op Mac en andere besturingssystemen kan het zijn dat je aliases moet plaatsen in .bash_profile of .bashrc. Dat verschilt. Kijk wat werkt, voor de rest onderneem je dezelfde stappen:

**1. .bash_profile is te vinden in de root van jouw mac, bij Windows ligt dat iets complexer. Als je terminal opstart zou hij moeten starten binnen de root folder. Typ ```ls -a``` om ook dot files te kunnen zien. Staat één van de twee bestanden er al tussen?**

![bashrc zoeken](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/alias/search%20or%20create%20bashrc.png)

**2. Je kunt dit bestand in je texteditor openen, maar ik heb het even snel met nano gedaan. Dat opent de Linux Command-line text-editor.**

Bron: https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/

![nano](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/alias/edit%20bashrc.png)

**3. Nu de editor open is, navigeer je naar het einde van de file. In dit voorbeeld heb ik al een paar aliases staan. Ik ga er nu een toevoegen die ervoor zorgt dat ik VS Code op kan starten met het command ```vs```.**



Heel handig en dat helpt de workflow binnen de terminal enorm veel sneller waardoor je efficiënter te werkt kunt gaan. Ik liep alleen een lange tijd vast met aliases op een kleine fout van mij. Er stond een spatie tussen de binding name en de assignment operator. Als ik het command intypte ging bash zeuren dat het command niet bestond. Die kleine fout heeft mij 3 uur gekost. Maar goed, daar heb ik ook weer van geleerd en dit specifieke geval gaat mij niet nogmaals overkomen.

![bash alliases](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/nano_bashrc_alliases_.jpg)

#### Customization for fun
Met een image-to-ascii generator (https://www.text-image.com/convert/ascii.html) heb ik van een afbeelding van Neo en Morpheus van de Matrix om laten zetten naar ASCII. Toen heb ik in mijn .bashrc aangegeven dat ik die ASCII elke keer wil printen bij het opstarten van mijn terminal. Super vet! Zie hieronder het resultaat.

![Custom terminal](https://github.com/TomasS666/Project-tech/blob/master/Project_tech/images/Ubuntu_Bash_shell_customization.png)


