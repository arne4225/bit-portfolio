Afspraak 5: Story afronden volgens de Definition of Done

Actiepunt: elke user story die ik oppak pas op Done zetten als hij voldoet aan onze DoD: werkt functioneel en technisch (incl. tests), minstens 1 teamlid heeft een peer review gedaan, documentatie is bijgewerkt en de PR is gemerged naar main
Verantwoordelijke: Arne, voor mijn eigen stories
Betrokkenen: reviewer hugo
Tijdsindicatie: bij elke story, dus uiterlijk aan het einde van de sprint waarin de story staat
Opvolging: check via de PR-checklist en GitHub Projects (status → Done). Afwijkingen meld ik in de standup.
Bron: sprint-0 documenten
Bewijs: PR #36 "docs update" en story #32

Afspraak 2: Beveiliging van login en rollen verbeteren

Actiepunt: API-endpoints beveiligen met middleware: verplichte inlog, rolcontrole en throttling op inlogpogingen
Verantwoordelijke: Arne
Betrokkenen: Hugo (reviewer)
Deadline: 7 december
Opvolging: peer review via PR en de story sluiten in GitHub Projects
Bewijs: PR #36 en story #32

Afspraak 3: Toegang beperken tot goedgekeurde ambtenaren

Actiepunt: een nieuw account kan pas inloggen nadat een administrator het heeft goedgekeurd (statusveld in de database en een controle bij het inloggen)
Verantwoordelijke: Arne
Betrokkenen: administrator-rol, Klaas
Deadline: 30 november
Opvolging: demo in de sprint review en story sluiten in GitHub Projects
Bron: meeting 3
Bewijs: PR #36 en story 3