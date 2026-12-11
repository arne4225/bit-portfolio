# Backlog – stories van Arne

Project: H20 campus overzichts tool (repo `h20-campus-overzichts-tool`)
Scrum-board: GitHub Projects, "H20 campus overzichts tool – Scrum"
Eigenaar van alle stories: Arne (assignee in GitHub)


| # | Story | MoSCoW | Points | Uren | Sprint | Status |
|---|---|---|---|---|---|---|
| 21 | Gegevens opslaan in een database | Must have | 8 | 12 | 2 | Done |
| 24 | Inloggen met een account | Must have | 5 | 10 | 3 | Done |
| 26 | Zien wie aan welke opdracht werkt | Should have | 3 | 6 | 3 | Done |
| 32 | Middleware voor beveiligde API-endpoints | Must have | 5 | 10 | 4 | Done |
| 37 | Tests: gebruikers & rollen | Should have | 3 | 4 | 4 | Todo |
| 38 | Tests: opdrachten | Should have | 2 | 3 | 4 | Todo |
| 39 | Tests: klanten & contactpersonen | Should have | 2 | 3 | 4 | Todo |
| 41 | Tags, keywords en sources beheren | Should have | 5 | 8 | 4 | In progress |

---

## Story #21 – Gegevens opslaan in een database

**Als** gemeentemedewerker **wil ik** dat alle gegevens netjes in een database worden opgeslagen **zodat** ik ze later makkelijk kan terugvinden.

- **Prioriteit (MoSCoW):** Must have, want zonder database kan de rest van de app niet werken
- **Tijdsindicatie:** 12 uur (8 punten)
- **Sprint:** 2
- **Status:** Done
- **Eerste versie geschreven door:** teamgenoot (matthesius), uitgewerkt door Arne

### Acceptatiecriteria
- [ ] Er is een tabel voor: tags, opdrachtgevers, opdrachtnemers, contactpersonen, gebruikers van de website (gemeentemedewerkers), opdrachten, opdracht-claims en favoriete opdrachten
- [ ] Elke tabel heeft een model, een controller en een factory


### Testplan
1. Draai de migraties: alle tabellen worden aangemaakt.
2. Maak met de factories testgegevens aan: de gegevens staan in de database.
3. Haal gegevens op via een controller: je krijgt de juiste gegevens terug.

### Ontwerp
Het ERD staat bij opdracht 2.

---

## Story #24 – Inloggen met een account

**Als** campusmedewerker **wil ik** inloggen met mijn eigen account **zodat** alleen goedgekeurde mensen bij de website kunnen.

- **Prioriteit (MoSCoW):** Must have
- **Tijdsindicatie:** 10 uur (5 punten)
- **Sprint:** 3
- **Status:** Done
- **Eerste versie geschreven door:** teamgenoot (matthesius), uitgewerkt door Arne

### Acceptatiecriteria
- [x] Je kunt inloggen met een account uit de database
- [x] Je kunt een nieuw account aanmaken (signup)
- [x] Een admin kan nieuwe accounts goedkeuren, een gewone gebruiker niet
- [x] Alle pagina's behalve login en signup zijn alleen te zien als je bent ingelogd

### Testplan
1. Maak een account aan en probeer in te loggen: het lukt pas na goedkeuring.
2. Keur het account goed als admin: de gebruiker kan nu inloggen.
3. Probeer als gewone gebruiker een account goed te keuren: het wordt geweigerd.
4. Open een pagina zonder ingelogd te zijn: je gaat naar de loginpagina.

### Ontwerp
Geen UML nodig.

---

## Story #26 – Zien wie aan welke opdracht werkt

**Als** gemeentemedewerker **wil ik** zien welke collega aan welke opdracht werkt **zodat** we niet dubbel werk doen.

- **Prioriteit (MoSCoW):** Should have
- **Tijdsindicatie:** 6 uur (3 punten)
- **Sprint:** 3
- **Status:** Done
- **Eerste versie geschreven door:** teamgenoot (matthesius), uitgewerkt door Arne

### Acceptatiecriteria
- [ ] Een gebruiker kan een opdracht claimen
- [ ] Op de website is te zien welke collega een opdracht heeft geclaimd
- [ ] Gebruikers zijn gekoppeld aan een bedrijf

### Testplan
1. Claim een opdracht: de claim staat in de database.
2. Open de opdracht als een andere gebruiker: de naam van de collega is zichtbaar.

### Ontwerp
Het ERD staat bij opdracht 2.

---

## Story #32 – Middleware voor beveiligde API-endpoints

**Als** gebruiker **wil ik** middleware **zodat** mijn API-endpoints beveiligd zijn, plus andere simpele beveiliging in de backend van de website.

- **Prioriteit (MoSCoW):** Must have, want de klant zei in meeting 3 dat beveiliging nog werk nodig heeft
- **Tijdsindicatie:** 10 uur (5 punten)
- **Sprint:** 4
- **Status:** Done
- **Geschreven door:** Arne

### Acceptatiecriteria
- [x] De endpoints zijn beveiligd met middleware
- [x] De website is beveiligd tegen simpele probing- en hackaanvallen

### Testplan
- Handmatige test

### Ontwerp / UML-diagrammen
NVT

### Definition of Ready
- [x] De story is klein genoeg om in één sprint af te ronden.
- [x] De acceptatiecriteria en het testplan zijn concreet en toetsbaar.
- [x] Afhankelijkheden, ontwerp en open vragen zijn beschreven of opgelost.
- [x] Ik bespreek Priority en Points tijdens refinement in GitHub Projects.

