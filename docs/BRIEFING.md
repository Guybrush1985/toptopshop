# toptop.shop – Briefing & Grundsatzentscheidungen

Dieses Dokument ist die verbindliche Grundlage für alle Arbeiten an toptop.shop. Es fasst das Website-Briefing
und alle seither getroffenen Entscheidungen zusammen. Bei Widersprüchen gilt die jüngste Entscheidung
in Abschnitt „Entscheidungen & Erfahrungen“.

Betreiber: TanMeOn GmbH (Jan Rosenbrock), Domain: https://toptop.shop, Hosting: IONOS Deploy Now.

---

## 1. Positionierung

**„The shortcut to the best products.“ – Die Abkürzung zu den besten Produkten.**

toptop.shop ist eine kuratierte Empfehlungsplattform, kein klassischer Shop. **In jeder Kategorie werden die
Top 3 Produkte präsentiert:** beste Gesamtwahl, bestes Preis-Leistungs-Verhältnis, Premium-Wahl (Rollen dürfen
je Kategorie sinnvoll angepasst werden, z. B. „Beste Wahl für empfindliche Haut“, „Beste Wahl als Dreirad“).

Der Nutzer soll in Sekunden verstehen: *Was sind die besten Produkte – und welches passt zu mir?*

- Design vermittelt: Premium · Vertrauen · Klarheit · Technologie
- Content vermittelt: Expertise · Tiefe · Aktualität · Suchrelevanz
- Technik vermittelt: Geschwindigkeit · Skalierbarkeit · Struktur

## 2. Zwei Ebenen jeder Seite

1. **User Experience (oben):** „Zeig mir die besten drei Produkte.“ – schnell, visuell, hochwertig.
   Apple × Premium Editorial × modernes Digital Product. Kein Standard-Affiliate-Look, kein WordPress-Look.
2. **Search Experience (unten):** „Gib mir alles für eine fundierte Entscheidung.“ – ausführlich, strukturiert,
   semantisch. Gestaltet als hochwertiges Magazin, nicht als SEO-Textwand. Es soll sich anfühlen wie
   „Jetzt bekomme ich die ausführliche Beratung dazu“, nicht wie „Jetzt kommt der SEO-Teil“.

## 3. Informationsarchitektur

Home → Bereiche (z. B. Bräunung, Lastenräder, später Elektronik, Haushalt, Garten, Familie, Sport, Reisen …)
→ Kategorie-Landingpages mit flacher URL (`/beste-staubsauger/`, `/bestes-lastenrad-fuer-2-kinder/`).

Jede neue Kategorie entsteht aus dem standardisierten Content-Modell (`src/content/README.md`) –
**keine Kategorie wird individuell programmiert.**

## 4. Aufbau einer Kategorie-Seite (verbindlich)

```
HERO          H1 („Die 3 besten X 2026“), kurze Einordnung, Aktualisierungsdatum,
              „Kurz gesagt“: direkte Antwort mit den 3 Produkten (verlinkt)
TOP 3         Editorial Ranking (01 — BESTE GESAMTWAHL …): Bild, Begründung, Bewertung,
              Eigenschaften, Preisklasse, Vor-/Nachteile, CTA
VERGLEICH     Tabelle inkl. „Jetzt kaufen“-Zeile
REDAKTION     „Welche X sind die besten?“ (answer-first), Bewertungsgrafik mit Kauf-Buttons
KAUFKRITERIEN „Worauf sollte man beim Kauf achten?“
ZIELGRUPPEN   „Welches X passt zu wem?“
TOP 5         anderer Suchintent als die Top 3 (z. B. „für das Gesicht“, „nach Bauform“)
KAUFBERATUNG  Anleitung / Sicherheit / Praxis, zweite Infografik
FAQ           mind. 5 echte Suchfragen, Antwort beginnt mit der direkten Antwort
METHODIK      Kriterien mit Gewichtung, Quellen
VERWANDTES    kontextbezogene interne Links (keine Linkfarm)
```

Mindestumfang je Kategorie: **≥ 1.000 Wörter** (nicht künstlich auffüllen), **≥ 3 Hauptabschnitte**,
**≥ 3 Zwischenüberschriften**, **2 Bilder**, **≥ 5 FAQs**, **1 Top-5-Liste**. Der Build prüft das.

## 5. SEO, GEO & Technik

- Optimiert für Google, AI Overviews, ChatGPT, Gemini, Perplexity, Claude, Copilot: klare, zitierfähige
  Antworten direkt unter jeder Frage-Überschrift, keine langen Einleitungen.
