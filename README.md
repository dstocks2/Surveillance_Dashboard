# Surveillance Dashboard

Single-file HTML-webapplicatie voor de beveiliging van **UMC Utrecht**: diensten beheren, beveiligingsrondes loggen en live samenwerken over meerdere apparaten (iPads, iPhones, desktops). Draait op 6–7 gelijktijdige sessies en synchroniseert live via Firebase Realtime Database.

**Actuele versie:** v3.93.5 (24 december 2026). De versie in de code (`APP_VERSION` in `index.html`) is leidend.

## Functionaliteit

- **Registratie**: beveiligingsrondes starten en retour melden, alleen of als groep, met notities.
- **Planning**: dagplanning, wat nu aan de beurt is, en geplande werkzaamheden.
- **Overzicht**: lopende rondes, afgeronde rondes en tijdlijn, live op alle apparaten.
- **Op dienst**: wie er dienst heeft, met tijdelijke rol, post, diensttelefoon, sleutelbos en bodycam.
- **Statistieken**: aantallen, dekking, heatmap, risicotijdlijn en rapport. Een ronde die collega's samen lopen telt als één ronde.
- **Instellingen**: beheer van medewerkers, rondes, dagplanning, dagdelen, posten, middelen, plattegronden en gedrag (alleen beheer).

## Techniek

- **Frontend:** Vanilla HTML/CSS/JS in één bestand, geen externe libraries behalve de Firebase SDK (13.5.1).
- **Backend:** Firebase Realtime Database (`europe-west1`).
- **Auth:** Email/password met gedeeld dienst-account. Vier accounttypes: dienst (bewakers), statistieken, applicatiebeheerder en systeembeheerder.
- **Hosting:** GitHub Pages — `dstocks2.github.io/Surveillance_Dashboard/`. Productie = `index.html`, test = `test.html`.

## Architectuur

Twee `<script>`-blokken: een `type="module"` blok (Firebase SDK + config + auth-gate) en een niet-module blok (app-logica). Het module-script vertaalt de app-API naar het v3 id-schema via een RTDB-shim met per-item diff-writes.

**Firebase-paden:**
- `/meta`: appVersion, schemaVersion en de accountlijsten per rol
- `/config`: medewerkers, routes, routeCats, rollen, posten, dagdelen, schema, plattegronden, toestellen, sleutels, bodycams, gedrag
- `/ops`: dienst, active, log, notities, meldingen, werkzaamheden, uitgifte, toestelKoppeling
- `/presence`: aangemelde apparaten
- `/audit/log`: auditlog

## Omgevingen

- **Productie:** `index.html` op `surveillance-dashboard-bab07` (europe-west1)
- **Test:** `test.html` op `surveillance-dashboard-test`

Configs nooit wisselen tussen omgevingen. `dstocks2.github.io` moet in de Authorized Domains staan.

## Ontwikkeling

1. Elke wijziging gaat eerst naar `test.html`. `index.html` volgt pas na test op echte apparaten en akkoord.
2. Patch gericht en hoog de versie overal gelijk op: `APP_VERSION`, `#app-version-badge`, `#login-version` en `#sp-version`.
3. Draai `node --check` op alle scriptblokken en de testset op de Firebase-emulator.
4. Werk als laatste stap de CSP-hashes bij. Daarna niets meer wijzigen.
5. Wijzigen de rules, publiceer die dan vóór de HTML.

Zet nooit exports, auditlogs of namen van echte medewerkers in deze repo: hij is openbaar.

## Beveiliging

- XSS-hardening: state houdt gedecodeerde waarden, escaping op renderpunt via `escHtml()`; `safeColor()` voor hex-kleuren.
- Strikte CSP met SHA-256-hashes per script- en styleblok.
- Gevalideerde Firebase Security Rules per pad (type- en lengtechecks).

---

Enige ontwikkelaar: **Danny Stockschen** ([@dstocks2](https://github.com/dstocks2))
