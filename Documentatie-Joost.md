Project Documentatie
**Joost** · Visdeurbel · 2026

---

### week 1/2 — Visdeurbel Wereldkaart

#### Wat heb ik gedaan

##### HTML-structuur & layout

- Navbar gebouwd met branding en navigatielinks
- Pagina-header met eyebrow-tekst, grote titel en decoratieve emoji's
- Periodeknoppenbalk (week / maand) met laad-indicator
- Stats-balk met vier kaartjes: totaal events, landen, vis gespot, gesloten
- Verticale paginalayout met secties onder elkaar
- Per-land lijst als losse sectie naast de kaart

##### SVG-wereldbol (D3 + TopoJSON)

- Orthografische projectie via `d3.geoOrthographic()` voor het echte boleffect
- Radiale gradiënten voor oceaan (lichtblauw glanseffect) en een shine-overlay bovenop de bol
- Dropshadow-filter op de oceaanbol voor dieptegevoel
- Graticule (breedte- en lengtegraadlijnen) als dunne achtergrondlijnen
- TopoJSON-landkaart geladen van CDN en omgezet naar GeoJSON-features
- Landvulling, hover-darkening en outline-stroke geïmplementeerd

##### Interactie

- Muisdrag-rotatie: `mousedown` slaat beginhoek op, `mousemove` berekent delta × 0.3 gevoeligheid
- Touchscreen-ondersteuning via `touchstart` en `touchmove`
- Scroll-to-zoom via `wheel`-event, schaal begrensd tussen 150 en 800
- Auto-rotatie via `requestAnimationFrame`-lus (0.012 graden per milliseconde)
- Auto-rotatie pauzeert bij interactie, hervat na 4 seconden inactiviteit
- Reset-knop herstelt schaal en rotatie naar beginpositie
- Klikken op een land in de lijst laat de bol animeren naar dat land

##### Data laden & verwerken

- `loadData()` haalt NDJSON op en parseert elke regel afzonderlijk
- `aggregate()` groepeert events per land via ISO alpha-2 → numerieke TopoJSON-ID mapping
- Per land bijgehouden: events, uploads, dismissals, steden, vissoorten, uren, apparaattype, OS, browser
- `normalizeOS()` en `normalizeBrowser()` mappen ruwe user-agent strings naar schone categorieën
- `firstKnown()` helper slaat "unknown"/"Overig"/"onbekend" over bij topFish, topOS, topBrowser
- Periodewissel laadt nieuwe data, dimpt de bol tijdens laden, en werkt alle views atomisch bij

##### Kaartmodi in de eerste versie

| Modus         | Wat het toont                                                                   |
| ------------- | ------------------------------------------------------------------------------- |
| **Bellen**    | Proportionele cirkels (sqrt-schaal) op landcentroïden                           |
| **Upload %**  | Gradiënt voor verhouding uploadedFish / totaal                                  |
| **Taarten**   | Mini-taartdiagrammen upload vs. dismiss per land                                |
| **Lijnen**    | Great-circle lijnen van elk land naar Utrecht, dikte proportioneel aan bezoeken |
| **Apparaat**  | Taartjes desktop vs. mobiel vs. overig                                          |
| **Vis soort** | Landkleur op meest geziene vissoort                                             |
| **Tijdstip**  | Gemiddeld actief uur: nacht / ochtend / middag / avond                          |
| **OS**        | Landkleur op meest gebruikte besturingssysteem                                  |
| **Browser**   | Landkleur op meest gebruikte browser                                            |

##### Tooltip & visueel ontwerp

- Tooltip toont contextgevoelige rijen afhankelijk van de actieve modus
- `isVisible()` via dot-product om overlays aan de achterkant te verbergen
- Volledig CSS custom-properties systeem gebaseerd op het officiële Visdeurbel stijlgids
- Typografie: Bricolage Grotesque (800, koppen/knoppen) + PT Sans (body)
- Alle kleuren, spaties en radii via design tokens — geen hardgecodeerde waarden
- De losse legenda onder de kaart en de recente-events feed zijn later verwijderd om de pagina rustiger te maken

#### Tijdsindeling

