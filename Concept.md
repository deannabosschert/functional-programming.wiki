# Auto’s in de stad

# Onderwerp: Corona en parkeergelegenheid
## Brainstorm
**Onderzoeksvraag**: welke parkeerplaatsen zouden qua tijdsframe een probleem kunnen vormen indien er een Corona-avondklok wordt ingevoerd?
Dataset: https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq

Stel zo veel mogelijk onderzoeksvragen op mbt tijdsframes!     
**Onderzoeksvraag**: is er in de buurt van Coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?
Dataset: https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s

**Onderzoeksvraag**: wat zouden de misgelopen parkeerkosten zijn bij de Coronateststraten?
Dataset: https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg

Conceptvragen zijn hieronder uitgewerkt; zodra de app 'klaar' is zal ik hier onder 'concept' van begin tot eind beschrijven wat de gebruiker specifiek op mijn site kan doen. Zal ook in het Engels uitgeschreven worden.

For more information about the concept, see the [wiki page](https://github.com/deannabosschert/functional-programming/wiki/Concept) (in Dutch).

## 🅿️ Parkeergelegenheden in coronatijd
**Welke bijkomende problemen zijn ontstaan met de komst van corona, met betrekking tot parkeergelegenheden?**    

### Deelvraag 1: avondklok
**Welke parkeerplaatsen zouden qua tijdsframe een probleem kunnen vormen indien er een Corona-avondklok wordt ingevoerd?**    
**Dataset:** https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq    
**Aanname:** een aantal plaatsen zullen gemarkeerd worden als 'twijfelachtig' of ontoegankelijk voor mensen uit niet-vitale beroepen     
**Schets:** kaart, en nog wat visualisaties in de vorm van een bar chart om de aantallen aan te geven (of time instance/gantt)  , of hierarchic chart voor verhouding met 'niet-conflicterend'.  

<img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/kaart_avondklok.png" alt="sketch of a datavisualization with a map" width="700" height="300">

Interactive kaart; zoom-able per provincie/stad en tooltips als je een parkeerplaats selecteert.
Vragen:
* Labels in de legenda
* Beide soorten weergeven? Of alleen een landelijke kaart met de plaatsen waarin conflicterende parkeergelegenheden aanwezig zijn
* Combineren met iets als een pie chart en andere charts voor het aantonen van de verhouding; in een soort storytelling-verhaal?
<img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/waffle_chart.png" alt="sketch of a waffle chart" style="display: inline-block" width="500" height="250"><img src="https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/pie_chart_avondklok.png" alt="sketch of a pie chart" style="display: inline-block;"  width="650" height="200">

### Deelvraag 2: parkeergelegenheid coronateststraten
**Is er in de buurt van Coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?**    
**Datasets:**    
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s      
* Coronateststraten    
* Drukte bij Coronateststraten  

**Aanname:** een aantal zullen niet genoeg parkeergelegenheid hebben    
**Schets:** kaart, en nog een visualisatie in de vorm van een bar chart om de aantallen aan te geven    

### Deelvraag 3: misgelopen parkeerkosten
**Wat zouden de misgelopen parkeerkosten zijn bij de Coronateststraten?**      
_Indien je je moet laten testen, mag je op de nabijgelegen parkeerplaats gratis parkeren voor de tijd dat je in de rij staat voor de test.   
Hoe hoog is het bedrag aan misgelopen parkeerkosten, wanneer je het vergelijkt met de winsten op die plek pre-corona?_    
**Datasets:**    
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg.   
* Coronateststraten    

**Aanname:** er zal wel een verlies zichbaar zijn, tenzij er bij velen niet duidelijk is     aangegeven dat je geen parkeergeld hoeft te betalen en er dan dus juist wél parkeerkaartjes worden gekocht   
**Schets:** line graph, en kaart (bubble map) met de gebieden met grootste verliezen worden aangeduid?    

### Deelvraag 4: parkeerplaatsen bezet door thuiswerkers
**Zijn er parkeerplekken die momenteel bezet worden gehouden doordat ze thuiswerken, terwijl ze normaal vrij zijn voor bijv winkelend bezoek van de stad?**     
**Dataset:** pre-corona parkeerdata en huidige parkeerdata in stadscentra?    
**Aanname:** er is een verschil in parkeergedrag zichtbaar; mensen parkeren ergens voor langere tijd ipv voor korte periodes aaneen    
**Schets:** kaart, en gantt/instance chart per situatie om de verschillen in parkeergedrag te tonen?

### Additional Datasets
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEOMETRIE-GEBIED/nsk3-v9n7 (thanks to [Zekkie](https://github.com/ZekkieB) via [issue 9](https://github.com/deannabosschert/functional-programming/issues/9))

***

## Onderwerp: Milieuzones
### Brainstorm
Iets met 'waar mag ik allemaal parkeren met m'n diesel'?   
Wat zijn de zones waarin je nog mag parkeren?
Hoe zit het met invalideparkeren; zijn er eigenlijk bijv nog busjes die veelal op diesel rijden?

### Stakeholders
* Dieseleigenaren van buiten de milieuzone 
* Dieseleigenaren van binnen de milieuzone 
* Inwonenden van de stad
* Gemeente
* De komende generatie

### Mogelijke datasets

* https://www.cbs.nl/nl-nl/nieuws/2016/29/aantal-oude-diesels-daalt-na-2010-met-twee-derde
* Hoeveelheid eigenaren van diesels?

***


**Sidenote:  we mogen andere bronnen gebruiken mits aangegeven**