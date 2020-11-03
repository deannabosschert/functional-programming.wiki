## Functional programming
TL;DR: je houdt je variabelen binnen de functies, cluttered daarmee niet de global scope en zorgt er zo voor dat je code alleen bestaat uit blokken die al geprocessede info eruit yeeten.


= **_minder spaghetticode._**

= **_minder 'onopvallende invloeden op andere stukken code'._**

= **_minder bugs._**

# Notes- Introductie Functional Programming
### Currying
Het deels invullen van een formule zodat je ‘m later volledig kan invullen (—> re-usable)     
- Bij declareren variabele: unbound     
- Bij gebruiken variabele (invullen): bound.     

### Object-oriented programming     
Was top om zo met meerdere programmeurs samen te kunnen werken aan een programma.     
Werd alleen steeds minder efficient naarmate de applicatie groter wordt.     

**Functional** daarentegen:     
• Bugproof     
• Geautomatiseerd testen     
• Maakt gebruik van recursie     
• inFInItEloOps     
• Er bestaat geen state     
• Kost dan ook geen werkgeheugen (behalve bij het parsen)     
• Bij page refresh moet de hele f**\***g structuur weer worden doorlopen bij OOP     
• Als je programma klaar is, is het klaar.     
• Functies doen in principe maar 1 ding en da's herbruikbaar     
• Doet niets buiten hun eigen scope          
• Makkelijk te begrijpen wat er gebeurt     
• Soort fabrieksstraat;lopendebandwerk waarbij elk machientje een functie is     

## Procedural programming
• Zie je code als een soort boom die afgelopen wordt     
• Genereerde output dmv doorlopen van die boomstructuur      
• Blockscopes     
--> functies aanroepen     

**Imperative**: go-to statements (lineair je code doorlopen) 

### Wat mag wel?     
• Anonieme functies (middels arrowfunctions)     
• Functies hebben maximaal 1 argumente nmaximaal 1 returnwaarde(~argumentarray:return arguments) (unary function)
• Oneliners

```js
MaakUser()      
MaakNaam()       
MaakGeboortejaar()      
MaakEmailadres()      
CheckEmailadres()      
```

## Pure en impure functies
### Impure:
```js
function magSpelen(leeftijd) {
  return leeftijd >= PEGI
} 
```
_(pakt externe data)_


### Pure:
```js
function makeAdder(a) {
  return function (b) {
    return a + b
  }
}
```

```js
const add42 = makeAdder(42)
Console.log(add42(4))
```

## Interesting takes
>     Vanaf heten IIFE’s dog’s balls
>
> —> runt 1 keer, valt daarna weg en valt niet meer te manipuleren

Elk programma dat je schrijft is niet meer dan .map, .filter en .reduce     
Schrijf eerst je filter;     
• Filter bijv wachtwoorden eruit     
• Map de achtergebleven gegevens naar een html-representatie     
• Reduce de output naar de browser als whateverweergave     

> "Gooi anders ook eens Object.freeze om je functie heen en zie waar je fout zit."