| Onderdeel                           | Geschatte tijd |
| ----------------------------------- | -------------- |
| SVG-bol & D3 setup                  | ±2–3 uur       |
| Drag / zoom / touch interactie      | ±1–2 uur       |
| Data pipeline & aggregatie          | ±2–3 uur       |
| Tien kaartmodi                      | ±3–4 uur       |
| Tooltip & per-land lijst            | ±1–2 uur       |
| CSS & visuele afwerking (stijlgids) | ±2–3 uur       |
| Periodewissel & bugfixes            | ±1 uur         |
| **Totaal geschat**                  | **±12–18 uur** |

#### Wat heb ik geleerd

##### D3.js & geografische visualisatie

- `d3.geoOrthographic()` vs. andere projecties — `clipAngle: 90` snijdt de achterkant van de bol weg
- `projection.rotate([lambda, phi, gamma])` — lambda is oost-west, phi is noord-zuid kantel
- `pathGen({ type: 'Sphere' })` als oceaan-achtergrond; `geoGraticule()` voor het coördinatenraster
- SVG `<defs>` met `radialGradient` en `feDropShadow` voor diepte en glans
- `d3.scaleSqrt()` voor bubbles (perceptueel eerlijker dan lineair), `d3.scaleSequentialLog()` voor choropleth
- `d3.arc()` voor taartdiagrammen direct in SVG

##### Globe-interactie & animatie

- `requestAnimationFrame`-loop met delta-time voor vloeiende, frame-rate-onafhankelijke rotatie
- Dot-product om te bepalen of een punt aan de voorzijde van de bol zit (`isVisible`)
- Drag-sensitivity van 0.3 graden per pixel — hoger voelt chaotisch
- `event.preventDefault()` nodig op `wheel` om pagina-scroll te blokkeren
- Touch-events met `{ passive: true }` voor betere scroll-performance op mobiel

---

### week 3 — React-migratie & uitbreidingen

#### Wat heb ik gedaan

##### Migratie van vanilla HTML/JS naar React

- Volledige herschrijving van de pagina van losse HTML/CSS/JS-bestanden naar een React-component boom
- `initJoost()` imperatieve aanroep vervangen door React `useEffect` hooks
- Alle D3-logica behoudt directe DOM-mutaties via refs — D3 en React's virtual DOM mengen via `useRef` zodat D3 de SVG-elementen beheert en React de omliggende UI
- `initialized` ref voorkomt dubbele initialisatie in React StrictMode
- `useCallback` gebruikt voor `stopAutoRotate` en `runMode` om onnodige re-renders te voorkomen
- Stale closure-probleem opgelost: alle D3-event handlers (drag, wheel, animatielus) lezen uit `projRef.current` in plaats van de gesloten `proj` variabele uit de init-closure — dit was de oorzaak dat zoomen en slepen kapot gingen na wisselen van projectie

##### Projectsplitsing in componenten

- Monolithisch `Joost.jsx` opgesplitst in losse bestanden onder `src/components/world-map/`:
  | Bestand | Verantwoordelijkheid |
  |---|---|
  | `index.jsx` → `Joost.jsx` (pages) | Datalaag: laden, periodewissel, state doorgeven |
  | `GlobeMap.jsx` | SVG-canvas, D3-initialisatie, drag/zoom/rotatie, modus- en projectietabs |
  | `mapModes.js` | Eén exportfunctie per kaartmodus + `MODE_RENDERERS` dispatcher |
  | `CountryList.jsx` | Gesorteerde landenlijst met geanimeerde balken |
  | `StatsBar.jsx` | Vier stat-kaartjes met inloop-animatie |
  | `MapTooltip.jsx` | Hover-tooltip als pure React component |
  | `Nav.jsx` | Breadcrumb-navigatie |
  | `constants.js` | Alle kleuren, centroïdes, ALPHA2-mapping, moduslijst |
  | `utils.js` | `aggregate()`, `loadData()`, `flag()`, `buildTooltipRows()`, `normalizeOS()`, `normalizeBrowser()` |

- Elk kaartmodus-bestand exporteert één pure functie die een `ctx`-object ontvangt — een nieuwe modus toevoegen vereist alleen één functie en één regel in `MODE_RENDERERS`
- Entry-bestand `src/entries/joost.jsx` aangepast naar correct relatief importpad (`../pages/Joost.jsx`)
- CSS verplaatst van inline `<style>{CSS}</style>` constant naar apart `src/styles/joost.css` bestand en geïmporteerd via Vite