- Semantisches Content-Netz je Bereich (Topical Authority), kontextuelle interne Verlinkung.
- Technisch: saubere URLs, eine H1, korrekte Hierarchie, Meta Title (≤ 65 Zeichen) & Description (≤ 165),
  Canonical, XML-Sitemap, robots.txt, Open Graph (eigene Vorschaubilder), Breadcrumbs, strukturierte Daten
  (`Article`, `ItemList` mit `Product`/`Review`, `FAQPage`, `BreadcrumbList`, `Organization`, `WebSite`).
- Strukturierte Daten nur mit wahren Inhalten – **keine erfundenen `AggregateRating`s**.
- Bilder: sprechende Dateinamen, Alt-Text, Bildunterschrift, Lazy Loading, feste Maße.
- Performance > Animation > Features: vorgerenderte Seiten, kein JavaScript, Critical CSS, selbst gehostete
  Schriften, keine Third-Party-Skripte.
- Sichtbares „Zuletzt aktualisiert“; Rankings und Redaktion sind getrennt aktualisierbar.

## 6. Content-Qualität

- Kein generischer KI-SEO-Content. Jede Seite muss die Entscheidung tatsächlich erleichtern: konkrete
  Vergleiche, nachvollziehbare Kriterien, Vor-/Nachteile, Zielgruppen, Szenarien, Alternativen, klare Empfehlung.
- **Nur belegbare Aussagen.** Herstellerangaben als solche kennzeichnen; Testergebnisse nur mit Institut und
  Ausgabe (Stiftung Warentest, Öko-Test, ADAC …). Keine eigenen Labortests behaupten.
- Bewertungen sind redaktionelle Einschätzungen: 4 gewichtete Kriterien (Summe 1), Skala 0–10,
  Platz 1 hat die höchste Gesamtnote.
- Gesundheits- und Sicherheitsthemen zurückhaltend formulieren, auf Fachleute verweisen, Rechtslage nennen.
- Produkte mit Rückrufen/Verkaufsstopps nicht empfehlen und darauf hinweisen (Beispiel: Babboe).

## 7. Monetarisierung

- **Bezugsquellen: ausschließlich Amazon (Partner-Tag `toptopshop-21`) oder Händler im Awin-Netzwerk
  (Publisher-ID `3117711`).**
- **Priorität (Nutzer-Anweisung):** 1. Amazon, wann immer das Produkt dort eindeutig erhältlich ist –
  2. sonst Awin-Händler, bei denen bereits eine Freischaltung besteht – 3. neue Awin-Händler nur nach
  Rückfrage beim Nutzer (mit Bewerbungstext) oder ein gleichwertiges Produkt aus 1./2. wählen.
- Für jedes Amazon-Produkt die exakte amazon.de-ASIN recherchieren (Regeln in `CLAUDE.md`).
- Awin-Händler stehen in `src/site.mjs`; neue Händler nur mit aktivem Awin-Programm.
- Affiliate-Links überall dort, wo Produkte genannt werden: Produktkarte, „Kurz gesagt“,
  Vergleichstabelle („Jetzt kaufen“), unter der Bewertungsgrafik, Top 5, Fließtext (`produkt:N`).
- Kennzeichnung: `*` + `rel="sponsored nofollow"`, Werbehinweis oben und im Footer.
- **Keine festen Preise** (Amazon-Richtlinien) – Preisklassen sind erlaubt; keine Amazon-Produktbilder.

## 8. Design

- Farben: `#253D2C` (Waldgrün, Hero/Footer), `#2E6F40` (Grün, CTAs/Links), `#68BA7F` (Blattgrün, Akzente),
  `#CFFFDC` (Mint). Hintergrund `#F6FBF7`, Text `#17251B`.
- Schriften: Fraunces (Überschriften), Inter (Text) – selbst gehostet.
- Logo: `src/static/logo.svg` (Original). Auf dunklen Flächen: Mint-Marke mit dunklem T, heller Schriftzug.
- Produktbilder: bis echte Fotos vorliegen, gekennzeichnete Symbolbilder (Flaschen, Tuben, Fahrräder).
- Kategorien mit „Wer fährt mit?“-Logik (z. B. Lastenräder) zeigen ein Personen-Piktogramm (`riders`).

## 9. Recht

- Impressum (DDG, MStV) und Datenschutz liegen in `src/content/legal/`. Neue Partnernetzwerke, Tracking oder
  externe Einbindungen erfordern eine Anpassung der Datenschutzerklärung **vor** dem Livegang.
