# Onderbouwing ontwerp

## Privacy

Wij bewaren van een contactpersoon alleen naam, functie, e-mailadres en
telefoonnummer. Dit is alles wat wij nodig hebben, dus we bewaren niet meer
dan dat. Je ziet dit in het ERD bij de tabel `contact_persons`.

De gegevens van een contactpersoon worden handmatig verwijderd. Dat gebeurt
zodra de opdracht die door die persoon wordt behandeld klaar is.

## Security

Wachtwoorden worden gehasht opgeslagen. Als iemand toegang krijgt tot de
database, kan hij de wachtwoorden daardoor niet lezen.

Een nieuw account moet eerst door een admin worden goedgekeurd. Wij hebben
een aanmeldpagina, maar we willen niet dat iedereen die een account maakt
meteen de app in kan. Een nieuw account krijgt daarom de rol `pending`.

Wij gebruiken twee rollen. Een `municipality` is een gewone gebruiker die
de app normaal mag gebruiken. Een `admin` mag nieuwe gebruikers goedkeuren
en onder andere tags aanmaken.

## Ethiek

De medewerker beslist zelf of een opdracht wordt geaccepteerd of afgewezen.
Een opdracht moet eerst worden doorgelezen, dus dat moet een mens doen.
Dit zie je in het sequence diagram bij de `alt` (relevant / niet relevant).

Als wij geen betrouwbare contactpersoon kunnen vinden, slaan we niets op.
Dan komt er geen contactpersoon in de database.

Wij kozen voor handmatig importeren van opdrachten. Scrapen of ophalen met
AI bleek voor ons te moeilijk.

## Beperkingen

- Er is op dit moment geen weekrapport in de webapp.
- Het verwijderen van contactgegevens gebeurt handmatig.
- Opdrachten worden handmatig geïmporteerd.