##### Opschoning van de kaartmodi en extra secties

- De visit-gerelateerde tabs zijn verwijderd uit de wereldkaart: `Bezoeken`, `Bezoeken+Lijnen`, `Bellen`, `Upload %`, `Taarten`, `Lijnen`, `Apparaat`, `OS` en `Browser`
- De standaardmodus is teruggebracht naar een eenvoudiger visuele staat zonder bezoekenkleurvlakken of flow-animatie
- De externe legenda onder de kaart en de losse sectie met `Recente events` zijn verwijderd
- `EventFeed.jsx` en `MapLegendSection.jsx` zijn uit de componentstructuur gehaald omdat ze niet meer gebruikt werden

##### Platte kaart (Kaart-modus)

- Projectiewissel toegevoegd: 🌍 **Bol** (`d3.geoOrthographic`) ↔ 🗺️ **Kaart** (`d3.geoNaturalEarth1`)
- `switchProjType()` vervangt de volledige projectie-instantie en herbouwt de SVG-structuur
- Op de platte kaart: slepen = verschuiven (pan), scrollen = inzoomen naar cursorpositie
- Auto-rotatie stopt bij overschakelen naar platte kaart en hervat bij terugkeer naar bol
- Fly-to animatie uitgeschakeld in platte kaart modus (geen rotatie-concept)
- Zoom op platte kaart werkt naar het cursorpunt toe: `translate` aangepast met schaalfactor

##### Oneindige horizontale scroll (tiling) op platte kaart

- Bij activeren van de platte kaart worden drie `<g class="tile-g">` groepen aangemaakt: één op offset `-worldWidth`, één op `0`, één op `+worldWidth`
- `redrawAll()` werkt elk frame de `transform` van alle tile-groepen bij zodat pannen naadloos doorloopt
- Graticule ook in drievoud getekend als `.graticule-tile` elementen
- Landvullingen na een moduswissel gespiegeld van de eerste tile naar de andere twee
- Achtergrond-rect (`#map-bg`) uitgebreid van `width=W` naar `width=12000, x=-5000` zodat het waterblauwe vlak de volledige zichtbare breedte bedekt, ook na ver pannen

##### Lay-out: per-land lijst in het kaartpaneel

- `CountryList` verplaatst van een losse sectie onder de kaart naar een rechterkolom **binnen** het kaartpaneel zelf
- Twee-kolommen lay-out: `.map-globe-col` (flex 1, neemt resterende breedte) + `.map-country-col` (vaste breedte 280px)
- Lijst toont nu alle landen gesorteerd op `uploadedFish` (in plaats van totale events, top 20)
- Rangnummer (`#1`, `#2`…) toegevoegd per rij
- Balken tonen nu alleen de upload-verhouding in plaats van upload + dismiss naast elkaar
- Lijsthoogte gebonden aan `.map-body` hoogte via `overflow: hidden` + `flex: 1` — geen witruimte, geen overloop
- `.map-body` krijgt `height: 520px` als enkelvoudige bron van waarheid voor de paneelhoogte

#### Tijdsindeling

| Onderdeel                                     | Geschatte tijd |
| --------------------------------------------- | -------------- |
| React-migratie & useEffect/useRef structuur   | ±2–3 uur       |
| Componenten opsplitsen & imports herschrijven | ±2 uur         |
| Platte kaart projectie & interactie           | ±1–2 uur       |
| Oneindige tiling & achtergrond fix            | ±2–3 uur       |
| Lay-out twee-kolommen & per-land in paneel    | ±1–2 uur       |
| CSS herschrijven & design token cleanup       | ±1 uur         |
| Stale closure bugfix (projRef)                | ±1 uur         |
| **Totaal geschat**                            | **±10–14 uur** |

#### Wat heb ik geleerd

##### React + D3 integratie