- Keine externen Ressourcen laden (Schriften, Bilder, Skripte von Dritten), da die Datenschutzerklärung das
  zusichert – Bilder immer selbst hosten.

## 10. Entscheidungen & Erfahrungen (laufend ergänzen)

- 2026-10-07: Tech-Stack: eigener Static-Site-Generator (`build.mjs`), Deploy über IONOS Deploy Now (`dist/`).
- 2026-10-07: Bereich Bräunung: Selbstbräuner, Bräunungsöle mit LSF, After-Sun. Durchbräunende Bademode und
  Gesichtsbräuner zurückgestellt – keine belastbaren Produkte bei Amazon/Awin.
- 2026-10-07: Bereich Lastenräder: 1/2/3 Kinder. Amazon führt keine echten Kinder-Lastenräder → Awin-Händler
  RADWELT-Shop (15088), Fahrradlagerverkauf (39644, aus Tracking-Link abgeleitet – im Awin-Verzeichnis prüfen),
  fahrrad24 (13691). Fahrrad XXL, fahrrad.de, bike24 sind nicht auf Awin.
- 2026-10-07: Kinderhelme nicht als Top 5 genutzt – im Stiftung-Warentest-Test 04/2026 kein Helm „gut“.
- 2026-10-07: Freie Fotos der konkreten Modelle gibt es nicht; geplant sind Bilder aus dem Awin-Produktfeed
  (Programmbedingungen prüfen), selbst gehostet.
- 2026-10-07: Bezugsquellen-Priorität festgelegt: Amazon vor bestehenden Awin-Händlern vor neuen Awin-Händlern
  (neue nur nach Rückfrage).
- 2026-10-07: Awin-API-Token als Network Secret für `api.awin.com` hinterlegt (nur lesend nutzen).
  Vor neuen Awin-Produkten Freischaltungsstatus prüfen; Programme ohne Freischaltung dem Nutzer melden
  und Bewerbungstext vorschlagen. Bewerbungen schickt der Nutzer selbst ab.
- 2026-10-07: Bereich Krisenvorsorge mit 6 Unterbereichen und 23 Kategorien. Auf Wunsch des Nutzers erstmals
  verschachtelte URLs: `/krisenvorsorge/<unterbereich>/<kategorie>/` (Feld `group` in der Kategorie, Unterbereiche
  unter `areas[].groups` in `src/site.mjs`, eigene Unterbereichsseiten). Flache URLs der übrigen Bereiche bleiben.
- 2026-10-07: Awin-API meldet keine aktive Freischaltung (alle 4 Programme `pending`), daher Krisenvorsorge
  vollständig über Amazon. Passende Awin-Programme (nicht beworben): EcoFlow 51793, Anker Solix 32623,
  Anker 30691, BLUETTI 32267, Jackery 30415, Levoit 112902, NordVPN 9399, Bergfreunde 14102, Conrad 11354.
- 2026-10-07: Kategorien mit gemischten Produktarten (z. B. Wärme/Kochen/CO-Melder, Erste Hilfe/Brandschutz)
  zeigen in den Top 3 je Aufgabe ein Produkt mit Rollen-Label statt drei gleichartiger Produkte.
- 2026-10-07: Schutzraum-Anbieter sind weder bei Amazon noch bei Awin – Top 5 als neutrale Anbieterübersicht
  (Feld `where`, kein Link, keine Provision); Top 3 sind Ausrüstung für jeden Schutzraum.
- 2026-10-07: test.de, bbk.bund.de und Herstellerseiten sind aus der Arbeitsumgebung nicht abrufbar; Testergebnisse
  stammen teils aus Sekundärquellen und sind im Text als „laut Berichten“ gekennzeichnet.
- 2026-10-08: Vier neue Bereiche mit 43 Kategorien: Tennis-Ballwand (6), Home-Office (10), Private Sportanlagen
  (11, vor allem Premium mit 1–2 günstigen Einstiegsvarianten je Seite) und Gaming-Room (16). URLs flach (`/slug/`).
- 2026-10-08: Nutzer hat für diese Bereiche keine Awin-Freischaltung → ausschließlich Amazon-ASINs. Produkte,
  die es nur beim Hersteller oder Fachhandel gibt (Sportkunstrasen, Court-Systeme, Padel-Courts, echte Flipper),
  stehen in der Top 5 mit `where` ohne Link. Passende Awin-Programme hat der Nutzer zur Bewerbung erhalten.
