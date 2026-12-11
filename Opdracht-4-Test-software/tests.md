# Testen – Campus overzichts tool

Dit document heeft twee delen:

1. **Handmatige testscenario's** voor 3 user stories. Iemand anders kan deze stap voor stap uitvoeren.
2. **Geautomatiseerde tests**: de feature tests en unit tests die nu in het project zitten.

---

## 1. Handmatige testscenario's

### Voorbereiding (voor alle scenario's)

1. Zet een schone database klaar met testdata: `php artisan migrate:fresh --seed`
2. Start de applicatie: `composer run dev` en open `http://localhost:8000`
3. Deze accounts bestaan na het seeden:

| Account | Wachtwoord | Rol |
|---|---|---|
| `admin@example.com` | `password` | admin |
| `test@example.com` | `password` | municipality (gewone medewerker) |

4. Er is geen uitlogknop. Gebruik daarom **voor elk account een eigen privévenster**.
5. Sommige stappen roepen de API aan. Dat doe je in de browserconsole (F12 → Console) op de pagina `/login`. Ververs `/login` eerst nadat je bent ingelogd, en plak dan dit hulpje in de console:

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

Daarna kun je bijvoorbeeld `api('GET', '/api/users')` typen. Je ziet de statuscode en het antwoord.

6. Inloggen en registreren mag maximaal **5 keer per minuut** (dat is beveiliging, zie scenario C). Krijg je onverwacht een 429-fout? Wacht dan 1 minuut.

---

### Scenario A – Story #24: Inloggen met een account

**Doel:** alleen goedgekeurde mensen kunnen de website gebruiken.

| # | Stap | Verwacht resultaat | OK? |
|---|---|---|---|
| A1 | Open `/dashboard` zonder in te loggen | Je wordt doorgestuurd naar `/login` | |
| A2 | Log in met `test@example.com` en een **fout** wachtwoord | Foutmelding, je blijft op de loginpagina | |
| A3 | Ga naar `/signup` en maak een account aan, bijvoorbeeld `nieuw@example.com` met wachtwoord `welkom123` | Account is aangemaakt, je gaat naar de loginpagina | |
| A4 | Log in met het nieuwe account en open `/dashboard` | **403 Forbidden**: het account is nog niet goedgekeurd | |
| A5 | Log in als `test@example.com` (nieuw privévenster) en voer `api('GET', '/api/users')` uit | **403**: een gewone medewerker mag geen accounts beheren | |
| A6 | Log in als `admin@example.com` (nieuw privévenster) en voer `api('GET', '/api/users')` uit. Zoek het `id` van `nieuw@example.com` | 200, lijst met alle gebruikers | |
| A7 | Keur het account goed als admin: `api('PATCH', '/api/users/<id>', { role: 'municipality' })` | 200, de rol is nu `municipality` | |
| A8 | Log opnieuw in met `nieuw@example.com` en open `/dashboard` | Het dashboard is zichtbaar | |

---

### Scenario B – Story #26: Zien wie aan welke opdracht werkt

**Doel:** een medewerker kan een opdracht claimen, en anderen zien wie hem heeft geclaimd.

Log in als `admin@example.com` en zoek met `api('GET', '/api/users')` het `id` van `test@example.com` op. Dit noemen we hieronder `<testId>`.

| # | Stap | Verwacht resultaat | OK? |
|---|---|---|---|
| B1 | Log in als `test@example.com`. Maak een opdracht aan: `api('POST', '/api/assignments', { title: 'Testopdracht' })`. Noteer het `id` | 201, de opdracht is aangemaakt | |
| B2 | Claim de opdracht: `api('POST', '/api/assignment-claims', { assignment_id: <opdrachtId>, user_id: <testId> })`. Noteer het `id` van de claim | 201, status is `claimed` | |
| B3 | Ga naar het admin-venster en claim **dezelfde** opdracht nog een keer, met het id van de admin | **422**: "This assignment has already been claimed." | |
| B4 | Bekijk als admin de claims van de testgebruiker: `api('GET', '/api/assignment-claims?user_id=<testId>')` | De claim van B2 staat in de lijst, met `test@example.com` als gebruiker | |
| B5 | Trek als `test@example.com` de claim in: `api('DELETE', '/api/assignment-claims/<claimId>')` | 204, de claim is weg | |
| B6 | Probeer B3 opnieuw | 201: de opdracht is weer vrij en kan geclaimd worden | |

---

### Scenario C – Story #32: Middleware en beveiliging

