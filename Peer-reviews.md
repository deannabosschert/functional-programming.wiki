Tijdens dit project heb ik een aantal peer reviews gedaan.    
Voor de issues die anderen tijdens de peer reviews bij mij in konden schieten, heb ik per onderwerp een [issue template](https://github.com/deannabosschert/functional-programming/issues/new/choose) geschreven. Zie het hoofdstuk [Issues](https://github.com/deannabosschert/functional-programming/wiki/Issues) in deze wiki voor meer info over welke bij mij zijn ingeschoten.


# Onderzoeksvraag
Hiervoor heb ik issues ingeschoten bij mijn teamgenoten.     
Ik hoefde er maar twee te reviewen; Brian had nog geen readme dus reviewde ik Zekkie in de plaats, tijdens de standup gaf Mohamed aan nog een piecie te strugglen met zijn vragen en heb ik ook naar de zijne gekeken. Daarna heb ik alsnog een issue ingeschoten bij Brian en dacht ik van 'naja, kan ik net zo goed ook bij Sam nog een inschieten, dan heb ik 't hele team gehad'.

Zoals je ziet houd ik van emojis en gifjes; dat houdt de toon wat luchtiger en maakt het allemaal nét wat leuker. Agree to disagree, _#sorrynotsorry_.

## [Jelmer](https://github.com/Jelmerovereem/functional-programming/issues/2tweeissue-731443988)
<details>
  <summary><strong>Ingeschoten issue (click to expand)</summary>

## TL;DR
Specificeer je hoofdvraag (--> + deelvragen) zodat je niet from the start al een overload aan variabelen gebruikt. 
M'n persoonlijke advies is om ofwel te kiezen tussen _easiest_ of _cheapest_, ofwel je deelvragen een stuk minder complex te maken met minder variabelen

## Issue ✨ 
Je hebt momenteel het volgende als onderzoeksvraag:

> What is the easiest and cheapest way to park in the city throughout the Netherlands?
> 
> Met de deelvragen:
> - What payment methods are out there?
> - Are parking spots with a bigger capacity more expensive?
> - Where is the cheapest parking spot for your car?

Heeeeel misschien kun je de hoofdvraag herformuleren aangezien je momenteel het deel 'easiest' niet per se behandelt, afgezien van dat je met de tweede deelvraag misschien doelt op de beschikbaarheid van parkeerplaatsen.

Mss kun je het formuleren naar **_the best way to park,_** waardoor je de deelvragen kunt richten op het vinden van:
* Cheapest parking spots
* Most parking spots
* Most available/free parking spots

Ik denk dat je vooral moet specificeren; ik zie bij bijv

> "Where is the cheapest parking spot for your car?
> This depends on how wide and high the car is. I assume that how wider and higher your car is, how harder it is to find a parking spot that is cheap." 

dat er alweer een hoop extra variabelen bijkomen. 
Hele toffe deelvraag, maar je hebt bij deze alleen al, de data nodig van locaties, tarieven, inrijhoogte, een input van de gebruiker (afmetingen eigen auto), etc. Da's ook best wel wat datasets, en dan zit je nog maar op 1 deelvraag. Da's dus al eigenlijk een onderzoeksvraag op zichzelf.

Na specificatie kun je ook al je grafiekschetsen maken op basis van je aanname


![we've got issues gif](https://media.giphy.com/media/35GJInYKR8WZ4XxlcB/giphy.gif)
</details>

## [Zekkie](https://github.com/ZekkieB/functional-programming/issues/2tweeissue-731465246)
<details>
  <summary><strong>Ingeschoten issue (click to expand)</summary>

## Onderzoeksvraag ✨
Je hebt momenteel het volgende als onderzoeksvraag:
> How many parkingmeters got added trough a year within a certain city?

Ik denk dat je hierin nog wat diepgang mist; maak het iets interessanter/dynamischer door een vergelijking te maken/ een relationele vraag op te stellen. Iets waarmee je gekke bevindingen kan doen als je naar je uiteindelijke visualisatie kijkt.
Zijn er bijvoorbeeld plaatsen waar ze extreem veel meters hebben weggehaald, maar ook extreem veel hebben toegevoegd? 

Of trek de hoeveelheid parkeerplaatsen, beschikbaarheid of bezoekersaantallen erbij; 
* Zijn er gigantisch veel parkeerplaatsen bijgekomen, maar juist minder meters (dus: moet je in deze plaatsen, wss langer lopen naar je parkeermeter?)
* Wordt er ergens minder geparkeerd maar heeft de gemeente alsnog besloten meer meters neer te zetten
* Was een parkeergelegenheid drukbezocht, is er daarna een meter neergezet en is de parkeergelegenheid vervolgens een stuk minder bezocht?
Dat soort dingen.


Ik denk dat als je gaat voor "**4 variabelen** aanhouden", dat voldoende is.

![we've got issues](https://media.giphy.com/media/LjztUvjXZ1Ti5CYLTv/giphy.gif)
</details>

## [Mohamed](https://github.com/lamartm/functional-programming/issues/4tweeissue-731575694)
<details>
  <summary><strong>Ingeschoten issue 1 (click to expand)</summary>

  [Link to issue](https://github.com/lamartm/functional-programming/issues/3tweeissue-731569285)

## Feedback ✨ 
Zou je de datasets willen linken? Is makkelijker feedback geven als je als reviewer snel zelf kan kijken naar de te gebruiken dataset
Dat kan als volgt met markdown: `[dit is de tekst die verschijnt](dit is het linkje)`, ziet er dan zo uit: [dit is de tekst die verschijnt](http://google.nl/)

![issues gif](https://media.giphy.com/media/ekje2HEQqJW7cE9SIJ/giphy.gif)

</details>
<details>
  <summary><strong>Ingeschoten issue 2 (click to expand)</summary>

  [Link to issue](https://github.com/lamartm/functional-programming/issues/4tweeissue-731575694)
## Feedback ✨
Je kunt je onderzoeksvraag al een stuk interessanter maken als je specificeert.

> Wat zijn de verschillen van de carpool-locaties binnen Nederland?    

is bijvoorbeeld nog niet zo veelzeggend.

Het wordt al interessanter als je vraagt:
> Waar in Nederland ben ik als gehandicapte het beste af indien ik wil carpoolen?
> Waar in Nederland kan ik het beste carpoolen met m'n Tesla?

Verder zou ik wel even in het begin van je readme, een korte omschrijving geven van wat carpoolen is en waarvoor die carpoolplaatsen nou precies zijn/hoe ze gebruikt worden.

![issues gif](https://media.giphy.com/media/LSX49vHf7JHGyGjrC0/giphy.gif)

</details>



## [Brian](https://github.com/bbawuah/functional-programming/issues/1tweeissue-731615916)
<details>
  <summary><strong>Ingeschoten issue (click to expand)</summary>

## ⚙️ Onderzoeksvraag
### 📁 Part of repo: Readme

### 🖊️ Issue
#### Begrijp je de onderzoeksvraag die in de Readme staat?   
Ik mis nog een readme; voeg deze zsm toe met een titel, korte omschrijving van het project, installatieinstructies en vooral:
een onderzoeksvraag met deelvragen, zoals hieronder omschreven (credits naar [Laurens](https://github.com/razpudding)):

- [ ] **Onderzoeksvraag met eventuele deelvragen**    
- [ ] Data die nodig is om die onderzoeksvraag te beantwoorden (beschrijf de variabelen en datasets die je denkt te gaan gebruiken)
- [ ] Schets(en) van mogelijke datavisualisatie(s) die een antwoord kunnen bieden op de onderzoeksvraag.
    - [ ] Probeer verschillende soorten grafieken uit, kijk terug naar de vormen die je bij DV1/2 hebt gezien
    - [ ] Maak de schets zo realistisch mogelijk. Dat betekent niet alleen de assen labels geven maar ook een trend/patroon schetsen dat jij verwacht.
    - [ ] Zet er een titel bij.


**Voorbereiding:**     
- [ ] Zorg dat jouw onderzoeksvraag duidelijk in je Readme staat
- [ ] Schrijf daarbij welke variabelen uit welke dataset je denkt nodig te hebben (als je dat nog niet weet schrijf dat dan op)
- [ ] Als je meerdere onderzoeksvragen hebt zet ze dan op volgorde met de meest interessante bovenaan (onderzoeksvraag 1, data1; onderzoeksvraag 2, data 2)
- [ ] Benoem bij elke vraag jouw assumpties. Bijv: Ik verwacht dat er meer parkeerplek is voor invaliden in gemeentes waar de gemiddelde leeftijd hoog is. De assumpties zijn heel handig om op zoek te gaan naar patronen en trends in de data.
- [ ] Als dit stuk te lang wordt zet dan een duidelijke link naar je Wiki pagina waar dit allemaal staat

**Voorbeeld**:   
Hoe zit het met de beschikbaarheid van invalide parkeerplaatsen in NL?
* Hoeveel invalide/niet invalide parkeerplaatsen: assumptie: ik verwacht dat er 1/100 zijn maar minimaal 2 per totale parkeerplaats
* Per gebied? assumptie: ik verwacht dat in gebied met veel oude mensen meer iv-plekken zijn
* Grote verschillen tussen bepaalde regio's (gecorrigeerd naar aantal bewoners natuurlijk)
* Is er wettelijk iets vastgelegd over minimum aantal, verhouding?
* Waar zijn de iv-parkeerplaatsen in een stad? Kan je dicht bij het centrum komen?
* Data: [datasets]
* Schets: heatmap van NL met verhouding iv-parkeerplek/niet iv-parkeerplek


#### Welke (sub)vragen roept deze onderzoeksvraag bij je op?
Zodra je een onderzoeksvraag hebt, geef een gil, dan kan ik opnieuw/verdere feedback geven :)

### 📈 Recommendation
#### Welke data zou ik nog meer zou kunnen gebruiken bij deze vraag?
Zelfde als hierboven; lemme know zodra je je readme hebt gefixt :)

![we've got issues](https://media.giphy.com/media/LSX49vHf7JHGyGjrC0/giphy.gif)


</details>

## [Sam](https://github.com/SamSlotemaker/functional-programming/issues/2tweeissue-731643455)
<details>
  <summary><strong>Ingeschoten issue (click to expand)</summary>

## ⚙️ Onderzoeksvraag
### 📁 Part of repo: Readme

### 🖊️ Issue
#### Begrijp je de onderzoeksvraag die in de Readme staat?   
> Waar ontstaan prijsverschillen bij het parkeren in Nederland?

Ik vind de onderzoeksvraag nog wat vaag; ik zie niet gelijk wat je bedoelt met 'prijsverschillen'.
Prijsverschillen in tarieven, in relatie tot een nabijgelegen regio? Of prijsverschillen van een parkeergelegenheid in 2019, ten opzichte van 2018? Als je in je vraag een vergelijking insinueert, kun je het beste wel in de vraag zelf aangeven tussen wat die vergelijking gemaakt wordt.

Je deelvragen zijn:
> Is er een bepaalde groei van parkeerautomaten per jaar op verschillende plekken?
Hangt de parkeerprijs samen met deze groei?
Hangt de parkeerprijs samen met het gemiddelde vermogen/salaris per gebied?

Ook hierbij zou ik wat specifieker aangeven wat je bedoelt; de hoeveelheid parkeerautomaten per jaar in aantallen, wil je vergelijken met voorgaande jaren, en dat voor meerdere locaties? Formuleer misschien je vraag op meerdere manieren zodat je zeker weet wat je precies wil weten.
Wat hierbij helpt is om een soort '5W's-structuur' aan te houden:
* Wat: hoeveelheid parkeerautomaten
* Wanneer: in de jaren 2017, 2018 en 2019
* Waar: op verschillende locaties in Nederland
* Waarom: om te kijken of er een stijging(groei) of daling(krimp) in de aantallen zit


#### Welke (sub)vragen roept deze onderzoeksvraag bij je op?
- Worden er op parkeerplaatsen met een duur uurtarief, jaarlijks meer parkeermeters bijgebouwd dan op goedkopere parkeerplaatsen?
- Is er voor veelgebruikte parkeerplaatsen, een trend te zien over de afgelopen 5 jaar waarin meters over het algemeen ofwel weggehaald of bijgeplaatst worden?

### 📈 Recommendation
#### Welke data zou ik nog meer zou kunnen gebruiken bij deze vraag?
Een dataset met de populariteit van parkeerplaatsen; hoe vaak ze bezocht/gebruikt worden, of de bezetting gemiddeld veel of weinig is.

#### Readme markup
Ik zie dat je vaak hebt dat een zin op dezelfde regel komt te staan terwijl je in je markdown wel hebt aangegeven dat er een enter tussen zit; als je vlak achter je zin, na de punt, 4 spaties zet, komt de volgende zin wel op de volgende regel te staan.

***




![we've got issues](https://media.giphy.com/media/35GJInYKR8WZ4XxlcB/giphy.gif)


</details>
