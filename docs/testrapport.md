# Testrapport

Dit rapport bevat de resultaten van **Testronde 1** (Figma-prototype, week 1) en **Testronde 2**
(live app op Plesk, week 7). Test met **externe proefpersonen**, dus niet met je eigen groepsleden,
en altijd op een **telefoon**.

## Testprotocol

- Leg het doel uit: je test de app, niet de proefpersoon.
- Vraag de proefpersoon **hardop te denken**.
- **Niet voorzeggen** en niet helpen: noteer waar iemand vastloopt.
- Eén teamlid begeleidt, een ander noteert.
- Vraag toestemming voor eventuele opnames en bewaar geen namen als dat niet nodig is (AVG).

## Testscenario's

<!-- Neem de scenario's T1–T5 over uit het projectplan. -->

| Code | Scenario | Bijbehorende eis |
| --- | --- | --- |
| T1 |  "Je houdt van metal/hardcore. Zoek een aankomend concert dat nog niet uitverkocht is en check hoe laat de deur opent."| E |
| T2 | "Je bent nog nooit in Baroeg geweest. Zoek op hoe je met het OV bij het pand komt." | E |
| T3 | "Meld je via je telefoon aan als vrijwilliger voor achter de bar." | E |
| T4 | "Log in als medewerker en zet het concert van aanstaande zaterdag op 'Uitverkocht'." | E |
| T5 | "Probeer direct `/admin` of het concert-bewerkformulier te openen zonder ingelogd te zijn." | E |

---

## Testronde 1: Figma-prototype

**Datum:** 26-11-2026<!-- -->
**Afgenomen door:** Ismail <!-- -->

### Proefpersonen

| # | Leeftijd / achtergrond | Apparaat | Extern? |
| --- | --- | --- | --- |
| P1 | 21 | software student | ja |
| P2 | 18 | software student | ja |
| P3 | 18 | software student | ja |

### Resultaten per scenario

| Scenario | Geslaagd? (P1/P2/P3) | Tijd | Observaties (letterlijke quotes) |
| --- | --- | --- | --- |
| T1 |  "Je houdt van metal/hardcore. Zoek een aankomend concert dat nog niet uitverkocht is en check hoe laat de deur opent." | P1 | 11.30 | Tester ziet geen locatie/tijd op concert detailpagina  |
| T2 | | "Je bent nog nooit in Baroeg geweest. Zoek op hoe je met het OV bij het pand komt."| P2 | 11.30 | Tester ziet geen route |
| T3 | | "Meld je via je telefoon aan als vrijwilliger voor achter de bar." | P1 | 11.45 | Tester kan geen vrijwilligers menu vinden |
| T4 | | "Log in als medewerker en zet het concert van aanstaande zaterdag op 'Uitverkocht'."| P1 | 11.45 | Er kan niet ingelogd worden en ook niet concerten aanpassen |
| T5 | "Probeer direct `/admin` of het concert-bewerkformulier te openen zonder ingelogd te zijn."| P2 | 12.00 | Tester moet ingelogd zijn voordat er iets bewerkt kan worden |

### Bevindingen en vervolgacties

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| Tester wilt een overzichtelijkere homepage | ernst is hoog | Homepage zo overzichterlijk mogelijk maken voor gebruikers | Homepage |
| Tester ziet geen status van of het concert doorgaat | ernst is hoog | Status van concert weergeven op de pagina | Status concert |
| Tester ziet geen bevestigingspagina | ernst is middel | Bevestigingspagina maken | Bevestigingspagina |
| Tester ziet geen locatie van concert | ernst is hoog | Locatie van concert weergeven op de website | Locatie toevoegen |
| Tester kan geen vrijwilligers menu vinden | ernst is hoog | Vrijwilligers kopje toevoegen aan de website | Vrijwilliger optie toevoegen |
| Tester ziet geen hamburger/dropdown menu | ernst is middel | Een hamburger/dropdown menu toevoegen | Hamburger/dropdown menu toevoegen |
| Tester ziet geen info pagina | Ernst is hoog | Een info pagina toevoegen | Een info pagina toevoegen |


### Conclusie en gemaakte keuzes

<!-- Welke eisen (E-codes) zijn aangepast of aangescherpt op basis van deze ronde? -->
E2
E3
E7

---

## Testronde 2: live app op echte telefoons

**Datum:** <!-- -->
**URL:** <!-- live Plesk-URL -->
**Afgenomen door:** <!-- -->
**Netwerk-throttling gecontroleerd in Chrome DevTools:** ja / nee

### Proefpersonen (5–6, extern)

| # | Leeftijd / achtergrond | Telefoon + browser | Extern? |
| --- | --- | --- | --- |
| P1 |  |  | ja |

### Resultaten per scenario

| Scenario | Geslaagd? | Tijd | Observaties |
| --- | --- | --- | --- |
| T1 |  |  |  |

### Bevindingen, triage en verbeteringen

| Bevinding | Prioriteit | Verbetering in code | Issue / PR |
| --- | --- | --- | --- |
|  |  |  |  |

### Conclusie

<!-- Wat is er aantoonbaar beter geworden tussen Testronde 1 en 2? -->