- 2026-10-08: Retro-/Arcade-Geräte nur mit offiziell lizenzierten Spielen (Arcade1Up, AtGames, Evercade, Atari);
  keine Geräte mit vorinstallierten ROM-Sammlungen.
- 2026-10-08: Footer listet Bereiche statt aller Kategorien; Startseite zeigt je Bereich zwei Ratgeber. Mobile
  Hauptnavigation ist eine einzeilige, scrollbare Leiste (aktiver Bereich wird per Mini-Skript sichtbar gescrollt).
- 2026-10-08: Zwei neue Bereiche mit 20 Kategorien aus der CSV `toptop-kinder-spielplatz-v3.csv`: Kinder-Spielplatz
  (Gruppen Indoor 8 / Outdoor 6, URLs `/kinder-spielplatz/<gruppe>/<slug>/`) und Spielzimmer (6, flach). Altersgruppen
  der CSV sind keine eigenen Seiten, sondern Abschnitte; doppelte CSV-Zeilen (Noah-Rutsche) nur einmal.
- 2026-10-08: Elastische Schaukeltücher (zum Spannen zwischen Wand/Türrahmen) empfehlen wir nicht (NL-Verbot 04/2023,
  Rückrufe); die Seite `/kinder-spielplatz/indoor/schaukeltuch/` empfiehlt Hängesitze und Hängehöhlen mit Warnabschnitt.
- 2026-10-08: Kippschutz ausführlich nur auf `/kinderschrank/#aufstellen-sichern`; Bücherregal und Sideboard verlinken
  dorthin. ASINs, die sich per Suche nicht eindeutig bestätigen lassen, bleiben weg (nur `query`).
- 2026-10-08: Neuer Bereich „LEGO® ausstellen“ (`/lego-sammler/`, URLs flach) mit 6 Kategorien: Vitrinen für Sets, Minifiguren-
  Vitrinen, Speed-Champions-Wandrahmen, Technic-Vitrinen, Speed-Champions-Vitrinen, LED-Lichtsets. Auf Wunsch des Nutzers
  ausschließlich Produkte von BrickZoneHub (Awin 121692, Status `joined`, britischer Shop, Preise in GBP, liefert laut FAQ nach
  Deutschland). BrickZoneHub-Ware gibt es nicht bei Amazon. Regale führt BrickZoneHub nicht – daher keine Regal-Seite.
  brickzonehub.co.uk ist aus der Arbeitsumgebung nicht abrufbar; Produktdaten stammen aus der Websuche (Shop-Seiten) und
  den Brick-Fanatics-Reviews. LEGO-Markenhinweis („nicht von LEGO gesponsert oder autorisiert“) auf der Bereichsseite.
- 2026-10-08: Neuer Bereich Pickleball (flache URLs): Schläger, Bälle, Netze – ausschließlich Amazon-ASINs. Die bestehende
  Seite `/padel-pickleball/` bleibt bei der Court-Planung im Garten (Netz + Linien, Padel-Court) und verlinkt auf den Bereich.
- 2026-10-08: Neuer Bereich Garten & Grundstück (gemeinsam mit Laubbläsern). Kategorie `/elektrische-schneefraese/`:
  Top 3 nur Akku-Geräte (einstufig, für Pflaster/Asphalt), Top 5 deckt Kabel, Benzin (zweistufig) und Schneewanne ab.
  Unabhängige Labortests für Schneefräsen gibt es nicht; Einordnung nach Herstellerangaben, Hinweis in der Methodik.
- 2026-10-08: Neuer Bereich Garten & Grundstück (`/garten-grundstueck/`, flache URLs) für Laubbläser und Schneeräumgeräte.
  Laubbläser nur Akku-Modelle in den Top 3; Laubsauger mit Häcksler in der Top 5 mit Hinweis auf Kleintiere (NABU).
  Ruhezeiten nach § 7 der 32. BImSchV im Text. Kein bestätigter aktueller Stiftung-Warentest-Test → keine Testnoten.