- D3 en React kunnen naast elkaar bestaan als D3 de SVG-inhoud volledig beheert via `useRef` en React de omliggende UI — nooit beide tegelijk de DOM laten muteren
- `useRef` voor waarden die D3-callbacks nodig hebben zonder re-render te triggeren (`modeRef`, `projTypeRef`, `projRef`)
- Stale closures zijn de meest voorkomende bug bij D3-in-React: event handlers die registreren tijdens `useEffect` sluiten over de initiële waarden — oplossing: altijd `ref.current` lezen in de handler zelf
- `useCallback` met lege dependency array werkt niet als de callback interne state leest — gebruik een ref als spiegel van state

##### Projectstructuur & onderhoudbaarheid

- Het opsplitsen van één 1000-regel bestand in 11 losse bestanden maakt elke verantwoordelijkheid zelfstandig testbaar
- Pure functies in `mapModes.js` (geen React, geen side-effects buiten D3) zijn eenvoudig uit te breiden zonder de component aan te raken
- `constants.js` als single source of truth voor kleuren en centroïden voorkomt inconsistentie tussen componenten

##### Geografische projecties & tiling

- `d3.geoNaturalEarth1` heeft geen `clipAngle` en projecteert de hele wereld — ideaal voor platte weergave
- Tiling vereist dat de `translate()` van de projectie nooit wordt gereset maar alleen wordt verschoven — de wereld-breedte in projectiepixels is `bounds(Sphere)[1][0] - bounds(Sphere)[0][0]`
- Zoom naar cursorpunt: nieuwe translate = `cursorPx + (oldTranslate - cursorPx) * (newScale / oldScale)`

##### Pagina omgezet naar volledig componentgebaseerde structuur

- `index.jsx` (de pagina-entry onder `components/world-map/`) vervangen door `Joost.jsx` onder `src/pages/` — de pagina volgt nu hetzelfde patroon als `Mitchell.jsx`
- Alle inline JSX-blokken uit de pagina gehaald en omgezet naar losse componenten onder `src/components/world-map/`:
  | Nieuw bestand | Wat het vervangt |
  |---|---|
  | `PageHeader.jsx` | Inline `<header className="page-header">` blok |
  | `PeriodToggle.jsx` | Inline `<div className="period-bar">` blok |
  | `MapLegendSection.jsx` | Inline legenda `<section>` blok |
  | `PageFooter.jsx` | Inline `<footer className="page-footer">` blok |
  | `useJoostData.js` | Data-fetching logica (useState + useEffect + switchPeriod) |

- `Joost.jsx` bevat nu alleen imports, de `useJoostData` hook en JSX-aanroepen naar componenten — geen inline markup meer
- Data-logica verplaatst naar een custom hook `useJoostData.js`: laadt topo + events parallel, berekent aggregaten, exporteert `switchPeriod` en alle afgeleide state als één object

##### Gedeelde navigatiebalk hersteld

- Branded `<nav className="navbar">` blok volledig verwijderd uit de pagina — enkel `<Nav current="joost" />` blijft over
- `Nav.jsx` gebruikt React Router `NavLink` met `aria-current="page"` voor actieve stijling
- Fout in `Nav.jsx` gecorrigeerd: route voor Joost stond op `/world-map` in plaats van `/joost`, waardoor de actieve staat nooit werd gezet
- `nav-shared.css` wordt geladen via `<link>` in `index.html` — één keer globaal, geldig op alle pagina's
- `.vdb-nav`-blok volledig verwijderd uit `joost.css` zodat `nav-shared.css` niet meer wordt overschreven

##### CSS scope-fix: gedeelde nav beschermd

- Globale reset in `joost.css` (`*, *::before, *::after` en `body {}`) omgezet naar `.joost-page *` en `.joost-page {}` zodat de reset alleen van toepassing is binnen de Joost-pagina
- Alle pagina-inhoud (behalve `<Nav>`) gewrapped in `<div className="joost-page">` in `Joost.jsx`
- Duplicate `:root` blok en Google Fonts `@import` verwijderd uit `joost.css` — beide al aanwezig in `visdeurbel-tokens.css` en `index.html`

##### Volledige huisstijl-conformiteit alle kleuren