**Doel:** de API is afgeschermd en simpele aanvallen werken niet.

| # | Stap | Verwacht resultaat | OK? |
|---|---|---|---|
| C1 | Open `/login` in een nieuw privévenster, **niet** inloggen. Voer `api('GET', '/api/assignments')` uit | **401 Unauthorized** | |
| C2 | Log in met een `pending`-account (uit A3, of maak een nieuw account aan) en voer `api('GET', '/api/assignments')` uit | **403 Forbidden** | |
| C3 | Log in als `test@example.com` en voer `api('GET', '/api/assignments')` uit | 200, je ziet de opdrachten | |
| C4 | Voer als `test@example.com` `api('DELETE', '/api/users/1')` uit | **403**, de gebruiker bestaat nog | |
| C5 | Registreer in een niet-ingelogd venster een account dat zichzelf admin probeert te maken: `api('POST', '/api/users', { first_name: 'Hacker', last_name: 'X', email: 'hacker@example.com', password: 'welkom123', role: 'admin' })`. Controleer daarna als admin de rol van dit account | 201, maar de rol is **`pending`**, niet `admin` | |
| C6 | Bekijk als admin één gebruiker: `api('GET', '/api/users/1')` | Er staat **geen** wachtwoord in het antwoord | |
| C7 | Probeer in een niet-ingelogd venster 6 keer binnen een minuut in te loggen met een fout wachtwoord | De 6e poging geeft **429 Too Many Requests** (rate limit). Je ziet dit in F12 → Network | |

> Let op bij C7: wacht daarna 1 minuut voordat je verder test, anders blijf je geblokkeerd.

---

## 2. Geautomatiseerde tests

Het project gebruikt **Pest** (Laravel 13). Elke test draait op een lege SQLite-database in het geheugen (`RefreshDatabase`), dus de echte database wordt nooit aangeraakt. Testdata wordt per test aangemaakt met factories.

Alle tests uitvoeren: `php artisan test`

### Wat is het verschil?

- **Feature test:** stuurt een echt HTTP-verzoek naar de app en controleert het antwoord (statuscode en JSON) en de database. Test een hele functie van begin tot eind.
- **Unit test:** test één klein stukje code los, hier het `Assignment`-model, zonder HTTP-verzoek.

### Overzicht

| Bestand | Soort | Aantal | Wat wordt getest | Story |
|---|---|---|---|---|
| `tests/Feature/UserControllerTest.php` | Feature | 27 | Inloggen (ook rate limit), registreren (nieuwe gebruiker is altijd `pending`), gebruikers bekijken, wijzigen en verwijderen, alleen admin heeft toegang | #37 |
| `tests/Feature/AssignmentControllerTest.php` | Feature | 24 | Opdrachten aanmaken, bekijken, wijzigen en verwijderen, filteren en zoeken, validatie (geen titel, foute status, dubbele `source_url`), toegang per rol | #38 |
| `tests/Feature/AssignmentClaimControllerTest.php` | Feature | 23 | Opdracht claimen, niet dubbel claimen, toewijzen aan een opdrachtnemer, claim intrekken, de status van de opdracht verandert mee | #38 |
| `tests/Unit/AssignmentTest.php` | Unit | 8 | Relaties van een opdracht (klant, contactpersoon, tags, claim, favorieten) en de zoekfuncties `withTag` en `search` | #38 |

### Hoe de tests zijn opgebouwd

- Elke test volgt **Arrange → Act → Assert**: data klaarzetten, verzoek sturen, resultaat controleren.
- Ik test zowel **positief** (het werkt voor wie het mag) als **negatief** (het wordt geweigerd voor wie het niet mag). Bij een weigering controleer ik ook dat er in de database niets is veranderd.
- Om te controleren of de tests echt fouten vinden, heb ik de code expres kapot gemaakt. Ik heb bijvoorbeeld de standaardrol van een nieuwe gebruiker veranderd van `pending` naar `admin`. De tests die daarover gaan werden toen rood.

### Resultaat

Alle tests slagen: **82 tests, 197 controles (assertions)**.

![Testresultaten](UserControllerTest.png)

### Nog te doen

| Punt | Story |
|---|---|
| Feature tests voor `ClientController` en `ContactPersonController` | #39 |
| Unit test: een contactpersoon hoort bij de juiste klant | #39 |
| Feature test: een `pending`-gebruiker krijgt 403 op `/dashboard` en een niet-ingelogde gebruiker wordt doorgestuurd naar `/login` | #37 |