- 2026-10-13: Passwortgeschütztes Lerntraining „Nachhaltigkeits-Kompass“ für Lisa unter `/train/` (kein Teil des
  Empfehlungsportals, nicht verlinkt, `noindex` und `Disallow: /train/`). Weil das Repository öffentlich ist, liegen
  Quellen und Passwort **nicht** im Repo: Die Quellen stehen im git-ignorierten Ordner `train-src/`, `scripts/train.mjs`
  verschlüsselt sie (PBKDF2 + AES-GCM) nach `src/static/train/index.html`. Bearbeiten: `TRAIN_PASSWORD=… node
  scripts/train.mjs unpack`, ändern, `… build`, dann `node build.mjs`. Das Passwort kennt der Nutzer. Der Fortschritt
  liegt nur im Local Storage des Browsers; Datenschutzerklärung um Abschnitt `#training` ergänzt.
- 2026-10-15: Neue Unterseite **MyShotCoach** unter `/myshotcoach/` (eigenständige Plattform, kein Teil des
  Empfehlungsportals): Marktplatz, auf dem Spieler:innen ein Video eines Schlags hochladen und lizenzierte Coaches
  (Tennis, Padel, Tischtennis, Pickleball) Feedback geben; Provision 25 % (Ex-Profis 20 %). Liegt komplett in
  `src/static/myshotcoach/` (React + htm, selbst gehostet, keine externen Ressourcen, `noindex`). Aktuell **Vorschau**:
  keine Verträge, keine Zahlungen, keine Uploads, alle Coach-Profile und Bewertungen als „Beispiel“ gekennzeichnet.
  Echt ist nur die Coach-Bewerbung per `mailto:` an info@tanmeon.de (Deploy Now führt kein PHP aus). Vor echten
  Konten, Uploads oder Zahlungen: Datenschutzerklärung, AGB, Widerrufsbelehrung und Plattformpflichten nachziehen.
- 2026-10-16: MyShotCoach umgebaut (Wunsch des Nutzers): nur **Video-Antworten** vom Coach, kein schriftliches
  Feedback. Preise pro Schlag inkl. MwSt.: 9,99 € (C-Trainer/Übungsleiter), 19 € (B-Trainer), 29 € (A-Trainer);
  Coaches bekommen 75 %. Ex-Profis nur als „Premium, bald“ ohne Preis. Design ruhiger und sportlicher (eine Schrift:
  Archivo, Tinte plus Akzent Ballgelb, Court-Szenen statt Comic-Elementen). Coaches haben einen **eigenen Bereich**
  unter `/myshotcoach/coach/` (Landingpage, Registrierung, Login, Dashboard); die Registrierung ist echt und läuft
  per `mailto:` an info@tanmeon.de. Code: `assets/core.js` (gemeinsam), `assets/player.js`, `assets/coach.js`.
- 2026-10-16: Neue Unterseite **Thirsty** unter `/thirsty/` (eigenständige Plattform, kein Teil des
  Empfehlungsportals): Restaurants schreiben Early-Bird-Plätze für die erste Stunde nach Öffnung aus (z. B. 8 Plätze,
  50 % auf die Karte + Gratisgetränk), Gäste buchen, checken per QR-Code ein und zahlen im Restaurant. Konzept:
  https://claude.ai/code/artifact/66454646-8209-4897-967b-aa839813e4c8. Quellcode in `thirsty/` (Next.js, statischer
  Export mit `basePath: "/thirsty"`); `cd thirsty && npm run site` baut und kopiert nach `src/static/thirsty/`, danach
  `node build.mjs`. Aktuell **Vorschau**: alle Daten nur im Local Storage des Browsers, Beispiel-Restaurants
  gekennzeichnet, Demo-Konten `gast@thirsty.test` / `wirt@thirsty.test` (Passwort `thirsty123`), `noindex`, eigenes
  Impressum/Datenschutz/Hinweise. Für echte Buchungen braucht es eine Datenbank (Vorschlag: Supabase, EU); dann
  `src/lib/store.ts` und `src/lib/actions.ts` auf die Datenbank umstellen und Datenschutz, AGB, Plattformpflichten ergänzen.
- 2026-10-16: Thirsty heißt jetzt **Firsty** (Mix aus „first“ und „thirsty“) und liegt unter `/firsty/`; `/thirsty/`
  leitet per 301 weiter (`src/static/.htaccess`). Der Quellcode bleibt im Ordner `thirsty/`, `npm run site` kopiert nach
  `src/static/firsty/`. Live mit Supabase (`thirsty/.env.production`). Design: dunkel, laut (Anton, Lime/Orange/Pink),
  Stadtkarte mit Angebots-Pins. Angebotsarten: Gratis-Getränk, Gratis-Dessert, 25/50/75 % auf alles. Beispiel-Restaurants
  in Hamburg, Berlin, Bremen, München, Köln, Frankfurt, Düsseldorf, Stuttgart und Leipzig.
