# Project Documentatie
**Joost** · Minor Visualisatie · 2026
 
---
 
## Inhoudsopgave
 
1. [Projectoverzicht](#projectoverzicht)
2. [Ontwikkelingslog](#ontwikkelingslog)
   - [Week 1 — Data Pipeline](#week-1--data-pipeline)
   - [Week 2 — Track Rendering](#week-2--track-rendering)
   - [Week 3 — Towers & Timing](#week-3--towers--timing)
   - [Week 4 — Polish & Web APIs](#week-4--polish--web-apis)
3. [Sprint Journals](#sprint-journals)
   - [1–2 april 2026](#12-april-2026)
   - [8–9 april 2026](#89-april-2026)
   - [22–23 april 2026](#2223-april-2026)
   - [Mei 2026 — Visdeurbel Wereldkaart](#mei-2026--visdeurbel-wereldkaart)
4. [Problemen & Oplossingen](#problemen--oplossingen)
5. [Bronnen & AI-gebruik](#bronnen--ai-gebruik)
---
 
## Projectoverzicht
 
Dit project bestaat uit twee onderdelen die tijdens de minor zijn gebouwd.
 
Het eerste is een live F1 sessie-visualisatie op basis van de OpenF1 API. Het rendert een 3D-circuit met geanimeerde rijderbolletjes, live timing-towers, telemetrie-popups, pitstopdata en een podiumscherm — allemaal aangestuurd door timestamped sessiedata die op instelbare snelheid wordt afgespeeld.
 
Het tweede is een interactieve Visdeurbel Wereldkaart: een draaibare SVG-bol die laat zien vanuit welke landen bezoekers van visdeurbel.nl de vis-deurbel in de gaten houden, met tien verschillende visualisatiemodi en een live event-feed.
 
---
 
## Ontwikkelingslog
 
### Week 1 — Data Pipeline
 
Begonnen met verkennen wat de OpenF1 API teruggeeft voor een enkele sessie. De rate limits zijn streng, dus het eerste echte stuk werk was het bouwen van `apiFetch()` — een wrapper die de request-geschiedenis bijhoudt en automatisch `429`-responses afwacht voordat het opnieuw probeert.
 
Daarna zijn de sessie- en rijder-fetchers toegevoegd en geverifieerd door een basislijst van rijders te renderen.
 
**Opgeleverd:** Een stabiele, rate-limit-bewuste API-laag waar alle latere modules op steunen.
 
---
 
### Week 2 — Track Rendering
 
Het moeilijkste enkelvoudige probleem van het project. Het `/location`-endpoint van OpenF1 geeft per-rijder coördinaten terug in willekeurige eenheden — niet genormaliseerd naar een circuit-vorm.
 
De oplossing vereiste meerdere stappen:
 
1. Locatiedata voor alle rijders parallel ophalen, opgedeeld in 4-voudige tijdblokken
2. De rijder met de meeste locatiepunten identificeren (meestal de leider die het langst reed)
3. De punten van die rijder gebruiken als circuit-geometrie
4. Alle coördinaten normaliseren naar een gemeenschappelijk middelpunt en schaal
5. Rijderbolletjes renderen op hun `x, y`-positie via lineaire interpolatie tussen timestamps
**Opgeleverd:** Een gerenderd circuit met rijderposities die correct het circuitverloop volgen.
 
---
 
### Week 3 — Towers & Timing
 
De intervals-tower eerst gebouwd, daarna stapsgewijs toegevoegd:
 
- Live rondetijden voor training en kwalificatie
- Pit stop tower
- Inhaaltracker
- Race control berichten
- Rijder-vergelijkingsmodus
Elke tower is een eigen module die één `update()`-functie exporteert, aangeroepen door de hoofd-animatielus. Interval-data is vooraf gesorteerd op timestamp; het juiste item voor het huidige simulatietijdstip wordt gevonden via binair zoeken.
 
**Opgeleverd:** Een modulair tower-systeem dat synchroon bijwerkt met de afspeeltijdlijn.
 
---
 
### Week 4 — Polish & Web APIs
 
Deze week stond in het teken van UX en de meer experimentele features:
 
- Focusmodus met camera die op een rijder vergrendeld is
- Picture-in-Picture (PiP) ondersteuning
- Intro-video sequentie met skip-knop
- Podiumscherm voor race-finishes
- Easter egg
- Responsive layout voor kleinere schermen
- Aanpasbare towers
- HTML/CSS rondevergelijkingsgrafiek
- Nep `0 → 92%` telemetrie-laadbar (toegevoegd omdat het echte laden een paar seconden duurt en een leeg scherm gebroken voelde)
**Opgeleverd:** Een gepolijste, productie-klare visualisatie klaar voor presentatie.
 
---
 
## Sprint Journals
 
### 1–2 april 2026
 
#### Wat heb ik gedaan
- Basis Astro-project opgezet
- Eerste API-fetchlaag gebouwd
- Rijderselectie toegevoegd
- Three.js geïntegreerd
- Pan- en zoombesturing toegevoegd
- Initiële rijderposities geplaatst
- Eerste rijderbolletje geanimeerd
- Bolletjes op correcte snelheid ten opzichte van timestamps laten bewegen
- Snelheidswijzigingsknop toegevoegd
#### Tijdsindeling
 
| Onderdeel | Tijd |
|---|---|
| Basis Astro + API fetching | 2 uur |
| Rijderselectie | 1 uur |
| Three.js + pan & zoom | 2 uur |
| Initiële rijderposities | 1 uur |
| Animatie eerste rijder | 2 uur |
| Correcte bolletjessnelheid | 1 uur |
| Snelheidswijzigingsknop | 1 uur |
| **Totaal** | **10 uur** |
 
#### Wat heb ik geleerd
- Hoe je een Astro-project opzet en data ophaalt van een externe API
- Hoe je een basis Three.js-scène maakt en objecten daarin rendert
- Hoe je objecten in Three.js animeert via timestamp-gestuurde interpolatie
- Hoe je `setTimeout` en state gebruikt om afspeelsnelheid te regelen
- Basisprincipes van `useState` en `useEffect` in een Astro-context
---
 
### 8–9 april 2026
 
#### Wat heb ik gedaan
- Circuitselectie toegevoegd
- Stilstaande auto's uit de scène verwijderd
- Intervals-tower toegevoegd
- Kwalificatiemodus toegevoegd
- Racemodus toegevoegd
- Codebase opgesplitst in aparte bestanden
- Racekalender gebouwd
- Racekalender bijgewerkt en verfijnd
- Sectortijden toegevoegd
- Weerdata toegevoegd
- Teamradio toegevoegd
#### Tijdsindeling
 
| Onderdeel | Tijd |
|---|---|
| Circuitselectie | 2 uur |
| Stilstaande auto's verwijderen | 1 uur |
| Intervals-tower | 2 uur |
| Kwalificatiemodus | 1 uur |
| Racemodus | 1 uur |
| Bestanden splitsen | 1 uur |
| Racekalender | 2 uur |
| Sectortijden | 1 uur |
| Weerdata | 1 uur |
| Teamradio | 1 uur |
| **Totaal** | **13 uur** |
 
#### Wat heb ik geleerd
- Hoe je een groeiend project opsplitst in kleinere, onderhoudbare modules
- Hoe je circuitselectie bouwt zodat gebruikers van context kunnen wisselen zonder de app te herladen
- Hoe je sessie-specifieke states afhandelt zoals kwalificatie, racemodus en stilstaande auto's
- Hoe je intervals en sectortijden berekent en weergeeft vanuit live timing-data
- Hoe je externe databronnen (weer, racekalender) koppelt om de visualisatie rijker te maken
- Dat iteratieve verfijning van features de bruikbaarheid stapsgewijs verbetert
---
 
### 22–23 april 2026
 
#### Wat heb ik gedaan
- Laadtijd sneller gemaakt
- Audio gerepareerd
- Laadscherm gerepareerd
- Pit-tower toegevoegd
- Teamauto naast interval toegevoegd
- Rijder-headshots op de autobolletjes toegevoegd
- Inhaal-tower toegevoegd
- Auto-telemetrie popup toegevoegd
- Bestanden opgesplitst
- Race control tower toegevoegd
- Lijnen achter auto's toegevoegd om gereden pad te tonen
- Camera vergrendelen op een rijder toegevoegd
- Vorige sessie laten verwijderen bij laden nieuwe sessie
- Rijder-vergelijkingsmodus toegevoegd
- Intro toegevoegd in plaats van laadscherm
- Skip-knop voor intro toegevoegd
- Podium toegevoegd
- Picture-in-Picture (PiP) toegevoegd
#### Tijdsindeling
 
| Onderdeel | Tijd |
|---|---|
| Laadtijd optimaliseren | 2 uur |
| Audio repareren | 1 uur |
| Laadscherm repareren | 1 uur |
| Pit-tower | 2 uur |
| Teamauto bij interval | 1 uur |
| Rijder-headshots | 1 uur |
| Inhaal-tower | 2 uur |
| Telemetrie popup | 1 uur |
| Bestanden splitsen | 1 uur |
| Race control tower | 1 uur |
| Rijderspaden | 1 uur |
| Camera vergrendelen | 1 uur |
| Sessieopruiming | 1 uur |
| Rijdervergelijking | 1 uur |
| Intro-sequentie | 1 uur |
| Skip-knop | 30 min |
| Podium | 2 uur |
| PiP | 1 uur |
| **Totaal** | **±22 uur** |
 
#### Wat heb ik geleerd
- Hoe je laadtijden optimaliseert door alleen noodzakelijke data op te halen en caching toe te passen
- Hoe je audio-afspelen en -besturing implementeert voor teamradio
- Hoe je een dynamisch laadscherm bouwt dat de voortgang bijhoudt
- Hoe je een pit-tower bouwt met pitstopdetails en timings
- Hoe je de interval-tower verbetert met teamauto's en rijder-headshots voor betere visuele herkenning
- Hoe je een inhaal-tower maakt die positiewisselingen bijhoudt gedurende de sessie
- Hoe je een auto-telemetrie popup bouwt met live data zoals snelheid, gas en remstatus
- Hoe je een race control tower implementeert met vlaggen en berichten
- Hoe je bewegingssporen achter auto's toevoegt om hun recente pad te visualiseren
- Hoe je een camerasysteem implementeert dat op een rijder vergrendeld kan worden
- Hoe je state en geheugen beheert bij het wisselen van sessies
- Hoe je een rijdervergelijkingsmodus bouwt voor rondetijden, sectortijden en telemetrie
- Hoe je een intro-sequentie en podiumscherm ontwerpt
- Hoe je Picture-in-Picture (PiP) implementeert via de Web API
---
 
### Mei 2026 — Visdeurbel Wereldkaart
 
#### Wat heb ik gedaan
 
##### HTML-structuur & layout
- Navbar gebouwd met branding en navigatielinks
- Pagina-header met eyebrow-tekst, grote titel en decoratieve emoji's
- Periodeknoppenbalk (week / maand) met laad-indicator
- Stats-balk met vier kaartjes: totaal events, landen, vis gespot, gesloten
- Verticale paginalayout met secties onder elkaar
- Per-land lijst, legenda en live event-feed als losse secties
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
##### Tien kaartmodi
 
| Modus | Wat het toont |
|---|---|
| **Choropleth** | Logaritmische kleurschaal op event-aantallen per land |
| **Bubble** | Proportionele cirkels (sqrt-schaal) op landcentroïden |
| **Upload %** | RdYlGn-gradiënt voor verhouding uploadedFish / totaal |
| **Taarten** | Mini-taartdiagrammen upload vs. dismiss per land |
| **Lijnen** | Great-circle lijnen van elk land naar Utrecht, dikte proportioneel aan bezoeken |
| **Apparaat** | Taartjes desktop (amber) vs. mobiel (paars) vs. overig |
| **Vis soort** | Landkleur op meest geziene vissoort |
| **Tijdstip** | Gemiddeld actief uur: nacht / ochtend / middag / avond |
| **OS** | Landkleur op meest gebruikte besturingssysteem |
| **Browser** | Landkleur op meest gebruikte browser |
 
##### Tooltip & visueel ontwerp
- Tooltip toont contextgevoelige rijen afhankelijk van de actieve modus
- `isVisible()` via dot-product om overlays aan de achterkant te verbergen
- Volledig CSS custom-properties systeem gebaseerd op het officiële Visdeurbel stijlgids
- Typografie: Bricolage Grotesque (800, koppen/knoppen) + PT Sans (body)
- Alle kleuren, spaties en radii via design tokens — geen hardgecodeerde waarden
#### Tijdsindeling
 
| Onderdeel | Geschatte tijd |
|---|---|
| SVG-bol & D3 setup | ±2–3 uur |
| Drag / zoom / touch interactie | ±1–2 uur |
| Data pipeline & aggregatie | ±2–3 uur |
| Tien kaartmodi | ±3–4 uur |
| Tooltip & per-land lijst | ±1–2 uur |
| CSS & visuele afwerking (stijlgids) | ±2–3 uur |
| Periodewissel & bugfixes | ±1 uur |
| **Totaal geschat** | **±12–18 uur** |
 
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
##### Data & JavaScript-patronen
- NDJSON parsen: `text.trim().split('\n').map(l => JSON.parse(l))`
- TopoJSON numeric ID als join-sleutel — je kunt niet direct alpha-2 gebruiken
- `Promise.all()` voor parallel ophalen van topologie en eventdata
- `d3.color(hex).darker(0.5)` voor hover-kleur dynamisch berekend op de huidige vulkleur
- `firstKnown()` helper: meest voorkomende waarde zoeken terwijl je "unknown" overslaat
##### CSS & ontwerp
- CSS custom properties als centraal design-token systeem — één plek wijzigen, overal bijgewerkt
- Werken met een externe stijlgids als harde eis: alle waarden via tokens, geen uitzonderingen
- SVG-stijlen via D3 `.attr()` zijn inline — ze overschrijven CSS-klassen, dus consistentie bewaken
##### Architecturale inzichten
- Render-functies per modus scheiden — één functie per tab maakt toevoegen en debuggen makkelijk
- `getCountryFill(d)` als centrale dispatcher voorkomt code-duplicatie bij hover/restore-logica
- `overlayGroup()` als factory-functie zorgt voor consistente `data-lon`/`data-lat` attributen voor `redraw()`
---
 
## Problemen & Oplossingen
 
| Probleem | Oplossing |
|---|---|
| Animatielus bleef draaien na laden nieuwe sessie — meerdere lussen stapelden op, circuit werd traag | `setupPlayback` geeft een `destroy()` terug die `cancelAnimationFrame` aanroept; aanroepen vóór elke nieuwe laadactie |
| PiP `AbortError`: `play()` onderbroken door nieuw laden | Gewacht op `canplay`-event voordat `play()` werd aangeroepen op een verse `srcObject` |
| Canvas kromp naar links-boven bij responsive maken | Renderer intern op vaste 800×600 houden en canvas via CSS uitrekken met `width: 100% !important` en `padding-bottom: 75%` |
| Bandtype toonde verkeerde stint | Stint-matching gebruikt nu `lap_end === pitLap` in plaats van inclusieve ranges met off-by-one fouten |
| Teamradio gaf `ERR_CACHE_READ_FAILURE` | `?_=${Date.now()}` toegevoegd aan de URL om caching te omzeilen |
| Laadscherm toonde over een leeg Three.js canvas | Scène eerst bouwen, dan pas onthullen — sprite verwijderen terwijl de scène al leeg was veroorzaakte een zwart scherm |
| Globe-outline bleef statisch bij zoomen — cirkel schoof over de bol heen | `#globe-shine` en `#globe-outline` worden nu elke frame opnieuw getekend in `redraw()` via `pathGen({ type: 'Sphere' })` |
| GitHub weigerde push vanwege bestanden > 100 MB | Git LFS gebruikt voor `event-maand.json` (274 MB) en `website_event-maand.csv` (136 MB); oude commits herschreven via `git lfs migrate` |
 
---
 
## Bronnen & AI-gebruik
 
### Gebruikte bronnen
- OpenF1 API documentatie — https://openf1.org/
- Three.js documentatie — https://threejs.org/docs/
- D3.js documentatie — https://d3js.org/
- TopoJSON / world-atlas — https://github.com/topojson/world-atlas
- MDN Web Docs — voor Web API referenties (PiP, captureStream, AudioContext, wheel events)
- Visdeurbel stijlgids — Figma bestand `qZHuYUoqOr02S5jao29b7a`, mei 2026
- F1 teamlogo's — Formula1.com media CDN
- Rijder-headshots — geserveerd door OpenF1
### AI-gebruik (Claude)
Claude is tijdens beide projecten gebruikt als programmeerassistent. Specifiek nuttig voor:
 
- Schrijven van de rate-limited `apiFetch()` helper
- Raycasting-wiskunde voor klikdetectie op 3D-bolletjes
- Debuggen waarom PiP een `AbortError` gooide
- Eerste opzet van de rijder-trail overlay met vertex-gekleurde geometrie
- CSS refactoring (responsive breakpoints)
- Opzet en uitwerking van de D3-wereldbol
- Alle tien kaartmodi en hun tooltip-logica
- Omzetting van het volledige CSS-systeem naar de officiële Visdeurbel stijlgids-tokens
Waar Claude een aanpak suggereerde, heb ik dit doorgelezen, begrepen en vervolgens herschreven in mijn eigen stijl aangepast aan de specifieke codebase. Alle architecturale beslissingen — modules splitsen, het tower-systeem, de scheiding van data/scène/camera/afspeellogica, de keuze voor D3 orthografische projectie, de tien kaartmodi — zijn van mijzelf. De animatielus, de coördinaatnormalisatie voor het circuit, de interval-matchlogica, de rondegrafiek, het podiumlayout en alle easter eggs zijn door mij geschreven.
 
---
 
## Mogelijke vervolgstappen
- Responsiveness verbeteren voor smallere schermen
- Echte API-endpoint koppelen in plaats van statische JSON-bestanden
- Animaties toevoegen bij periodewissel (morph van datapunten)
- Toegankelijkheid (a11y): ARIA-labels op SVG-elementen, toetsenbordnavigatie
- Meer vissoorten toevoegen aan de `FISH_COLORS`-mapping
- Unit tests schrijven voor de `aggregate()`-functie