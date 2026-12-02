# Project omschrijving – Campus overzichts tool

## Het project
Een interne website voor de gemeente Purmerend, voor de E|SPORTS TECH CAMPUS. Medewerkers van de gemeente kunnen er bedrijven, scholen en opdrachten in bijhouden, zodat de campus beter draait.

## Opdrachtgever
Klaas de Jong, gemeente Purmerend. We overleggen via e-mail en in een meeting op dinsdagen om de Week.

## Doel
Bedrijven, organisaties en overheid werken samen en studenten komen op de campus. Een medewerker moet in de tool relevante bedrijven en organisaties kunnen opzoeken bij een probleem of opdracht, zodat die kunnen helpen om het op te lossen.

## Team en mijn rol
We werken met vier teamleden in vier sprints van twee weken (28 oktober t/m 18 december 2026). Ik ben Scrum Coach. Mijn eigen deel van de code is het datamodel, het inloggen en de rollen en rechten Plus nog veel van de rest van de back-end. De stories in mijn backlog gaan over dit deel.

## Eisen (wat het moet kunnen)
- Alleen intern voor de gemeente, niet voor het publiek
- Inloggen met e-mail en wachtwoord, met een admin die nieuwe accounts goedkeurt
- Bedrijven en scholen bijhouden, met tags (bijvoorbeeld "game dev") en locatie
- Een centrale plek voor contactgegevens
- Opdrachten claimen, zodat te zien is welke collega aan welke opdracht werkt
- Werkt ook op mobiel
- De API's moeten uitbreidbaar zijn, bijvoorbeeld voor de website van Innovators Arena

## Wensen (leuk om te hebben)
- Een zoekbalk en catalogus voor bedrijven
- Bedrijven kunnen zelf een account aanmaken
- Een dagelijkse samenvatting van problemen uit bronnen, als newsfeed
- Een melding als een gekozen bedrijf iets nieuws plaatst

## Afspraken en veranderingen tijdens het project
- De opdrachtgever wil liever geen AI. We bespreken of het voor scraping mag.
- Privacy hoeft niet extreem, simpele maatregelen zijn genoeg. We slaan naam, e-mail en wachtwoord op.
- **Meeting 3 (1 december):** er is geen budget voor scraping, dus opdrachten worden met de hand ingevoerd. De klant is blij met inloggen en aanmelden met een admin-rol. De beveiliging heeft nog werk nodig.
- **MVP voor de laatste sprint:** bedrijven koppelen aan opdrachten. Alleen goedgekeurde Purmerendse ambtenaren hebben toegang. API's maken doorontwikkelen met automatisering later mogelijk.

## Sprints
| Sprint | Periode |
|---|---|
| 1 | 28 okt – 9 nov |
| 2 | 10 nov – 23 nov |
| 3 | 24 nov – 7 dec |
| 4 | 8 dec – 18 dec |

## Definition of Done
Een story is klaar als:
- alle acceptatiecriteria zijn gehaald
- het testplan is uitgevoerd en het bewijs staat in de pull request
- de code leesbaar is
- de documentatie is bijgewerkt (README en diagrammen)
- de automatische checks (CI) slagen
- minstens één ander teamlid de pull request heeft goedgekeurd
- de code is gemerged in `main` en de story op Done staat