## Project board
In week 2 besloot ik dat het toch wel handig is om m'n to-do's overzichtelijk en up-to-date online te hebben.
Ik heb een [project board](https://github.com/deannabosschert/functional-programming/projects) aangemaakt binnen deze repo zodat ik een beetje in de gaten kon houden waar ik sta en dat ik geen dingen vergeet zonder 't te documenteren. Eerst deed ik het in Trello maar ik vind die van Github toch best prima werken.

## Issues
Issues zijn basically m'n to-do's voor dit project.
Als er iets gefixt moet worden (feature, bugfix, refactoring, docs etc) open ik een issue met in de titel de to-do.
Ik heb ook een aantal [templates](https://github.com/deannabosschert/functional-programming/issues/new/choose) gemaakt voor de issues die anderen bij mij inschieten tijdens de Peer Reviews. Die templates gebruik ik dan zelf ook wanneer ik een ander moet reviewen.
Voor m'n to-do's gebruik ik eigenlijk geen template aangezien ik ze zo kort mogelijk wil houden; de titel zou voldoende moeten zijn.

### Labels
Ik heb labels gebruikt om overzicht te creëren betreft wat voor soorten taken ik heb; zo kan ik ook m'n planning hierop aan laten sluiten.     
Ik doe bijvoorbeeld het liefst documentatietaken achter elkaar, of codeertaken achter elkaar. Ik heb nogal wat moeite om van focus te switchen dus dit helpt wel met prioriteren.

### Milestones
Deze assignment bestond uit een deel 'werken met enquêtedata', en een deel 'werken met conceptdata'. Ik heb dan ook aparte milestones aangemaakt hiervoor zodat ik eerst het een zou afmaken voor ik aan het ander begin.

## Branches
Voor het adden van features maak ik een aparte branch aan met `feat/` , en als ik specifiek voor refactoren ga maak ik een branch aan met `refactor/`. Readme-updates of het uploaden van images voor de wiki/readme doe ik ook gewoon op de main branch.
Daarover gesproken; ik heb m'n main branch _trunk_ genoemd nadat ik aangekaart zag worden dat _master branch_ best wel een rukbenaming is gezien de history met die benaming; kleine moeite om 'm dan te hernoemen. En zeg nou zelf: als je met _branches_ werkt, is het toch sowieso logischer dat ze van een _trunk_ afkomen?

## Pull Requests
De branches merge ik met m'n main branch middels een pull request; normaal gesproken zou Netlify dan ook gelijk moeten checken of ik dan niet iets breek maar ik heb Netlify niet de goede build-commands doorgegeven dus vandaar dat je nu allemaal kruisjes ziet. Momenteel deploy ik toc via Github Pages dus maakt niet zo veel uit verder.

## Commits
Commits probeer ik te doen volgens [deze guidelines](https://gist.github.com/brianclements/841ea7bffdb01346392c).
Mostly betekent dat dat ik alles in tegenwoordige tijd doe, en ervoor zet waar het over gaat (`feat:`, `refactor:`, `fix:` etc.)