- 2026-11-02: Firsty heißt jetzt **earlybird.eat** (Rosi), immer klein geschrieben, Logo „earlybird●eat“ mit Lime-Punkt.
  Umbenannt sind sichtbare Texte, Metadaten, App-Name, Icon („e.“) und Splash. Technische Kennungen bleiben vorerst `firsty`:
  Subdomain firsty.toptop.shop, Ordner `src/static/firsty-site/`, App-ID `de.tanmeon.firsty`, Link-Schema `firsty://`,
  Secrets `FIRSTY_*`, Supabase-Projekt „Firsty.app“. `.eat` ist keine frei registrierbare Domainendung.
- 2026-10-16: MyShotCoach (Rosi): **erst nur Tennis**, andere Sportarten später. Preise „ab 9 € pro Einschätzung“
  (C 9 €, B 19 €, A 29 €). Ex-Profis als eigene Stufe P, nur über „Coach selbst wählen“ buchbar, vorläufig 49 €
  (Platzhalter, nicht von Rosi bestätigt). Hero: Handy auf Stativ filmt die Vorhand, Umgebung unscharf. Schlag-Icons
  mit Person. Filmanleitung: rundherum, je 5 Schläge von der Seite, von hinten, von der anderen Seite (max. 2 Min.).
  Bezahlen geplant mit PayPal, Apple Pay, Google Pay, Kreditkarte und aufladbarem Guthaben; automatische Erstattung,
  wenn kein Coach annimmt. In der Vorschau alles nur Demo.
- 2026-10-16: MyShotCoach-Coach-Konten echt: eigenes Supabase-Projekt „OnlineTennisCoach“ (`htibyxvxryraooarkwjg`, EU/Irland),
  Tabelle `coaches` (Anlage per Trigger aus den Signup-Metadaten, Status `missing_proof` → `in_review` beim Nachweis-Upload,
  `live`/`rejected` setzt nur das Team), privater Bucket `coach-files`. Client ohne Bibliothek in `assets/api.js`,
  Sitzung nur im Arbeitsspeicher. Datenschutz Abschnitt 6 entsprechend angepasst.
- 2026-10-16: MyShotCoach-Registrierung: Stadt und Heimverein als Suchfelder (lokale Dateien `assets/data-orte.json`
  aus npm `german-zip-codes`, MIT; Vereine in Supabase-Tabelle `clubs` aus OpenStreetMap, ODbL, ca. 2.400 Einträge,
  NRW/Niedersachsen/Sachsen fehlen noch wegen überlasteter Overpass-Server; freie Eingabe bleibt möglich).
  Nachweis „Jetzt hochladen“ oder „Später nachreichen“ (Profil bleibt offline, rot markiert). Link „Noch kein Trainer?“
  zu trainer.tennis.de. KI-Vorprüfung der Nachweise per Edge Function `check-proof` (Quelle in `supabase/functions/`,
  Anthropic API, Ergebnis in `coaches.ai_check`); Freischaltung bleibt Handarbeit. Braucht Secret `ANTHROPIC_API_KEY`.
  Neues Logo: Handy hochkant mit Schläger, gelber Ball oben rechts.
- 2026-10-16: Umbenennung (Rosi): MyShotCoach heißt jetzt **tennistrainer.app**, Claim „Dein Online Tennistrainer“.
  Dateien bleiben im Ordner `src/static/myshotcoach/` (inkl. App-Vorschau `app/`). Die Domain tennistrainer.app wird
  per `.htaccess`-Rewrite (Host-Abfrage) auf diesen Ordner gelegt; Deploy wie bisher per Push auf `main` (IONOS Deploy Now).
  Rosi muss die Domain im Deploy-Now-Projekt hinzufügen. Impressum/Datenschutz überarbeitet (Empfänger, Speicherdauer, Art. 22).
