# Testen – Campus overzichts tool

Hoe ik de app test: een paar handmatige scenario's die iemand anders kan nalopen, plus de geautomatiseerde tests (Pest) die in het project zitten.

---

## 1. Handmatig testen

### Klaarzetten

```bash
php artisan migrate:fresh --seed
composer run dev   # daarna naar http://localhost:8000
```

Na het seeden heb je twee accounts (wachtwoord is bij allebei `password`):

- `admin@example.com`: admin
- `test@example.com`: gewone medewerker (`municipality`)

Een paar tips:

- De uitlogknop doet nog niet echt iets, dus gebruik **per account een eigen privévenster**.
- Voor de API-stappen plak je dit in de console (F12) op een pagina van de app, bijvoorbeeld `/login` (ververs de pagina eerst als je net bent ingelogd):

```js
const api = (method, url, body) => fetch(url, {
  method,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
    'X-CSRF-TOKEN': document.querySelector('meta[name=csrf-token]').content,
  },
  body: body ? JSON.stringify(body) : undefined,
}).then(async r => console.log(r.status, await r.text()));
```

- Krijg je ineens een **429**? Dan heb je te vaak ingelogd of geregistreerd (max 5 keer per minuut). Even een minuutje wachten.

### A – Inloggen en goedkeuren (story #24)

1. Ga naar `/dashboard` zonder in te loggen → je komt op `/login`.
2. Log in met een fout wachtwoord → foutmelding.
3. Maak via `/signup` een nieuw account aan en log daarmee in → `/dashboard` geeft **403**, want het account is nog `pending`.
4. Als `test@example.com`: `api('GET', '/api/users')` → **403**, alleen de admin mag accounts beheren.
5. Als admin: zoek het id van het nieuwe account op met `api('GET', '/api/users')` en keur het goed met `api('PATCH', '/api/users/<id>', { role: 'municipality' })`.
6. Log opnieuw in met het nieuwe account → het dashboard werkt nu.

### B – Opdrachten claimen (story #26)

1. Als `test@example.com`: maak een opdracht aan met `api('POST', '/api/assignments', { title: 'Testopdracht' })` en claim hem met `api('POST', '/api/assignment-claims', { assignment_id: <id>, user_id: <jouw id> })` → **201**.
2. Als admin: probeer dezelfde opdracht te claimen → **422**, "already been claimed".
3. Als admin: `api('GET', '/api/assignment-claims?user_id=<id van test>')` → je ziet wie de opdracht heeft.
4. Als `test@example.com`: trek de claim in met `api('DELETE', '/api/assignment-claims/<claimId>')` → **204**.
5. Als admin: nog een keer claimen → nu lukt het wel.

### C – Beveiliging (story #32)

1. Niet ingelogd: `api('GET', '/api/assignments')` → **401**.
2. Met een `pending` account: hetzelfde → **403**.
3. Als `test@example.com`: `api('DELETE', '/api/users/1')` → **403**.
4. Niet ingelogd: registreer jezelf als admin met `api('POST', '/api/users', { first_name: 'Hacker', last_name: 'X', email: 'hacker@example.com', password: 'welkom123', role: 'admin' })` → het account wordt wel aangemaakt, maar krijgt rol `pending`.
5. Als admin: `api('GET', '/api/users/1')` → er staat geen wachtwoord in het antwoord.
6. Log 6 keer snel achter elkaar in met een fout wachtwoord → de 6e keer krijg je **429**.

---

## 2. Geautomatiseerde tests

Alles draaien: `php artisan test`

De tests gebruiken **Pest** en een lege SQLite-database in het geheugen, dus je echte data blijft heel. Testdata maak ik per test aan met factories.

- **Feature tests** sturen een echt verzoek naar de API en kijken naar het antwoord en de database.
- **Unit tests** testen een model los, zonder verzoek.

### Wat er getest wordt

| Bestand | Tests | Waar het over gaat |
|---|---|---|
| Feature/UserControllerTest | 27 | Inloggen, registreren (altijd `pending`), rate limit, gebruikers beheren als admin |
| Feature/AssignmentControllerTest | 24 | Opdrachten maken, wijzigen, verwijderen, filteren en zoeken, validatie |
| Feature/AssignmentClaimControllerTest | 23 | Claimen, niet dubbel claimen, toewijzen aan een opdrachtnemer, intrekken |
| Feature/SourceControllerTest | 24 | Bronnen beheren, aan/uit zetten, geen dubbele of foute URL's |
| Feature/TagControllerTest | 19 | Tags beheren, geen dubbele namen, verwijderen haalt koppelingen weg |
| Feature/UserFavoriteControllerTest | 19 | Favorieten toevoegen en weghalen, je ziet alleen je eigen favorieten |
| Feature/KeywordControllerTest | 18 | Zoekwoorden beheren, geen dubbele woorden |
| Feature/ResourceApiRoutesTest | 2 | De routes voor klanten, opdrachtnemers en contactpersonen bestaan en werken |
| Feature/RelationalTableMigrationsTest | 1 | De koppeltabellen worden goed aangemaakt |
| Unit/AssignmentTest | 8 | Relaties van een opdracht en de zoekfuncties `withTag` en `search` |
| Unit/SourceTest | 7 | Standaard actief, geen dubbele URL's |
| Unit/TagTest | 6 | Koppelingen met opdrachten, klanten en opdrachtnemers |
| Unit/KeywordTest | 4 | Opslaan en geen dubbele woorden |

Bij bijna elke controller test ik hetzelfde rijtje:

- werkt het voor wie het mag (`municipality` / `admin`)?
- wordt het geweigerd voor wie niet ingelogd is (401) of nog `pending` is (403)?
- wordt foute invoer tegengehouden (422), en klopt een 404 als iets niet bestaat?

Elke test is opgebouwd als **Arrange → Act → Assert**: data klaarzetten, verzoek doen, resultaat checken. Om te zien of de tests echt iets vangen heb ik de code expres kapot gemaakt (bijvoorbeeld nieuwe gebruikers standaard `admin` maken). De tests die daarover gaan werden toen netjes rood.

### Resultaat

**182 tests, 420 assertions, alles groen.**

![Testresultaten](UserControllerTest.png)

### Nog te doen

- Echte feature tests voor `ClientController`, `ContractorController` en `ContactPersonController` (nu checkt alleen een route-test of ze bereikbaar zijn) (#39)
- Een test dat `/dashboard` een niet-ingelogde gebruiker naar `/login` stuurt en een `pending` gebruiker een 403 geeft (#37)
