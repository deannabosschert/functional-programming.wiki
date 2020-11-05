### 🅿️ Parkeergelegenheden in Coronatijd
Welke bijkomende problemen zijn ontstaan met de komst van corona, met betrekking tot parkeergelegenheden?    

# Avondklok
**Zijn er parkeerplaatsen die qua tijdsframe een probleem zouden kunnen vormen indien er een Corona-avondklok wordt ingevoerd?**    
**Dataset:** https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq , en mogelijke avondklok-tijden zelf uitgeschreven in een json-file  
**Aanname:** een aantal plaatsen zullen gemarkeerd worden als 'twijfelachtig' of ontoegankelijk voor mensen uit niet-vitale beroepen     
**Viz:** kaart, en nog wat visualisaties in de vorm van een bar chart om de aantallen aan te geven (of time instance/gantt)  , of hierarchic chart voor verhouding met 'niet-conflicterend'.  

![](https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/kaart_avondklok.png)

Interactive kaart; zoom-able per provincie/stad en tooltips als je een parkeerplaats selecteert.
Vragen:
* Labels in de legenda
* Beide soorten weergeven? Of alleen een landelijke kaart met de plaatsen waarin conflicterende parkeergelegenheden aanwezig zijn
* Combineren met iets als een pie chart en andere charts voor het aantonen van de verhouding; in een soort storytelling-verhaal?
![](https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/pie_chart_avondklok.png)
![](https://github.com/deannabosschert/functional-programming/blob/trunk/assets/img/waffle_chart.png)


# Parkeerplaatsen bezet door thuiswerkers
**Zijn er parkeerplekken die momenteel bezet worden gehouden doordat men thuiswerkt, terwijl ze normaal vrij zijn voor bijv winkelend bezoek van de stad?**     
**Dataset:** pre-corona parkeerdata en huidige parkeerdata in stadscentra.
**Aanname:** er is een verschil in parkeergedrag zichtbaar; mensen parkeren ergens voor langere tijd ipv voor korte periodes aaneen    
**Viz:** kaart, en gantt/instance chart per situatie om de verschillen in parkeergedrag te tonen.










***


***


***

> :warning: Voor onderstaande invalshoeken heb ik (nog) geen data; er is een lijntje uitgegooid om een dataset te verkrijgen waarin de testpunten staan, maar dit is nog in afwachting. Indien deze beschikbaar worden gesteld lijkt het mij tof om te switchen naar één van deze invalshoeken.


# Parkeergelegenheid Coronateststraten
**Is er in de buurt van Coronateststraten, genoeg parkeergelegenheid voor wie moet wachten op zijn/haar test?**    
**Datasets:**    
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s      
* Coronateststraten    
* Drukte bij Coronateststraten  

**Aanname:** een aantal zullen niet genoeg parkeergelegenheid hebben    
**Viz:** kaart, en nog een visualisatie in de vorm van een bar chart om de aantallen aan te geven    

# Misgelopen parkeerkosten
**Wat zouden de misgelopen parkeerkosten zijn bij de Coronateststraten?**      
_Indien je je moet laten testen, mag je op de nabijgelegen parkeerplaats gratis parkeren voor de tijd dat je in de rij staat voor de test.   
Hoe hoog is het bedrag aan misgelopen parkeerkosten, wanneer je het vergelijkt met de winsten op die plek pre-corona?_    
**Datasets:**    
* https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg.   
* Coronateststraten    

**Aanname:** er zal wel een verlies zichbaar zijn, tenzij er bij velen niet duidelijk is     aangegeven dat je geen parkeergeld hoeft te betalen en er dan dus juist wél parkeerkaartjes worden gekocht   
**Viz:** line graph, en kaart (bubble map) met de gebieden met grootste verliezen worden aangeduid?    