- 2026-10-16 15:10: tennistrainer.app läuft im eigenen Repo Guybrush1985/tennistrainer (eigenes Deploy-Now-Projekt). `src/static/myshotcoach/` entfernt, /myshotcoach/* leitet per 301 auf tennistrainer.app um.
- 2026-10-16: **I'm Feeling It** (Rosi) liegt unter `/vibe/`: ein Knopf meldet „I'm feeling it“ mit Standort, eine
  Live-Weltkarte pulsiert, wo viele es fühlen, dazu Rankings nach Stadt, Land, Kontinent und Welt. Quellcode im eigenen
  Repo github.com/Guybrush1985/vibe (Next.js, statischer Export mit `basePath: "/vibe"`); dort `npm run toptop`
  (mit `TOPTOP_DIR` auf diesen Checkout), danach hier `node build.mjs`. Daten in Supabase-Projekt Firsty.app, eigenes
  Schema `vibe`, Zugriff nur über die Funktionen `vibe_feel` und `vibe_live_feelings`. Demo-Daten sind beigemischt und
  gekennzeichnet. `noindex` per `src/static/vibe/.htaccess`.
- 2026-10-18: **Werbung lohnt sich** (Rosi) unter `/werbunglohntsich/`: Nutzer schauen Spots (15/30/60 s), beantworten
  3 Fragen (zufällig aus einem Pool, Antworten gemischt) und bekommen nur bei 3/3 Punkte (1 Punkt = 0,1 Cent; 25/40/70 Punkte),
  Werbetreibende zahlen 0,06/0,10/0,18 € pro verifiziertem View (Business Case:
  https://claude.ai/code/artifact/b181ebe0-c1b3-4b17-9bbc-8424a7fafdfe). Einlösen ab 5.000 Punkten als Gutschein oder Spende,
  Tageslimit 20 Spots, ab 18. Vanilla-JS ohne Build in `src/static/werbunglohntsich/` (eigenes Design: Bricolage Grotesque +
  Inter, Ink/Creme/Lime/Signalrot, Parallax). Daten im Supabase-Projekt Firsty.app, eigenes Schema `wls` mit eigenen Konten
  (nicht Supabase Auth), Zugriff nur über `public.wls_*`-Funktionen (Quelle `supabase/werbunglohntsich/schema.sql`); Uploads
  über Edge Function `wls-upload` in den Bucket `wls-spots`. Admins in Tabelle `wls.admins` (E-Mail). Pilotphase: 5 Demo-Spots
  fiktiver Marken (`scripts/werbunglohntsich-spots.mjs`), die nur Demo-Punkte geben. Abrechnung mit Werbetreibenden per Rechnung,
  Freischaltung und Gutschein-Versand von Hand im Admin-Bereich. Datenschutz Abschnitt 5 ergänzt.
  Spots laufen als Endlos-Feed zum Wischen (wie Shorts/Reels, Hochformat 9:16); nach jedem Spot kommen die 3 Fragen,
  solange ist das Wischen gesperrt. Weiterwischen während des Spots = überspringen ohne Punkte und ohne Sperre
  (Tageslimit und 24-h-Sperre zählen erst, wenn die Fragen erreicht wurden).
  2026-10-27: auf Rosis Wunsch offline genommen; Code liegt in `werbunglohntsich/app/` und läuft nur lokal
  (Anleitung `werbunglohntsich/README.md`), `/werbunglohntsich/` leitet auf die Startseite um.
- 2026-10-18: **Wo bist du?** (Rosi) unter `/wobistdu/`: Freunde antippen (auch mehrere), großer „Wo bist du?“-Knopf;
  der Gefragte teilt genau oder ungefähr (≈1 km), einmalig (1 Std sichtbar) oder live 15/60 Min, oder sagt per fertigem
  Button ab. Messenger nur mit fertigen Buttons (keine Freitexte): Reaktionen, „Wie lange brauchst du noch?“ mit
  ETA-Antworten, „Und du?“, Standort senden. Extras: vertraute Kontakte (antworten automatisch, wenn die App offen ist),
  stumm, blockieren (Blockierte merken nichts), Einladungslink, Testkontakt „Toni“ (Bot im Backend, antwortet sofort).
  Testversion als Web-App (Vanilla-JS, Leaflet 1.9.4 selbst gehostet, OSM-Kacheln, Nominatim für Adressen) in
  `src/static/wobistdu/`; später native Apps für iOS/Android. Anmeldung ohne Passwort per SMS-Code (2026-10-20, Rosi): Edge
  Function `wbd-sms` mit Twilio Verify (Secrets `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_VERIFY_SID`),
  Limits 5 Codes/Nummer/Stunde und 300/Tag. Ohne Secrets bietet die Seite einen Testzugang mit E-Mail + Passwort;
  Handynummern gibt es nur bestätigt per SMS. Apple und Google folgen mit der App. Daten im Supabase-Projekt Firsty.app, Schema `wbd`, Zugriff nur über
  `public.wbd_*` (Quelle `supabase/wobistdu/schema.sql`); Koordinaten werden nach Ablauf/Beenden auf null gesetzt.
  Abgleich per Polling alle 3 s; Hinweise per Browser-Notification nur bei offenem Tab. Datenschutz Abschnitt 5 ergänzt.
  Antworten auf einen geteilten Standort (2026-10-26, Rosi): kein erneutes „Wo bist du?“, sondern 👍/❤️, „Bin auf dem
  Weg“, „Kommst du zu mir?“ (öffnet danach das Teilen des eigenen Standorts) und ein großer Button „Meinen Standort teilen“.
  Wer „Bin auf dem Weg“ gesagt hat, bekommt keine Fragen mehr angeboten, sondern „Noch 5/10/15 Min“, „Bin gleich da!“ und
  „Live-Standort teilen“. Jedes Menü hat ein X zum Schließen; der Wo-bist-du-Button ist rund und pulsiert (2026-10-26, Rosi).
- 2026-10-08: Agententeam für den Ausbau: Orchestrator (Skill `/kategorie-pipeline`) steuert Trend-Scout, Strukturierer,
  Produkt-Rechercheur, Illustrator, Redakteur und Prüfer (`.claude/agents/`). Der Nutzer spricht nur mit dem
  Orchestrator; Freigaben bei Nischenauswahl, neuen Awin-Händlern und Merge. Nischen gern aus Sport/Kinder/Familie,
  **keine Preisschwelle, aber Fokus auf Produktqualität**. Ergebnis bleibt im heutigen Seitenformat (Symbolbilder,
  `scores`/`steps`). Recherche-Dateien werden in `research/` als Quellenarchiv mit eingecheckt.
- 2026-10-18: Tägliche Routine (Rosi): Das Agententeam baut jeden Tag autonom bis zu 5 neue Kategorien
  (Skill `/kategorie-pipeline`, Abschnitt „Autonomer Modus“) und legt dafür einen PR an. **Live geht nichts ohne
  Rosis Merge.** Nischen wählt der Scout selbst; neue Awin-Händler nur als offener Punkt im PR.
- 2026-10-19: Kategorie **Kinderlenkschlitten** (Rosi: „alle von Amazon, viel Fokus auf SEO“) unter
  `/kinder-spielplatz/outdoor/kinderlenkschlitten/` – mangels eigenem Winterbereich im Outdoor-Unterbereich, Slug exakt nach
  Rosis Suchbegriff. Ausschließlich Amazon-ASINs. Neues Symbolbild `visual.kind: "sled"`. Letzter Stiftung-Warentest-Schlittentest
  ist von 12/2013, daher vor allem Herstellerangaben; bei widersprüchlichen Händlerwerten (Alter, Maximallast) gilt die vorsichtigere.
- 2026-10-21: Neuer Bereich **Darts zu Hause** (`/darts/`, flache URLs) aus dem täglichen Lauf: Steeldart-Scheiben, Dartscheiben-
  Beleuchtung, Dart-Autoscoring, Dartboard-Kabinette, Dartmatten – ausschließlich Amazon. `/dartautomaten/` (E-Dart) bleibt im
  Gaming-Room und verlinkt auf den Bereich. Unabhängige Tests für Dart-Zubehör gibt es nicht; Regelmaße (1,73 m / 2,37 m) stehen
  ausführlich nur auf `/beste-steeldart-scheibe/`, die anderen Seiten verlinken dorthin. Bereichsseiten ohne Unterbereiche zeigen
  seitdem alle Kategorien (vorher nur zwei).
- 2026-10-24: **Sim-Racing-Ausbau** im Gaming-Room (täglicher Lauf, flache URLs ohne Gruppe): Direct-Drive-Lenkrad, Sim-Racing-Pedale,
  Shifter, Handbremse, Bass-Shaker – ausschließlich Amazon. Kombigeräte Shifter + Handbremse (Logitech RS, Thrustmaster TSS) stehen nur
  auf `/beste-sim-racing-handbremse/`, der TH8A nur auf `/bester-sim-racing-shifter/`. Pedale aus Lenkrad-Bundles zählen zur
  Direct-Drive-Seite; `/sim-racing-cockpits/` bleibt für Rahmen/Sitze zuständig. Kompatibilität (PC/PS5/Xbox, Hersteller-System) ist auf
  allen fünf Seiten Kernkriterium mit eigener Tabelle; widersprüchliche Herstellerangaben werden als solche benannt. Neue Symbolbilder
  `ddwheel`, `racepedals`, `shifter`, `handbrake`, `bassshaker`.