---

## Story #37 – Tests: gebruikers & rollen

**Als** developer **wil ik** tests voor gebruikers en rollen **zodat** ik zeker weet dat alleen de juiste mensen bij de juiste pagina's kunnen.

- **Prioriteit (MoSCoW):** Should have
- **Tijdsindicatie:** 4 uur (3 punten)
- **Sprint:** 4
- **Status:** Todo
- **Geschreven door:** Arne

### Acceptatiecriteria
- [ ] Feature tests voor `UserController` (overzicht, aanmaken, wijzigen, verwijderen)
- [ ] Test dat ongeldige invoer een validatiefout geeft
- [ ] Test dat `RoleAuth` een gebruiker zonder de juiste rol tegenhoudt (403/redirect)
- [ ] Test dat een niet-ingelogde gebruiker wordt doorgestuurd naar login

### Testplan
1. Draai `php artisan test`: alle tests voor dit onderdeel zijn groen.

### Ontwerp / UML-diagrammen
NVT

### Definition of Ready
- [x] De story is klein genoeg om in één sprint af te ronden.
- [x] De acceptatiecriteria en het testplan zijn concreet en toetsbaar.
- [x] Afhankelijkheden, ontwerp en open vragen zijn beschreven of opgelost.
- [x] Ik bespreek Priority en Points tijdens refinement in GitHub Projects.

---

## Story #38 – Tests: opdrachten

**Als** developer **wil ik** tests voor opdrachten **zodat** het aanmaken en claimen van opdrachten blijft werken als ik code aanpas.

- **Prioriteit (MoSCoW):** Should have
- **Tijdsindicatie:** 3 uur (2 punten)
- **Sprint:** 4
- **Status:** Todo
- **Geschreven door:** Arne

### Acceptatiecriteria
- [ ] Feature tests voor `AssignmentController` (CRUD + validatie)
- [ ] Feature tests voor `AssignmentClaimController` (claimen, claim intrekken, niet dubbel claimen)
- [ ] Unit tests voor de relaties van het `Assignment`-model

### Testplan
1. Draai `php artisan test`: alle tests voor dit onderdeel zijn groen.

### Ontwerp / UML-diagrammen
NVT

### Definition of Ready
- [x] De story is klein genoeg om in één sprint af te ronden.
- [x] De acceptatiecriteria en het testplan zijn concreet en toetsbaar.
- [x] Afhankelijkheden, ontwerp en open vragen zijn beschreven of opgelost.
- [x] Ik bespreek Priority en Points tijdens refinement in GitHub Projects.

---

## Story #39 – Tests: klanten & contactpersonen

**Als** developer **wil ik** tests voor klanten en contactpersonen **zodat** klantgegevens correct worden opgeslagen en getoond.

- **Prioriteit (MoSCoW):** Should have
- **Tijdsindicatie:** 3 uur (2 punten)
- **Sprint:** 4
- **Status:** Todo
- **Geschreven door:** Arne

### Acceptatiecriteria
- [ ] Feature tests voor `ClientController` (CRUD + validatie)
- [ ] Feature tests voor `ContactPersonController` (CRUD + validatie)
- [ ] Unit test dat een contactpersoon bij de juiste klant hoort

### Testplan
1. Draai `php artisan test`: alle tests voor dit onderdeel zijn groen.

### Ontwerp / UML-diagrammen
NVT

### Definition of Ready
- [x] De story is klein genoeg om in één sprint af te ronden.
- [x] De acceptatiecriteria en het testplan zijn concreet en toetsbaar.
- [x] Afhankelijkheden, ontwerp en open vragen zijn beschreven of opgelost.
- [x] Ik bespreek Priority en Points tijdens refinement in GitHub Projects.

---

## Story #41 – Tags, keywords en sources beheren

**Als** beheerder **wil ik** tags, keywords en sources kunnen beheren (bekijken, aanmaken, wijzigen, verwijderen) **zodat** ik opdrachten kan categoriseren en kan bepalen waar en waarop gezocht wordt.

- **Prioriteit (MoSCoW):** Should have
- **Tijdsindicatie:** 8 uur (5 punten)
- **Sprint:** 4
- **Status:** In progress
- **Geschreven door:** Arne

### Acceptatiecriteria
- [ ] Alleen ingelogde gebruikers kunnen bij deze pagina's.
- [ ] Tags: `name` is verplicht, uniek en maximaal 50 tekens. Als ik een tag verwijder, wordt hij ook van alle koppelingen verwijderd.
- [ ] Keywords: `word` is verplicht, uniek en maximaal 50 tekens.
- [ ] Sources: `name` is verplicht (maximaal 100 tekens), `url` is verplicht, geldig en uniek, en `active` staat standaard aan.
- [ ] Bij ongeldige invoer krijg ik een foutmelding en wordt er niets opgeslagen.

### Testplan
1. Maak de tests voor de controllers en de models die je hier moet gebruiken.
2. Draai `php artisan test`: alle tests voor dit onderdeel zijn groen.

### Ontwerp / UML-diagrammen
NVT

### Definition of Ready
- [x] De story is klein genoeg om in één sprint af te ronden.
- [x] De acceptatiecriteria en het testplan zijn concreet en toetsbaar.
- [x] Afhankelijkheden, ontwerp en open vragen zijn beschreven of opgelost.
- [x] Ik bespreek Priority en Points tijdens refinement in GitHub Projects.
