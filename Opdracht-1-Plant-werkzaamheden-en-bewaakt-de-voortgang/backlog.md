# Backlog – stories van Arne

Project: H20 campus overzichts tool (repo `h20-campus-overzichts-tool`)
Scrum-board: GitHub Projects, "H20 campus overzichts tool – Scrum"
Eigenaar van alle stories: Arne (assignee in GitHub)


| # | Story | MoSCoW | Points | Uren | Sprint | Status |
|---|---|---|---|---|---|---|
| 21 | Gegevens opslaan in een database | Must have | 8 | 12 | 2 | Done |
| 24 | Inloggen met een account | Must have | 5 | 10 | 3 | Done |
| 26 | Zien wie aan welke opdracht werkt | Should have | 3 | 6 | 3 | Done |
| 32 | Website en API beveiligen | Must have | 5 | 10 | 3 | In progress |
| 34 | Automatische tests | Should have | 3 | 6 | _invullen_ | Todo |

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

## Story #32 – Website en API beveiligen

**Als** campusmedewerker **wil ik** dat de website en de API beveiligd zijn **zodat** onbevoegden niet bij de gegevens kunnen.

- **Prioriteit (MoSCoW):** Must have, want de klant zei in meeting 3 dat beveiliging nog werk nodig heeft
- **Tijdsindicatie:** 10 uur (5 punten)
- **Sprint:** 3
- **Status:** In progress
- **Geschreven door:** Arne

### Acceptatiecriteria
- [ ] De API-endpoints zijn beveiligd met middleware: zonder login krijg je geen toegang
- [ ] Beheerdersacties werken alleen voor een admin
- [ ] Een simpele aanval, zoals SQL-injectie in een invoerveld, werkt niet en toont geen technische foutmelding

### Testplan
1. Roep een API-endpoint aan zonder ingelogd te zijn: geen toegang.
2. Roep een admin-actie aan als gewone gebruiker: geweigerd.
3. Vul `' OR '1'='1` in bij het loginveld: geen toegang en geen databasefout.

### Ontwerp
Geen UML nodig.

---

## Story #34 – Automatische tests

**Als** developer **wil ik** automatische tests **zodat** ik meteen merk dat er iets kapotgaat als ik code aanpas.

- **Prioriteit (MoSCoW):** Should have
- **Tijdsindicatie:** 6 uur (3 punten)
- **Sprint:** _invullen_
- **Status:** Todo
- **Geschreven door:** Arne

### Acceptatiecriteria
- [ ] Er zijn tests voor inloggen en voor rollen (admin en gewone gebruiker)
- [ ] Er zijn tests voor de database-tabellen
- [ ] Minimaal 10 tests, en alle tests slagen
- [ ] Alle tests draaien met één commando, ook automatisch in de CI-check
- [ ] Het testcommando staat in de README (aanmaken of aanvullen)

### Testplan
1. Draai het testcommando (bijvoorbeeld `vendor/bin/phpunit`): alle tests slagen.
2. Maak bewust een fout in de loginlogica: minimaal één test faalt.
3. Open een PR: de CI-check draait de tests en is groen.

### Ontwerp
Niet nodig, want er komt geen nieuwe functionaliteit.