- Alle hardgecodeerde hex-waarden in `joost.css`, `constants.js`, `mapModes.js` en `utils.js` vervangen door officiële Visdeurbel design tokens
- `joost.css` gebruikt nu uitsluitend `var(--...)` tokens en `color-mix(in srgb, var(--color-...) X%, transparent)` voor opacity-varianten — geen enkel raw hex-getal meer
- Kleurmapping in `constants.js`:
  | Was | Nu | Token |
  |---|---|---|
  | `#2196F3` (Baars) | `#1eacb0` | `--color-teal` |
  | `#FF9800` (Brasem) | `#f0af00` | `--color-gold` |
  | `#9C27B0` (Karper) | `#9b74ff` | `--color-purple-bell` |
  | `#F44336` (Snoekbaars) | `#ff80b9` | `--color-pink` |
  | `#795548` (Paling) | `#01463c` | `--color-green-dark` |
  | `#9E9E9E` (unknown) | `#c0a8ff` | `--color-purple` |
  | `#B0BEC5` / `#607D8B` (Overig/fallback) | `#c0a8ff` | `--color-purple` |
  | `#7B4FBF` (mobiel) | `#9b74ff` | `--color-purple-bell` |
  | `#F5A623` (desktop) | `#f0af00` | `--color-gold` |
  | `#5C35A8` (nacht) | `#9b74ff` | `--color-purple-bell` |
  | `#F5C842` (ochtend) | `#f0af00` | `--color-gold` |
  | `#E8896A` (middag) | `#1eacb0` | `--color-teal` |
  | `#3A7D44` (avond) | `#ff80b9` | `--color-pink` |
  | `#C8E6D0 → #1B4332` (choropleth) | `#c8ebe6 → #01463c` | teal-tint → `--color-green-dark` |
  | `#d73027 → #1a9850` (upload rate) | `#ff80b9 → #1eacb0` | `--color-pink` → `--color-teal` |
  | `#ffffff` (flow-particle) | `#fdf7ef` | `--color-off-white` |

- OS- en browserkleuren zijn platform-identiteitskleuren (Windows blauw, Android groen etc.) en zijn bewust behouden — alleen `Overig` is vervangen door `--color-purple`

##### Laatste opschoning van de wereldkaart

- De visit-based kaartmodi en de bijbehorende tabbladen zijn verwijderd uit `MAP_MODES`
- De wereldkaart start nu direct in een eenvoudige restmodus zonder bezoekenkleuren of flow-animatie
- De losse legenda buiten de kaart en de `Recente events`-sectie zijn verwijderd om de pagina compacter te maken
- `EventFeed.jsx` en `MapLegendSection.jsx` zijn uit de componentstructuur gehaald omdat ze geen rol meer spelen in de UI

#### Tijdsindeling

| Onderdeel                                          | Geschatte tijd |
| -------------------------------------------------- | -------------- |
| React-migratie & useEffect/useRef structuur        | ±2–3 uur       |
| Componenten opsplitsen & imports herschrijven      | ±2 uur         |
| Platte kaart projectie & interactie                | ±1–2 uur       |
| Oneindige tiling & achtergrond fix                 | ±2–3 uur       |
| Lay-out twee-kolommen & per-land in paneel         | ±1–2 uur       |
| Pagina naar volledig componentgebaseerde structuur | ±1–2 uur       |
| `useJoostData` custom hook                         | ±30 min        |
| Navigatie herstellen & route-fix                   | ±30 min        |
| CSS scope-fix `.joost-page`                        | ±30 min        |
| Volledige huisstijl-audit & kleurvervanging        | ±2–3 uur       |
| Laatste opschoning van bezoekmodi en extra UI      | ±1 uur         |
| **Totaal geschat**                                 | **±15–21 uur** |

#### Wat heb ik geleerd

##### React + D3 integratie

- D3 en React kunnen naast elkaar bestaan als D3 de SVG-inhoud volledig beheert via `useRef` en React de omliggende UI — nooit beide tegelijk de DOM laten muteren
- `useRef` voor waarden die D3-callbacks nodig hebben zonder re-render te triggeren (`modeRef`, `projTypeRef`, `projRef`)
- Stale closures zijn de meest voorkomende bug bij D3-in-React: event handlers die registreren tijdens `useEffect` sluiten over de initiële waarden — oplossing: altijd `ref.current` lezen in de handler zelf
- `useCallback` met lege dependency array werkt niet als de callback interne state leest — gebruik een ref als spiegel van state

##### Projectstructuur & onderhoudbaarheid

