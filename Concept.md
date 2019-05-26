# METALMATCH - Dating voor metalheads!

**Doelgroep:** singles die van metal muziek houden.

## Beschrijving
Metalliefhebbers worden gematched met andere metalliefhebbers op basis van favoriete artiesten / bands en een persoonlijke voorkeur voor geslacht en leeftijd.

## Hoe werkt het? 
Je meld je aan met een gratis account. Om dit tot stand te laten komen moeten gebruikers akkoord gaan met een aantal voorwaarden betreft privacy etc. Er wordt gebruik gemaakt van een emailadres, naam en geboortedatum en een capatcha key om te verifiëren dat het om een mens gaat. Een emailadres als contact referentie en het herstellen van je account etc. Naam.., geboortedatum voor matching data en om te verifiëren dat de persoon ouder is dan 18. 

Daarna wordt de gebruiker door een zero state heen genomen om de eerste stappen te zetten in het aanvullen van data om een match tot stand te kunnen brengen. Hij of zij kan een top 20 favoriete metal artiesten / bands toevoegen aan het profiel.

## Progressive Enhancement 
Het zoeken van artiesten kan progressive enhanced worden door een autocomplete veld te maken die data via een API binnenkrijgt. Ik heb eerst een third-party API geprobeerd om metadata van artiesten op te halen. Maar door school werd aangeraden ons eerst goed op een werkende front-end te richten. Het is daarom goed om te weten hoe het ongeveer werkt, maar ik zal mijn artiesten data eerst zelf voorzien.

Progressive enhancement zit ook in de CSS. Ik heb op school geleerd kleurvariabelen te gebruiken in mijn stylesheets met vanilla CSS. Dit vond ik een prachtige oplossing want ik hoefde niet langer overal kleurcodes aan te passen. Ik kwam er alleen helaas achter dit niet wordt ondersteund in Internet Explorer. Nou ben ik niet de grootste fan van IE, maar het is nog steeds een invloedrijke browser die veel wordt gebruikt in bepaalde landen en door bepaalde doelgroepen. Sinds ik nu met **Sass** werk, is dat probleem opgelost. Daarin kun je namelijk variabelen definiëren die vervolgens gecompiled worden naar vanilla CSS die wel werkt in elke browser. Het is subtiel, maar het werkt ten alle tijden, terwijl ik gemak, efficiëntie en overzichtelijkere code behoud.


## Verdienmodel
De personen kunnen zich gratis aanmelden om de webapp te ontdekken, maar als je een match krijgt kun je niet gelijk andermans profiel inzien. Daarvoor moet de gebruiker een kleine investering doen om de webapp in alle facetten draaiende te houden.

Geen afzetterij, maar een gemoedelijk bedrag. Dit bedrag wordt eenmalig afgeschreven en dan heb je toegang voor 6 maanden waarna er geen factuur of automatisch incasso volgt of iets dergelijks.
Ik heb nu voor 6 maanden gekozen zodat mensen tijd genoeg hebben om het platform te ontdekken, mensen te ontdekken en bij mislukte matches nog tijd over te hebben voor potentieel betere matches. Maar er moet wel een limiet op zitten, anders zijn er onvoldoende inkomsten.

Ik dacht dit bedrag ook te kunnen gebruiken om gebruikers het gevoel te geven dat het meer serieus is dan zo maar een gratis app. Maar uit onderzoek blijkt dat dit helemaal niet zoveel uitmaakt. Maar om er toch iets van geld uit te houden voor onderhoud en een stuk winst, wil ik gebruikers 5 euro vragen voor 6 maanden. Dit kan via iDeal of Paypal.

## Job Stories
1. Als ik voor het eerst ben ingelogd binnen de webapp, wil ik de mogelijkheid krijgen om geholpen te worden met de eerste te ondernemen stappen.
2. Als ik ben ingelogd in de app en alle tijd van de wereld heb, wil ik layed-back een persoonlijke top 20 van artiesten toe kunnen voegen aan mijn profiel, zodat ik gematcht kan worden met gebruikers die overlap hebben in mijn interesse voor die artiesten. 
3. Als ik ben ingelogd wil ik een profielfoto kunnen uploaden zodat mijn profiel persoonlijker wordt en anderen een gezicht hebben bij mij als persoon.
4. Als ik een match ben met iemand, wil ik dat gelijk kunnen zien zodra ik mijn de webapp open, zodat ik zsm kan reageren op de match. 
5. Als ik een match ben met iemand, wil ik de mogelijkheid hebben om met die persoon in contact te komen.
6. Als ik mijn wachtwoord ben vergeten, wil ik deze kunnen herstellen zodat mijn data niet verloren gaat.
7. Als ik een match ben met een persoon die mij lastig valt, dan wil ik dat graag in de app kunnen rapporteren.
8. Als ik bewust of onbewust ben uitgelogd wil ik per email nog wel een melding krijgen als ik een match heb.
9. Als ik een match ben met iemand, wil ik deze match kunnen accepteren of weigeren, zodat ik nog steeds zelf die beslissing in handen heb.
10. Als ik een match ben met iemand, wil ik de de match resultaten kunnen zien alvorens ik de match accepteer of weiger.

