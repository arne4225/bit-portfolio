# Verbetervoorstellen – Campus overzichts tool

Alle tests slagen (`php artisan test`: 182 tests, 420 controles). Mijn conclusie: de API werkt goed, maar het dashboard gebruikt niet alles wat de API kan, en twee controllers zijn nog niet getest. Daaruit komen deze drie voorstellen.

---

## Voorstel 1 – Zoeken op tekst in de opdrachten

**Bron:** verzoek van de klant en de tests. **Story:** #38

**Wat ik zag:** de API kan al zoeken in titel en beschrijving (`/api/assignments?search=...`). Dat is getest en werkt. Maar het dashboard gebruikt dit niet. Het haalt alleen de eerste 25 opdrachten op en zoekt alleen in de titel. Daardoor zijn sommige opdrachten nooit te vinden.

**Voorstel:** laat het dashboard de zoekterm naar de API sturen. Dan wordt in alle opdrachten gezocht, in titel én beschrijving.

**Test:** een feature test die zoekt op een woord dat alleen in de beschrijving staat.

---

## Voorstel 2 – Laten zien welk bedrijf welk probleem heeft

**Bron:** verbeterpunt van de klant. **Story:** #39

**Wat ik zag:** in de database hoort elke opdracht al bij een bedrijf, en de API stuurt het bedrijf mee. Op het dashboard zie je het bedrijf alleen nergens. Het blok "Zoek Bedrijven" doet nog niets.

**Voorstel:** toon bij elke opdracht de naam van het bedrijf. Maak "Zoek Bedrijven" werkend: klik je op een bedrijf, dan zie je alleen de opdrachten van dat bedrijf (`/api/assignments?client_id=...`).

**Test:** een feature test die controleert dat filteren op `client_id` alleen opdrachten van dat bedrijf teruggeeft.

---

## Voorstel 3 – Tests voor klanten en contactpersonen

**Bron:** mijn eigen reflectie en mijn tests. **Story:** #39

**Wat ik zag:** `ClientController` en `ContactPersonController` hebben nog geen tests. Ze worden wel gebruikt, en voorstel 2 leunt op de klantgegevens.

**Reflectie:** ik heb mijn tijd eerst gestoken in de belangrijkste onderdelen: inloggen, opdrachten en claims. Deze twee controllers heb ik daarom laten liggen. Achteraf had ik ze meteen mee moeten testen toen ik ze bouwde.

**Voorstel:** schrijf feature tests voor deze twee controllers: aanmaken, bekijken, wijzigen, verwijderen, validatie en toegang per rol. Gebruik dezelfde opbouw als de bestaande tests.

---

## Planning

| Volgorde | Voorstel | Wanneer | Tijd |
|---|---|---|---|
| 1 | Zoeken: de klant vraagt erom, en het is weinig werk | Volgende sprint, week 1 | ½ dag |
| 2 | Tests voor klanten en contactpersonen: eerst testen, dan bouwen op voorstel 2 | Volgende sprint, week 1 | 1 dag |
| 3 | Bedrijven tonen en zoeken | Volgende sprint, week 2 | 1 dag |