- Het opsplitsen van één 1000-regel bestand in 11 losse bestanden maakt elke verantwoordelijkheid zelfstandig testbaar
- Pure functies in `mapModes.js` (geen React, geen side-effects buiten D3) zijn eenvoudig uit te breiden zonder de component aan te raken
- `constants.js` als single source of truth voor kleuren en centroïden voorkomt inconsistentie tussen componenten
- Een pagina die alleen imports en component-aanroepen bevat is aanzienlijk makkelijker te begrijpen dan een pagina met gemengde markup, data en logica
- Custom hooks (`useJoostData`) zijn de React-idiomatische manier om state-logica uit een component te halen zonder externe state-management libraries

##### Geografische projecties & tiling

- `d3.geoNaturalEarth1` heeft geen `clipAngle` en projecteert de hele wereld — ideaal voor platte weergave
- Tiling vereist dat de `translate()` van de projectie nooit wordt gereset maar alleen wordt verschoven — de wereld-breedte in projectiepixels is `bounds(Sphere)[1][0] - bounds(Sphere)[0][0]`
- Zoom naar cursorpunt: nieuwe translate = `cursorPx + (oldTranslate - cursorPx) * (newScale / oldScale)`

##### CSS-scope & cascade-conflicten

- Globale resets (`*, body {}`) in component-specifieke stylesheets breken altijd gedeelde componenten die later op dezelfde pagina worden geladen
- `color-mix(in srgb, var(--color-x) N%, transparent)` is de moderne CSS-manier om opacity-varianten van design tokens te maken zonder aparte variabelen te definiëren
- Stylesheets in `public/` kunnen niet worden geïmporteerd via JS/ESM — alleen via `<link>` in HTML of `useStylesheet` hook

##### Design tokens consequent toepassen

- Alle kleuren door tokens vervangen dwingt tot nadenken over wat een kleur _betekent_ (nacht = paars, ochtend = goud) in plaats van wat het er uitziet — het resultaat is een visueel coherenter geheel
- Platform-identiteitskleuren (Windows, Chrome, etc.) zijn een uitzondering op de huisstijlregel: ze communiceren herkenbaarheid, geen merkwaarde

---

## Problemen & Oplossingen

| Probleem                                             | Oorzaak                                                                       | Oplossing                                                   |
| ---------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Zoomen/slepen kapot na projectiewissel               | Event handlers sloten over initiële `proj` variabele                          | Alle handlers herschreven om `projRef.current` te lezen     |
| `ALPHA2_TO_NUMERIC` niet gevonden                    | Oude `constants.js` (zonder exports) gekopieerd naar `components/`            | Vervangen door versie met `export const` op elke declaratie |
| Witte ruimte naast platte kaart                      | `#map-bg` rect alleen zo breed als de viewBox                                 | Rect uitgebreid naar `x=-5000, width=12000`                 |
| Per-land lijst strekt het paneel uit                 | Geen hoogte-beperking op `.map-body`                                          | `height: 520px` op `.map-body`, `overflow: hidden` op kolom |
| Import fout in `joost.jsx` entry                     | Pad `./pages/world-map` niet `../pages/Joost`                                 | Relatief pad gecorrigeerd naar `../pages/Joost.jsx`         |
| Gedeelde nav krijgt verkeerde achtergrondkleur       | `joost.css` definieerde `.vdb-nav` opnieuw met `var(--bg-page)`               | `.vdb-nav` blok volledig verwijderd uit `joost.css`         |
| Globale reset brak stijl van gedeelde nav            | `*, body {}` in `joost.css` waren niet gescoord                               | Reset omgezet naar `.joost-page *, .joost-page {}`          |
| Joost-tab in nav nooit actief                        | Route in `Nav.jsx` stond op `/world-map`, pagina op `/joost`                  | Route gecorrigeerd naar `/joost` in `Nav.jsx`               |
| `nav-shared.css` kon niet worden geïmporteerd via JS | Bestand staat in `public/` — Vite staat geen ESM-imports toe vanuit `public/` | `<link rel="stylesheet">` toegevoegd in `index.html`        |
| Bezoekmodi en losse UI-secties verwijderd            | `joost.md` en de wereldkaart bevatten nog oude tabs/secties                   | Tabs, externe legenda en recente events-feed opgeschoond    |
