# Visdeurbel — Vangstdata 2026: Projectdocumentatie

> Datavisualisatie van de vangstdata van de Visdeurbel in Utrecht.  
> Twaalf interactieve hoofdstukken die de vistrek door AI samengevat door de Weerdsluis in beeld brengen.

---

## Inhoudsopgave

1. [Projectoverzicht](#1-projectoverzicht)
2. [Bestandsstructuur](#2-bestandsstructuur)
3. [Datapipeline](#3-datapipeline)
4. [HTML — `index copy.html`](#4-html--index-copyhtml)
5. [CSS — `styles/style.css`](#5-css--styles/Stylecss)
6. [JavaScript — `scripts/main.js`](#6-javascript--scripts/mainjs)
7. [Actieve en inactieve hoofdstukken](#7-actieve-en-inactieve-hoofdstukken)
8. [Opstarten (lokaal)](#8-opstarten-lokaal)

---

## 1. Projectoverzicht

De website toont vangstdata van de Visdeurbel: een camera bij de Weerdsluis in Utrecht die automatisch fisupload-meldingen bijhoudt wanneer bezoekers op de digitale bel drukken. De ruwe event-log wordt verwerkt tot een compacte JSON, die de website asynchroon inlaadt voordat de visualisaties opstarten.

**Gebruikte technologieën**

| Technologie | Doel |
|---|---|
| D3.js v7 | SVG-visualisaties (ring, radar, net, sluis, klok) |
| Canvas API | Aquarium-animatie (flocking) en stromingsvisualisatie |
| IntersectionObserver | Lazy-init van hoofdstukken bij scrollen |
| `fetch` + async/await | Asynchroon laden van `vis-data.json` |
| Python 3 (fpdf2) | Codeuitleg PDF genereren |
| `python3 -m http.server` | Lokale ontwikkelserver (verplicht vanwege `fetch`) |

---

## 2. Bestandsstructuur

```
vis/
├── index copy.html          # Actieve pagina (alleen hoofdstukken 0, 6, 8, 9, 11, 12, 13)
├── index.html               # Originele pagina (alle 14 hoofdstukken, inline CSS)
├── DOCUMENTATIE.md          # Dit bestand
│
├── scripts/
│   └── main.js              # Alle visualisatielogica (~1822 regels)
│
├── styles/
│   └── style.css            # Alle styling (~1174 regels)
│
└── json/
    ├── vis-data.json        # Verwerkte data (gegenereerd door csv_to_json.py)
    ├── event-maand.json     # Ruwe JSONL-eventlog — 31 dagen (267.259 regels)
    ├── event-week.json      # Ruwe JSONL-eventlog — 9 dagen (eerder gebruikt)
    ├── website_event-maand.csv
    ├── website_event-week.csv
    └── csv_to_json.py       # Verwerkingsscript: JSONL → vis-data.json
```

---

## 4. HTML — `index copy.html`

`index copy.html` is de actieve versie van de pagina. Het laadt externe CSS en JavaScript als losse bestanden (i.t.t. `index.html` dat alles inline heeft).

### Vereiste externe resources

```html
<link rel="stylesheet" href="styles/style.css" />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces...&family=DM+Mono..." />
<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script src="https://cdn.jsdelivr.net/npm/d3-sankey@0.12"></script>
<script src="scripts/main.js"></script>
```

> **Belangrijk:** `main.js` gebruikt `fetch('json/vis-data.json')`. Dit werkt **niet** via het `file://`-protocol. De pagina moet via een HTTP-server worden geopend.

### SVG Symbolenbibliotheek

De HTML bevat een verborgen `<svg>` met herbruikbare `<symbol>`-definities voor alle visvormen:

| Symbol-ID | Beschrijving | Gebruikt door |
|---|---|---|
| `#fish-round` | Ronde vis (brasem-type) | Blankvoorn, Brasem, Kolblei, Ruisvoorn |
| `#fish-baars` | Baars met rugvin | Baars, Winde |
| `#fish-pred` | Langwerpige roofvis | Snoek, Snoekbaars |
| `#fish-long` | Aal-achtige langwerpige vis | Paling, Meerval |
| `#fish-tiny` | Klein visje | Alver |
| `#fish-etch-*` | Gravure-stijl varianten | Gebruikt in het Journaal (h12) |

### Actieve secties in de HTML

De volgende secties zijn actief (niet in HTML-commentaar):

- `#ch-dive` — Introductie / duikanimatie
- `#ch-aquarium` — Canvas aquarium
- `#ch-ring` — Ringkalender
- `#ch-radar` — Visradar
- `#ch-net` — Bubble-pakdiagram
- `#ch-journal` — Logboek
- `#ch-outro` — Afsluiting

De volgende secties staan in HTML-commentaar (`<!-- ... -->`):

- `#ch-bell`, `#ch-race`, `#ch-sluis`, `#ch-clock`, `#ch-strata`, `#ch-flow`, `#ch-habitat`

---

## 5. CSS — `styles/style.css`

De stylesheet gebruikt CSS Custom Properties (design tokens) en is georganiseerd per hoofdstuk.

### Design tokens (`--variabele`)

```css
--bg-deep:    #051321   /* diepste waterachtergrond */
--bg-mid:     #08203a
--bg-shallow: #0d2e4f
--foam:       #7ec8e3   /* primaire tekstkleur (lichtblauw) */
--sun:        #f4c560   /* accentkleur (goud) */
--coral:      #ff7849
--reed:       #5a8a3f
--paper:      #efe6d2   /* achtergrond journaal */
--ink:        #1a1a14   /* tekstkleur op papier */
--serif:      'Fraunces', Georgia, serif
--mono:       'DM Mono', 'JetBrains Mono', monospace
--easing:     cubic-bezier(0.16, 1, 0.3, 1)
```

### Opvallende CSS-technieken

- **`.reveal`** — elementen starten onzichtbaar (`opacity: 0; transform: translateY(28px)`), worden zichtbaar zodra de parent `.visible` krijgt via `IntersectionObserver`
- **`.atmosphere`** — `position: fixed` achtergrondlaag met caustics-animatie en bubbelstroom
- **`.chapter`** — `min-height: 100vh`, sticky scroll-gedrag voor `#ch-dive`
- **`@media (prefers-reduced-motion)`** — schakelt alle animaties uit

---

## 6. JavaScript — `scripts/main.js`

Het script is ~1822 regels en verdeeld in duidelijk afgebakende secties.

### 6.1 Datastructuur

```js
const visData = [
  { naam: 'Blankvoorn', count: 0, color: '#7ec8e3', weight: 0.3,
    shape: 'round', diepte: 'mid', habitat: 'open' },
  // ... 11 andere soorten
];
let TOTAL = 0;
```

Alle counts starten op `0` en worden gevuld door `boot()`. Hierdoor gedraagt het script zich correct zelfs als `vis-data.json` niet laadt (fallback naar gegenereerde data).

**Extra globals voor de ringkalender:**

```js
let weekHours     = [];   // 744 waarden (31 × 24 uur)
let weekDayLabels = [];   // 31 leesbare labels
let periodLabel   = '';   // bijv. "18 APR – 18 MEI 2026"
```

### 6.2 Hulpfuncties

| Functie | Beschrijving |
|---|---|
| `mulberry32(seed)` | Reproduceerbare pseudo-random number generator |
| `generateMonthly(total)` | Verdeelt een totaal over 9 maanden op basis van een paaipiek in apr/mei |
| `$(selector)` | Alias voor `document.querySelector` |
| `$$(selector)` | Alias voor `document.querySelectorAll` als Array |
| `fmt(n)` | Formateert een getal met Nederlandse notatie (punt als duizendtalscheiding) |
| `fishUse(...)` | Genereert SVG `<use>`-markup voor een vis |
| `showTooltip(html, x, y)` | Toont de globale floating tooltip |
| `hideTooltip(delay?)` | Verbergt de tooltip, optioneel met vertraging |

### 6.3 Boot-functie

De `boot()` functie is de centrale startprocedure. Ze wordt aangeroepen zodra het script geladen is.

```
boot()
  │
  ├── fetch('json/vis-data.json')
  │     ├── Vul visData[].count met echte aantallen
  │     ├── Herbereken TOTAL
  │     ├── Genereer maandverdelingen (generateMonthly)
  │     ├── Vul dailyTotals[] met echte dagcijfers
  │     └── Vul weekHours[], weekDayLabels[], periodLabel
  │
  ├── (fallback bij fout: genereer data op basis van 0-counts)
  │
  ├── Sorteer visData op count (hoog → laag)
  ├── Zet statische teksten in DOM (if element bestaat)
  ├── Start IntersectionObserver voor alle .chapter-elementen
  ├── Bouw zijdelingse hoofdstuknavigatie
  └── Start achtergrond-bubbelanimatie
```

### 6.4 Hoofdstukarchitectuur

Elk hoofdstuk wordt geregistreerd als een functie in `chapterInit{}`:

```js
chapterInit['ch-aquarium'] = (el) => { /* ... */ };
```

De `IntersectionObserver` (`sectionObserver`) roept deze functie eenmalig aan zodra het section-element voor 8% zichtbaar is in de viewport. Daarna wordt `data-inited="1"` gezet zodat het niet opnieuw initialiseert.

---

## 7. Actieve en inactieve hoofdstukken

### Actieve hoofdstukken

| ID | Titel | Techniek |
|---|---|---|
| `ch-dive` | De duik | Sticky scroll + CSS transforms |
| `ch-aquarium` | Kijkglas | Canvas, flocking-algoritme |
| `ch-ring` | Ringkalender | D3 SVG, polaire coördinaten |
| `ch-radar` | Sonar | D3 SVG, roterende sweep |
| `ch-net` | Het net | D3 force-pack, bubbel-diagram |
| `ch-journal` | Journaal | HTML-kaarten, uitklapbaar |
| `ch-outro` | Afsluiting | Statisch |

### Inactieve hoofdstukken (JS in `/* ... */`)

De volgende `chapterInit`-functies zijn ingepakt in blokcommentaar en worden dus **niet** uitgevoerd:

| ID | Titel | Reden van inactiviteit |
|---|---|---|
| `ch-bell` | De bel | Tijdelijk uitgeschakeld |
| `ch-race` | Zwemrace | Tijdelijk uitgeschakeld |
| `ch-sluis` | Sluis-doorgang | Tijdelijk uitgeschakeld |
| `ch-clock` | Seizoensklok | Tijdelijk uitgeschakeld |
| `ch-strata` | Dieptelagen | Tijdelijk uitgeschakeld |
| `ch-flow` | Stroming | Tijdelijk uitgeschakeld |
| `ch-habitat` | Onderwaterhuis | Tijdelijk uitgeschakeld |

> De HTML van deze secties staat ook in commentaar in `index copy.html`. Beide moeten tegelijk worden geactiveerd om een hoofdstuk te herintroduceren.

### Ringkalender — `ch-ring` in detail

De ringkalender toont een polaire heatmap van uurdata over 31 dagen.

- **Slots:** `DAYS × 24` = 744 stippen
- **Hoek per stip:** `(i / SLOTS) × 2π − π/2`
- **Straal per stip:** schaalt lineair met het aantal beldrukken dat uur (`innerR + 14 + norm × (outerR − innerR − 20)`)
- **Kleurschema:**
  - > 65% van piek → goud (`#f4c560`)
  - 25–65% → blauw (`#7ec8e3`)
  - < 25% → donkerblauw (`#4a9ab8`)
- **Middentekst:** toont `TOTAL` (belroepen) en `periodLabel` (van `vis-data.json`)
- **Dag/nacht:** grijze boog op de binnenring voor uren 21:00–05:00

---

## 8. Opstarten (lokaal)

Omdat de website `fetch()` gebruikt, **moet** het via HTTP worden geserveerd.

```bash
# Vanuit de project-root
cd /pad/naar/vis/vis
python3 -m http.server 7823
```

Open daarna: `http://localhost:7823/index%20copy.html`

### Data opnieuw genereren

Als `event-maand.json` is bijgewerkt:

```bash
cd json
python3 csv_to_json.py
```

Dit overschrijft `vis-data.json` met nieuwe aantallen, dagcijfers en uurdata. De website laadt automatisch de nieuwe data bij de volgende refresh.

---

*Documentatie bijgewerkt: 21 mei 2026*

# Week 2

# Documentatie — Mitchell's Visdeurbel-visualisaties

Een scrollytelling-pagina die de webanalytics van **de Visdeurbel** (visdeurbel.nl) tot
leven brengt: dertien hoofdstukken die elk een andere kant van de data laten zien, plus
een sticky **Maand / Week**-schakelaar. Dit document beschrijft de componenten, de
belangrijkste code, de struggles tijdens het maken en wat ik ervan geleerd heb.

---

## 1. Overzicht & architectuur

De ruwe data is **NDJSON** (één JSON-object per regel) met events zoals `uploadedFish`
("de bel ging") en `dismissedUploading` ("weggeklikt"), plus velden als `country`,
`browser`, `device`, `language`, `screen` en `created_at`. Het maandbestand is **288 MB** —
veel te groot om in de browser te laden. Daarom is de pijplijn opgesplitst:

```
event-maand.json (288 MB)  ─┐
                            ├─►  build_visdata.py  ─►  vis-data.json      (~40 KB)
event-week.json   (44 MB)  ─┘        (Python)         vis-data-week.json (~36 KB)
                                                              │
                                            fetch('/json/…') │
                                                              ▼
        Mitchell.jsx  ──(rendert secties + roept)──►  mitchell.js  ──(D3/Canvas)──►  SVG/Canvas
        (React-markup)                                 (initMitchell)
```

- **Python aggregeert** de zware bestanden vooraf tot compacte JSON met alleen de cijfers
  die de grafieken nodig hebben.
- **`Mitchell.jsx`** rendert de statische markup (de hoofdstuk-secties) en roept één keer
  `initMitchell()` aan.
- **`mitchell.js`** bevat per hoofdstuk een teken-functie (D3 of Canvas). Een
  `IntersectionObserver` tekent elk hoofdstuk pas wanneer je er naartoe scrollt.
- **Styling** volgt `STYLEGUIDE.md`: lettertypes **Bricolage Grotesque** + **PT Sans**,
  het tokenpalet uit `visdeurbel-tokens.css`, geen letter-spacing, geen puur zwart/wit,
  en afwisselend lichte (crème) en donkere (groen) secties.

**Bestanden**

| Bestand | Rol |
|---|---|
| `json/build_visdata.py` | Aggregeert een eventbestand → vis-data JSON |
| `public/json/vis-data.json` | Maanddata (standaard) |
| `public/json/vis-data-week.json` | Weekdata |
| `public/json/world-110m.json` | Wereldgeometrie (TopoJSON) voor kaart & globe |
| `src/pages/Mitchell.jsx` | React-pagina met alle secties + de schakelaar |
| `src/scripts/mitchell.js` | Alle teken-logica (D3/Canvas) |
| `src/styles/mitchell.css` | Component- & hoofdstukstijlen (tokens) |
| `src/styles/mitchell-week1.css` | Pagina-thema: achtergrond-ritme per sectie |

---

## 2. De datapijplijn — `build_visdata.py`

Eén streaming-pass leest het bestand regel voor regel (nooit alles in het geheugen) en
telt alles wat de hoofdstukken nodig hebben. Hetzelfde script maakt zowel de maand- als de
weekdata:

```bash
python3 json/build_visdata.py json/event-maand.json vis-data.json
python3 json/build_visdata.py json/event-week.json  vis-data-week.json
```

Kern van de aggregatie (vereenvoudigd):

```python
for line in f:                                  # regel voor regel = lage geheugendruk
    d = json.loads(line)
    if d.get("hostname") != "visdeurbel.nl":    # ruis van andere hosts eruit
        continue
    country[d.get("country", "")] += 1
    ev[d.get("event_name", "")] += 1            # uploadedFish vs dismissedUploading
    lang[(d.get("language") or "").split("-")[0]] += 1   # 'en-US' -> 'en'
    if d.get("event_name") == "uploadedFish":
        dt = datetime.strptime(d["created_at"], "%Y-%m-%d %H:%M:%S")
        pond[dt.weekday()*1440 + dt.hour*60 + dt.minute] += 1   # minuut-van-de-week
        per_day_hour[(dt.strftime("%Y-%m-%d"), dt.hour)] += 1
```

De output bevat o.a. `geo` (landen), `funnel` (wel/niet bellen), `tech`
(device/browser/os), `sessions` (belroepen per bezoek), `languages`, `pondWeek`
(10.080 minuten), `screens` + `orientation`, en de tijdreeksen `weekHours`/`daily`.

> **Waarom vooraf aggregeren?** 288 MB door de browser proberen te parsen is onmogelijk;
> 40 KB is instant. De grafieken hebben toch alleen de *getallen* nodig, niet de losse
> events.

---

## 3. De scrollytelling-motor

Elk hoofdstuk registreert zijn teken-functie onder zijn `id`. Een `IntersectionObserver`
roept die functie aan zodra het hoofdstuk in beeld komt — zo wordt er nooit onnodig
getekend en blijft de pagina licht:

```js
const chapterInit = {};                          // { 'ch-ring': fn, 'ch-world': fn, ... }

const sectionObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (!entry.isIntersecting) return;
    entry.target.classList.add('visible');        // CSS reveal-animatie van de tekst
    if (!entry.target.dataset.inited) {           // maar één keer tekenen
      entry.target.dataset.inited = '1';
      chapterInit[entry.target.id]?.(entry.target);
    }
  });
}, { rootMargin: '0px 0px -10% 0px', threshold: 0.08 });
```

Gedeelde helpers: een `showTooltip()`/`hideTooltip()` voor de zwevende tooltip, een
`reduceMotion`-check (`prefers-reduced-motion`) zodat animaties uitgaan voor wie dat
instelt, en een `rafs`-set + `cleanups`-array om alle `requestAnimationFrame`-loops en
observers netjes te kunnen stoppen.

---

## 4. De hoofdstukken

### 4.1 Ringkalender (`ch-ring`)
Cirkel van uur-stippen over de hele periode; helderheid = aantal belroepen dat uur.
*Data: `weekHours` (dagen × 24).*

### 4.2 24-uurs getij (`ch-tide`)
Een ronde 24-uurs wijzerplaat waarvan het "waterpeil" stijgt en daalt; hoogtij rond 18u.
De silhouet-vorm wordt met `d3.lineRadial` getekend:

```js
const lineGen = d3.lineRadial()
  .angle((d, i) => (i / 24) * 2 * Math.PI)                  // 0u bovenaan, met de klok mee
  .radius(d => baseR + (d / maxH) * (maxR - baseR))          // waarde -> straal
  .curve(d3.curveCardinalClosed.tension(0.5));               // vloeiende gesloten lus

// lineRadial tekent rond (0,0) -> daarom in een naar het midden verschoven groep:
const tide = svg.append('g').attr('transform', `translate(${cx},${cy})`)
  .append('path').attr('fill', 'url(#tideGrad)').attr('stroke', C.purple);
```

> Zie [§6](#6-struggles--oplossingen): die `translate` was precies de bug waardoor de
> getij-vorm eerst in de hoek belandde.

### 4.3 Weekend vs doordeweeks (`ch-weekday`)
Twee 24-uurs curves over elkaar — doordeweeks (paars) vs weekend (roze gestippeld),
gemiddeld per dag. Berekend uit `pondWeek` zonder extra datapass:

```js
for (let d = 0; d < 7; d++) for (let h = 0; h < 24; h++) {
  let s = 0; for (let m = 0; m < 60; m++) s += week[d*1440 + h*60 + m] || 0;
  (d < 5 ? wd : we)[h] += s;                 // ma–vr vs za–zo
}
for (let h = 0; h < 24; h++) { wd[h] /= 5; we[h] /= 2; }   // eerlijk: gemiddelde per dag
```

### 4.4 Piekdagen-rivier (`ch-peaks`)
Dagelijkse area-chart over de maand met de drukste dag geannoteerd; een clip-rechthoek
groeit van links naar rechts als reveal. *Data: `daily` + `weekDayLabels`.*

### 4.5 Wereldkaart (`ch-world`)
Natural-Earth-kaart waar elk land oplicht en bogen naar Utrecht stromen. Om de **join**
tussen mijn alpha-2 landcodes (`US`, `PL`) en de numerieke ISO-id's van de TopoJSON te
vermijden, teken ik het land alleen als achtergrond en plaats ik de stippen via een eigen
centroïdtabel:

```js
const projection = d3.geoNaturalEarth1().fitExtent([[m,m],[W-m,H-m]], {type:'Sphere'});
const pts = Object.entries(COUNTRY_GEO)              // { US:[-98,39,'Verenigde Staten'], ... }
  .map(([code, g]) => ({ code, name:g[2], count: counts[code]||0, lnglat:[g[0],g[1]] }))
  .filter(p => p.count > 0);
// straal ∝ √belroepen, kleur in tiers (teal → paars → roze)
```

### 4.6 Koor van talen (`ch-languages`)
Drijvende begroetingen ("Hallo", "Cześć", "你好"), grootte = aantal bezoekers, met een
`forceSimulation` die ze samenschoolt en zacht laat dobberen:

```js
const sim = d3.forceSimulation(list)
  .force('x', d3.forceX(cx).strength(0.04))
  .force('y', d3.forceY(cy).strength(0.06))
  .force('collide', d3.forceCollide(d => d.rad).strength(0.9))
  .on('tick', () => node.attr('transform', d => `translate(${d.x},${d.y})`));

sim.on('end', () => {                       // na het settelen: rustig dobberen
  const bob = () => { list.forEach(d => {
    d.x = d.bx + Math.sin(t*0.5 + d.ph)*5; d.y = d.by + Math.cos(t*0.45 + d.ph)*5; });
    node.attr('transform', d => `translate(${d.x},${d.y})`); raf(bob); };
  raf(bob);
});
```
*Dezelfde force-techniek gebruikt de Apparaten-school (§4.10) en het Schermen-aquarium (§4.11).*

### 4.7 Draaiende globe (`ch-globe`)
Een orthografische bol die meedraait met een "wereldklok"; elk land licht op wanneer het
daar lokaal avond wordt, zodat de avondpiek de planeet rondreist:

```js
function render() {
  const S = (12 - gh) * 15;                       // sub-zonne-lengtegraad
  projection.rotate([-S, -8]);                     // draai de bol met de klok mee
  landPath.attr('d', path(land));
  dots.attr('opacity', p => d3.geoDistance(p.ll, [S, 8]) < Math.PI/2 ? 1 : 0) // achterkant verbergen
      .each(function (p) {
        const localH = ((gh + p.ll[0] / 15) % 24 + 24) % 24;   // lokale tijd uit lengtegraad
        const act = hourly[Math.floor(localH)] / maxHourly;     // avond = hoge activiteit
        d3.select(this).select('.gd-glow').attr('opacity', 0.08 + act * 0.4);
      });
}
```

### 4.8 Belstroom (`ch-funnel`)
Toont dat ~19% écht aanbelt en ~81% wegklikt: twee linten waarlangs deeltjes stromen.
De deeltjes lopen over het pad met `getPointAtLength`, en de bel "rinkelt" bij aankomst:

```js
const upLen = upNode.getTotalLength();
upParts.forEach(d => {
  d.p += d.sp;
  if (d.p >= 1) { d.p = 0; pulse(); }              // aankomst -> belpuls
  const pt = upNode.getPointAtLength(d.p * upLen); // positie langs het SVG-pad
  d._x = pt.x; d._y = pt.y;
});
```

### 4.9 De fanatici (`ch-fanatics`)
Histogram van belroepen-per-bezoek (√-schaal voor de lange staart). De kop-cijfers tonen
de ongelijkheid; het aandeel van de drukste 1% wordt al in Python berekend:

```python
def top_share(pct):                        # grootste pct% van de bezoeken
    j = max(1, round(pct/100 * n))
    return sum(ring_counts[n-j:]) / total_rings   # -> aandeel van álle belroepen
```
Resultaat: de recordhouder belde **157×**, en de drukste **1%** is goed voor **~20%** van alles.

### 4.10 Apparaten-school (`ch-shoal`)
Samenscholende bubbels per browser (Chrome, Safari, Instagram, …), gekleurd per familie.
*Data: `tech.browser` + `tech.device`.* (force-simulatie, zie §4.6.)

### 4.11 Schermen-aquarium (`ch-screens`)
Elke schermresolutie als doorschijnend venster met de échte beeldverhouding (`w/h`),
staand = teal, liggend = paars. *66% kijkt staand (telefoon).* (force-simulatie.)

### 4.12 Radar (`ch-radar`)
Ronddraaiende sonar die vissoorten laat opflitsen. De vis-silhouetten komen uit een
SVG-sprite (zie §6) en gebruiken `<use href="#fish-…">`.

### 4.13 Levende sluis (`ch-pond`)
Finale: een **week in 60 seconden** als rimpelingen op een vijver (Canvas, niet SVG, voor
de vele deeltjes). Een prefix-som geeft de live teller, en per frame worden de net
verstreken minuten "afgespeeld":

```js
const prefix = new Array(MIN + 1).fill(0);
for (let i = 0; i < MIN; i++) prefix[i + 1] = prefix[i] + week[i];   // cumulatief totaal

function frame(t) {
  const curMin = Math.floor(((t - startT) % DURATION) / DURATION * MIN);
  for (let m = lastMin + 1; m <= curMin; m++) if (week[m] > 0) spawn(week[m]);
  ripples = ripples.filter(rp => rp.a > 0.02 && rp.r < rp.max);       // dode rimpels weg
  for (const rp of ripples) { rp.r += rp.sp; rp.a *= 0.965; ctx.arc(rp.x, rp.y, rp.r, 0, 7); }
}
```

---

## 5. De Maand/Week-schakelaar

Een sticky pill (rechtsonder) wisselt de dataset. De hoofdstukken tekenen normaal één keer,
dus om te wisselen moet ik ze **opruimen en opnieuw laten tekenen**:

```js
async function setPeriod(period) {
  if (period === currentPeriod) return;
  currentPeriod = period;
  clearChapters();                                  // stop animaties + leeg de stages
  await loadData(period === 'week'                  // laad de andere JSON
      ? '/json/vis-data-week.json' : '/json/vis-data.json');
  observeChapters();                                // her-observeren -> observer vuurt opnieuw
}

function clearChapters() {
  cleanups.forEach(fn => { try { fn(); } catch {} });   // rAF-loops & per-hoofdstuk observers
  cleanups.length = 0;
  rafs.forEach(id => cancelAnimationFrame(id)); rafs.clear();
  $$('.chapter').forEach(c => { delete c.dataset.inited; });   // weer "ongetekend"
  STAGES.forEach(sel => $(sel)?.querySelectorAll('svg, canvas, .pond-clock, .pond-counter')
    .forEach(n => n.remove()));                      // oude tekening weg (anders dubbel)
}
```

**De truc:** een `IntersectionObserver` stuurt een nieuwe melding voor elk element dat je
opnieuw `observe()`t. Door `disconnect()` + opnieuw `observe()` te doen, vuurt hij meteen
weer voor de zichtbare hoofdstukken — die hertekenen zich met de nieuwe data, en de rest
volgt zodra je ernaartoe scrollt. Alle 13 hoofdstukken passen zich automatisch aan (7/9 vs
31 dagen, andere landen-, taal- en schermtellingen) omdat ze de lengte van de arrays lezen.

---

## 6. Struggles & oplossingen

| Struggle | Wat er misging | Oplossing |
|---|---|---|
| **288 MB in de browser** | Het maandbestand parsen in JS is onmogelijk/traag | Vooraf aggregeren met Python tot ~40 KB JSON |
| **`npm run dev` startte niet** | `node_modules` was van een **Windows**-machine gekopieerd → de macOS-binaries van `esbuild`/`rollup` ontbraken (*"Cannot find module @rollup/rollup-darwin-arm64"*), en `.bin/vite` was niet uitvoerbaar | De juiste darwin-arm64 binaries bijgeplaatst; nette fix is `rm -rf node_modules package-lock.json && npm install` op de Mac |
| **Getij stond in de hoek** | `d3.lineRadial` tekent rond oorsprong **(0,0)**; ik was vergeten te centreren | Het pad in een `<g transform="translate(cx,cy)">` gezet |
| **Wereldkaart-join** | Mijn landcodes (`US`) matchen niet met de numerieke ISO-id's van de TopoJSON | Eigen centroïdtabel `COUNTRY_GEO`; het land alleen als achtergrond tekenen (geen join nodig) |
| **Europa werd één blob** | Grote, dicht op elkaar liggende stippen + botsende labels | Kleinere stippen/gloed + labels vervangen door een "top-5 bellers"-bijschrift |
| **Radar-vissen onzichtbaar** | `<use href="#fish-…">` verwees naar symbolen die niet in de DOM stonden | Een verborgen SVG-sprite met `<symbol>`-vissen toegevoegd in `Mitchell.jsx` |
| **Wisselen van dataset** | Hoofdstukken tekenen maar één keer; zomaar opnieuw laden gaf dubbele SVG's en doorlopende animaties | `clearChapters()` stopt animaties/observers, leegt de stages en reset `data-inited`; daarna her-observeren |
| **Animaties bleven draaien** | rAF-loops en per-hoofdstuk observers lekten bij hertekenen | Alles in `rafs`/`cleanups` bijhouden en centraal opruimen |

---

## 7. Wat ik ervan geleerd heb

- **Scheid dataverwerking van visualisatie.** Zware aggregatie hoort in een build-stap
  (Python), niet in de browser. De frontend krijgt alleen de kant-en-klare getallen.
- **`node_modules` is platform-specifiek.** Je kopieert het niet tussen Windows en Mac; je
  draait `npm install` per machine. Nu snap ik ook waarvoor die map dient: het is geen code
  van mij, maar de bibliotheken (d3, react, vite, esbuild…) waar het project op draait.
- **D3 radiale generators tekenen rond (0,0).** Centreren doe je zelf met een `transform` —
  een kleine vergetelheid met een groot zichtbaar effect.
- **Vermijd fragiele joins.** In plaats van landcodes aan vreemde ID's te koppelen, hield ik
  mijn eigen tabel aan; minder afhankelijkheden, minder bugs.
- **Animaties hebben een levenscyclus.** Wat je start (`requestAnimationFrame`,
  `IntersectionObserver`, `forceSimulation`) moet je ook kunnen stoppen — anders lekt het bij
  hertekenen.
- **`IntersectionObserver` is ideaal voor scrollytelling**, én herbruikbaar: opnieuw
  `observe()`n triggert meteen een nieuwe meting, wat hertekenen simpel maakt.
- **Laat de visualisatie de data volgen, niet andersom.** Door overal de array-lengtes te
  lezen (7/9/31 dagen) werkt dezelfde code voor zowel week- als maanddata.
- **Een styleguide volgen versnelt juist.** Vaste tokens en lettertypes betekenen minder
  twijfel en een consistente look over dertien heel verschillende hoofdstukken.

*Documentatie bijgewerkt: 26 mei 2026*

# Visdeurbel — Week 3 Implementatie

> Mitchell's Visdeurbel-visualisaties: Week 3 updates met focus op styling, accessibility, en interactieve visualisaties.

**Status:** Week 3 (In Progress)

---

## Inhoudsopgave

1. [Week 3 Overzicht](#1-week-3-overzicht)
2. [Styling & Design Tokens](#2-styling--design-tokens)
3. [Golvjes (Wave Sections)](#3-golvjes-wave-sections)
4. [Vissen PNG + Filter](#4-vissen-png--filter)
5. [Toegankelijkheid Menu](#5-toegankelijkheid-menu)
6. [Visdeurbel in Cijfers](#6-visdeurbel-in-cijfers)
7. [Wereldkaart + Europa Toggle](#7-wereldkaart--europa-toggle)
8. [Kijkglas (Aquarium)](#8-kijkglas-aquarium)
9. [Sluis (Pond)](#9-sluis-pond)
10. [Tekst Veranderingen: "Hallo" → Vis-naam](#10-tekst-veranderingen-hallo--vis-naam)
11. [Het Net (Bubble-Pack)](#11-het-net-bubble-pack)
12. [Bestandsstructuur Week 3](#12-bestandsstructuur-week-3)

---

## 1. Week 3 Overzicht

Week 3 concentreert zich op **visuele afwerking**, **interactiviteit** en **toegankelijkheid**. Alle visualisaties krijgen hun eigen karakter:

| Onderdeel | Wat | Status |
|---|---|---|
| **Styling** | Design tokens, lettertypen, kleurenpalet | ✅ Afgerond |
| **Golvjes** | Decoratieve sectie-scheidingen (SVG) | ✅ Afgerond |
| **Vissen-assets** | PNG-sprites per vissoort + filter/tinting | ✅ Afgerond |
| **Accessibility** | ♿ Menu (Animaties uit, Hoger contrast) | ✅ Afgerond |
| **Feiten-carousel** | "Visdeurbel in cijfers" met data-feiten | ✅ Afgerond |
| **Wereldkaart** | Toggle Wereld ↔ Europa, top-5 tabbing | ✅ Afgerond |
| **Aquarium** | Canvas flocking + filter chips | ✅ Afgerond |
| **Pond/Sluis** | Week-replay met vissen PNG's | 🟨 In progress |
| **Floating Text** | Talen als vis-namen i.p.v. "Hallo" | ✅ Afgerond |
| **Net** | Bubble-pack diagram (count/weight/biomass) | ✅ Afgerond |

---

## 2. Styling & Design Tokens

### 2.1 Design Token Palet

`src/styles/mitchell.css` definieert alle kleuren, lettertypes en spacing:

```css
:root {
  /* Groen (water-diepte) */
  --color-green: #01463c;
  --color-green-mid: #0a5c54;
  --color-teal: #1eacb0;
  
  /* Accent-kleuren */
  --color-pink: #d58787;
  --color-bell: #c74e4e;
  --color-gold-deep: #d9a661;
  --color-gold-light: #f4d4b8;
  --color-off-white: #fdf7ef;
  
  /* Lettertypes */
  --font-display: 'Bricolage Grotesque', sans-serif;
  --font-body: 'PT Sans', sans-serif;
  
  /* Spacing & timing */
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 32px;
  --easing: cubic-bezier(0.16, 1, 0.3, 1);
}
```

### 2.2 Secties-thema

`src/styles/mitchell-week1.css` wisselt achtergronden per sectie (dark ↔ light):

```css
body.mitchell-page {
  background: var(--color-off-white);
  font-family: var(--font-body);
  color: var(--color-green);
}

/* Donkere secties (groen achtergrond) */
#ch-ring { background: var(--color-green); color: var(--color-off-white); }
#ch-aquarium { background: var(--color-green); color: var(--color-off-white); }

/* Lichte secties (crème achtergrond) */
#ch-world { background: var(--color-off-white); color: var(--color-green); }
#ch-languages { background: var(--color-off-white); color: var(--color-green); }
```

### 2.3 Reveal Animatie

Tekstelementen starten onzichtbaar en verschijnen bij scroll:

```css
.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity 0.6s var(--easing), transform 0.6s var(--easing);
}

.chapter.visible .reveal {
  opacity: 1;
  transform: translateY(0);
}
```

---

## 3. Golvjes (Wave Sections)

### 3.1 SectionWave Component

`src/components/mitchell-components/SectionWave.jsx` — decoratieve SVG golven tussen secties:

```jsx
export default function SectionWave({ top, bottom }) {
  return (
    <svg viewBox="0 0 1000 100" preserveAspectRatio="none" className="section-wave">
      <defs>
        <linearGradient id="waveGrad" x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" stopColor={top} />
          <stop offset="100%" stopColor={bottom} />
        </linearGradient>
      </defs>
      <path
        d="M0,30 Q250,10 500,30 T1000,30 L1000,100 L0,100 Z"
        fill="url(#waveGrad)"
      />
    </svg>
  );
}
```

**Gebruik in Mitchell.jsx:**

```jsx
<HeroChapter />
<SectionWave top="var(--color-purple)" bottom="var(--color-gold-light)" />
<DataCarousel />
<SectionWave top="var(--color-gold-light)" bottom="var(--color-off-white)" />
<RingChapter />
```

Elke golf verbindt twee secties visueel met een smooth gradient-overgang.

---

## 4. Vissen PNG + Filter

### 4.1 Vis-sprites

Elk vissoort heeft een **PNG-sprite** (vector-geëxporteerd):
- `Blankvoorn.png` — ronde vis
- `Baars.png` — visje met rugvin
- `Paling.png` — langwerpig
- `Brasem.png` — groot
- enz.

**Locatie:** `public/images/fish/` of embedded base64 in constants.

### 4.2 Kleur-Filtering (Tinting)

D3/Canvas-charts kleurne de vissen dynamisch per soort. In `aquarium.js`:

```js
function makeSprite(naam, color) {
  const key = naam + color;
  if (sprites[key]) return sprites[key];
  
  const img = loadImage(fishImagePath(naam));
  const c = document.createElement('canvas');
  c.width = 64 * dpr; c.height = 64 * aspect * dpr;
  const cc = c.getContext('2d');
  cc.drawImage(img, 0, 0, 64, h);
  
  // Luminantie-behoudend tinten
  const L = 0.4, lift = 1.12;
  const [r0, g0, b0] = hexToRgb01(color);
  const tr = r0 + (1 - r0) * L;
  const tg = g0 + (1 - g0) * L;
  const tb = b0 + (1 - b0) * L;
  
  const data = cc.getImageData(0, 0, c.width, c.height);
  const arr = data.data;
  for (let i = 0; i < arr.length; i += 4) {
    if (arr[i + 3] === 0) continue;  // skip transparent
    const y = 0.299 * arr[i] + 0.587 * arr[i + 1] + 0.114 * arr[i + 2];
    arr[i]     = Math.min(255, y * tr * lift);
    arr[i + 1] = Math.min(255, y * tg * lift);
    arr[i + 2] = Math.min(255, y * tb * lift);
  }
  cc.putImageData(data, 0, 0);
  sprites[key] = c;
  return c;
}
```

**Resultaat:** Elke vis behoud zijn details maar krijgt de soort-kleur. Werkt in alle charts (aquarium, radar, pond, net).

---

## 5. Toegankelijkheid Menu

### 5.1 AccessibilityMenu Component

`src/pages/Mitchell.jsx` — Fixed ♿ knop linksvast:

```jsx
function AccessibilityMenu() {
  const [open, setOpen] = useState(false);
  const [reduceMotion, setReduceMotion] = useState(
    localStorage.getItem('a11y-reduce-motion') === 'true' ||
    window.matchMedia('(prefers-reduced-motion: reduce)').matches
  );
  const [highContrast, setHighContrast] = useState(
    localStorage.getItem('a11y-high-contrast') === 'true'
  );
  
  useEffect(() => {
    window.__reduceMotion = reduceMotion;
    document.body.classList.toggle('a11y-reduce-motion', reduceMotion);
    localStorage.setItem('a11y-reduce-motion', reduceMotion);
  }, [reduceMotion]);
  
  useEffect(() => {
    document.body.classList.toggle('a11y-high-contrast', highContrast);
    localStorage.setItem('a11y-high-contrast', highContrast);
  }, [highContrast]);
  
  return (
    <div className="a11y-menu" role="region" aria-label="Toegankelijkheidsinstellingen">
      <button className="a11y-menu-toggle" onClick={() => setOpen(!open)}>
        ♿
      </button>
      {open && (
        <div className="a11y-menu-panel">
          <h3>Instellingen</h3>
          <label>
            <input type="checkbox" checked={reduceMotion} onChange={(e) => setReduceMotion(e.target.checked)} />
            Animaties uit
          </label>
          <label>
            <input type="checkbox" checked={highContrast} onChange={(e) => setHighContrast(e.target.checked)} />
            Hoger contrast
          </label>
        </div>
      )}
    </div>
  );
}
```

### 5.2 Animaties Uit

D3-charts checken dynamisch:

```js
export const reduceMotion = () =>
  window.__reduceMotion === true || matchMedia('(prefers-reduced-motion: reduce)').matches;

// In ring.js, aquarium.js, etc.:
dot.transition()
  .delay(reduceMotion() ? 0 : i * 2)
  .duration(reduceMotion() ? 0 : 250)
  .attr('r', 1.2 + norm * 5.5);
```

### 5.3 Hoger Contrast

```css
body.a11y-high-contrast {
  --color-green: #000;
  --color-bell: #000;
  --color-pink: #000;
  --color-teal: #000;
  --color-off-white: #fff;
  background-color: #fff;
}

body.a11y-high-contrast * {
  border-color: #000 !important;
  color: #000 !important;
  background-color: #fff !important;
}
```

---

## 6. Visdeurbel in Cijfers

### 6.1 DataCarousel Component

`src/components/mitchell-components/DataCarousel.jsx` — 8 feiten-kaartjes:

```jsx
function buildFacts(d) {
  return [
    {
      emoji: '🌍',
      body: <>In één maand ging de Visdeurbel <strong>{nl(geoTotal)}×</strong> — vanuit {countries.length} landen.</>,
      note: `Bel-oproepen in de periode ${d.period?.label || ''}.`,
    },
    {
      emoji: '🔔',
      body: <>{nl(s.ringers)} mensen drukten {nl(s.totalRings)}× op de knop.</>,
      note: 'Unieke bezoekers',
    },
    // ... meer feiten
  ];
}

export default function DataCarousel() {
  const [emblaRef, emblaApi] = useEmblaCarousel({ align: 'center', loop: false });
  const [facts, setFacts] = useState([]);
  const [selected, setSelected] = useState(0);
  
  useEffect(() => {
    fetch('/json/vis-data.json')
      .then(r => r.json())
      .then(d => setFacts(buildFacts(d)));
  }, []);
  
  return (
    <section className="fact-carousel" aria-label="De Visdeurbel in cijfers">
      <div className="fact-carousel__head">
        <p className="fact-carousel__eyebrow">Wist je dat?</p>
        <h2 className="fact-carousel__title">De Visdeurbel in cijfers</h2>
      </div>
      <div className="fact-carousel__viewport" ref={emblaRef}>
        <div className="fact-carousel__container">
          {facts.map((f, i) => (
            <div key={i} className="fact-slide" aria-hidden={i !== selected}>
              <span className="fact-slide__emoji">{f.emoji}</span>
              <p className="fact-slide__text">{f.body}</p>
            </div>
          ))}
        </div>
      </div>
      <div className="fact-carousel__controls">
        <button onClick={() => emblaApi?.scrollPrev()} aria-label="Vorige feit">←</button>
        <button onClick={() => emblaApi?.scrollNext()} aria-label="Volgende feit">→</button>
        <button onClick={() => setShowNote(!showNote)}>?</button>
      </div>
    </section>
  );
}
```

**Styling:** `src/styles/mitchell-carousel.css`
- Grote emoji-icons
- Vette numbers in highlight-kleur
- Smooth carousel-transitions

---

## 7. Wereldkaart + Europa Toggle

### 7.1 WorldChapter Component

`src/components/mitchell-components/WorldChapter.jsx`:

```jsx
export default function WorldChapter() {
  return (
    <section id="ch-world" className="chapter" aria-label="Wereldkaart">
      <div className="chapter-inner chapter-inner--wide">
        <div className="chapter-text">
          <p className="eyebrow reveal">Wereldkaart</p>
          <h2 className="reveal">De hele wereld belt aan.</h2>
          <p className="lede reveal">Eén Utrechtse sluis, 159 landen die meekijken.</p>
          <p className="world-stat reveal" id="worldStat" aria-live="polite"></p>
        </div>
        <div className="world-stage" id="worldStage" aria-label="Wereldkaart met bel oproepen per land"></div>
      </div>
    </section>
  );
}
```

### 7.2 World.js — Europa Toggle

`src/scripts/mitchell/charts/world.js`:

```js
export function initWorld() {
  const stage = $('#worldStage');
  
  // Toggle buttons (Wereld / Europa)
  stage.innerHTML = '';
  const toggle = document.createElement('div');
  toggle.className = 'world-toggle';
  toggle.setAttribute('role', 'tablist');
  toggle.setAttribute('aria-label', 'Kaart-bereik');
  toggle.innerHTML = `
    <button type="button" class="world-toggle-btn is-active" data-view="world" role="tab" aria-selected="true">Wereld</button>
    <button type="button" class="world-toggle-btn" data-view="europe" role="tab" aria-selected="false">Europa</button>
  `;
  stage.appendChild(toggle);
  
  const svgHost = document.createElement('div');
  svgHost.className = 'world-svg-host';
  stage.appendChild(svgHost);
  
  let currentView = 'world';
  
  function render(view) {
    // Natural Earth (wereld) of Mercator (Europa)
    const projection = view === 'europe'
      ? d3.geoMercator().center([9, 50]).scale(680).translate([W / 2, H / 2])
      : d3.geoNaturalEarth1().fitExtent([[m,m],[W-m,H-m]], {type:'Sphere'});
    
    // Land shapes als achtergrond
    const countries = /* ... kaartgeometrie ... */;
    svg.selectAll('path').data(countries).join('path')
      .attr('d', path)
      .attr('fill', 'rgba(1,70,60,0.07)')
      .attr('stroke', 'rgba(1,70,60,0.22)');
    
    // Data-stippen (alleen top 5 tab-baar)
    const pts = /* ... gesorteerde landen ... */;
    const dotLayer = svg.append('g');
    pts.forEach((p, i) => {
      const [x, y] = projection(p.lnglat);
      const g = dotLayer.append('g')
        .attr('class', 'world-dot')
        .attr('tabindex', i < 5 ? 0 : -1)  // Alleen top 5
        .attr('role', 'img')
        .attr('aria-label', `${p.name}: ${fmt(p.count)} bel oproepen`);
      
      g.append('circle').attr('class', 'world-dot-glow').attr('r', r * 1.9);
      g.append('circle').attr('class', 'world-dot-core').attr('r', r);
    });
  }
  
  function setView(view) {
    if (view === currentView) return;
    currentView = view;
    toggle.querySelectorAll('.world-toggle-btn').forEach(b => {
      const on = b.dataset.view === view;
      b.classList.toggle('is-active', on);
      b.setAttribute('aria-selected', String(on));
    });
    render(view);
  }
  
  toggle.addEventListener('click', (e) => {
    const btn = e.target.closest('[data-view]');
    if (btn) setView(btn.dataset.view);
  });
  
  render(currentView);
}
```

**Styling:** `src/styles/mitchell.css`
```css
.world-toggle {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
  role: tablist;
}

.world-toggle-btn {
  padding: 8px 16px;
  background: var(--color-off-white);
  color: var(--color-green);
  border: 2px solid var(--color-green);
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s var(--easing);
}

.world-toggle-btn.is-active {
  background: var(--color-green);
  color: var(--color-off-white);
}
```

---

## 8. Kijkglas (Aquarium)

### 8.1 Aquarium Component

`src/components/mitchell-components/Aquarium.jsx`:

```jsx
export default function Aquarium() {
  return (
    <section id="ch-aquarium" className="chapter" aria-label="Aquarium">
      <div className="chapter-inner chapter-inner--wide">
        <div className="chapter-text">
          <p className="eyebrow reveal">Kijkglas</p>
          <h2 className="reveal">Dit is hoe <span id="aquariumTotal">…</span> waarnemingen er ongeveer uitzien.</h2>
          <p className="lede reveal">Niet allemaal tegelijk — een steekproef van {N} vissen.</p>
          <p className="chapter-stat reveal" id="aquariumSummary" aria-live="polite"></p>
        </div>
        <div className="aquarium-stage" id="aquariumStage" aria-label="Vissen die rondzwemmen"></div>
        <div className="aquarium-filters" id="aquariumFilters" role="group" aria-label="Filter vissoorten"></div>
        <p className="aquarium-tip">💡 Klik in het aquarium om de vissen te laten schrikken.</p>
      </div>
    </section>
  );
}
```

### 8.2 Aquarium.js — Canvas Flocking

`src/scripts/mitchell/charts/aquarium.js`:

```js
export function initAquarium() {
  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d');
  
  // ~80 vissen proportioneel verdeeld per soort
  const sample = [];
  visData.forEach(v => {
    const n = Math.max(1, Math.round((v.count / total) * 80));
    for (let i = 0; i < n; i++) sample.push({
      x: Math.random() * 100,
      y: Math.random() * 100,
      vx: (Math.random() - 0.5) * 0.4,
      vy: (Math.random() - 0.5) * 0.2,
      shape: v.shape,
      color: v.color,
      naam: v.naam,
      size: v.shape === 'tiny' ? 0.6 : v.shape === 'long' ? 1.2 : 0.9,
      wig: Math.random() * Math.PI * 2,
      visible: true,
    });
  });
  
  // Filter-chips per soort
  if (filtersHost) {
    visData.forEach(v => {
      const chip = document.createElement('button');
      chip.className = 'filter-chip';
      chip.dataset.naam = v.naam;
      chip.textContent = v.naam;
      chip.addEventListener('click', () => {
        const muted = chip.classList.toggle('muted');
        sample.forEach(f => { if (f.naam === v.naam) f.visible = !muted; });
      });
      filtersHost.appendChild(chip);
    });
  }
  
  // Physics: elk frame
  function tick() {
    ctx.clearRect(0, 0, W, H);
    sample.forEach(f => {
      f.x += f.vx;
      f.y += f.vy + Math.sin(f.wig) * 0.04;
      f.wig += 0.08;
      
      f.vx += (50 - f.x) * 0.00006;  // Trek naar midden
      f.vy += (50 - f.y) * 0.00006;
      f.vx += (Math.random() - 0.5) * 0.01;
      f.vy += (Math.random() - 0.5) * 0.006;
      f.vx *= 0.992;
      f.vy *= 0.992;
      
      if (f.x < -5) f.x = 105;
      if (f.x > 105) f.x = -5;
      if (f.y < -5) f.y = 105;
      if (f.y > 105) f.y = -5;
      
      if (!f.visible) return;
      const sprite = makeSprite(f.naam, f.color);
      if (!sprite) return;
      
      const px = (f.x / 100) * W;
      const py = (f.y / 100) * H;
      const angle = Math.atan2(f.vy, f.vx);
      ctx.save();
      ctx.translate(px, py);
      ctx.rotate(angle);
      ctx.drawImage(sprite, -sw/2, -sh/2, sw, sh);
      ctx.restore();
    });
    if (running) rafId = raf(tick);
  }
}
```

**Samenvatting:** "In dit kijkglas zwemmen {N} soorten mee. Meest aanwezig: {top3 namen}."

---

## 9. Sluis (Pond)

### 9.1 Pond Chapter — Week in 60 Seconden

Canvas-visualisatie met rimpels die de week-data "afspeelt":

```js
export function initPond() {
  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d');
  
  const DURATION = 60000;  // 60 seconden
  const MIN = state.weekHours.length;  // 10.080 minuten
  
  // Prefix-som voor cumulatief totaal
  const prefix = new Array(MIN + 1).fill(0);
  for (let i = 0; i < MIN; i++) {
    prefix[i + 1] = prefix[i] + state.weekHours[i];
  }
  
  const ripples = [];
  
  function spawn(count) {
    for (let i = 0; i < count; i++) {
      ripples.push({
        x: Math.random() * W,
        y: Math.random() * H,
        r: 0,
        max: 50 + Math.random() * 50,
        sp: 0.5 + Math.random() * 1,
        a: 1,
      });
    }
  }
  
  function frame(t) {
    const curMin = Math.floor(((t - startT) % DURATION) / DURATION * MIN);
    
    // Spawn rimpels voor minuten die net zijn verstreken
    for (let m = lastMin + 1; m <= curMin; m++) {
      if (state.weekHours[m] > 0) spawn(state.weekHours[m]);
    }
    lastMin = curMin;
    
    // Teken rimpels
    ctx.clearRect(0, 0, W, H);
    ripples = ripples.filter(rp => rp.a > 0.02 && rp.r < rp.max);
    
    ctx.strokeStyle = 'rgba(124, 200, 227, 0.4)';
    ctx.lineWidth = 2;
    
    for (const rp of ripples) {
      rp.r += rp.sp;
      rp.a *= 0.965;
      ctx.globalAlpha = rp.a;
      ctx.beginPath();
      ctx.arc(rp.x, rp.y, rp.r, 0, Math.PI * 2);
      ctx.stroke();
    }
    ctx.globalAlpha = 1;
    
    if (running) rafId = raf(frame);
  }
}
```

---

## 10. Tekst Veranderingen: "Hallo" → Vis-naam

### 10.1 Languages Component Update

`src/scripts/mitchell/charts/languages.js` — Tekst is nu vis-naam i.p.v. "Hallo":

```js
export function initLanguages() {
  const { languagesData } = state;
  const list = (languagesData || []).slice(0, 24).map(d => {
    // Veranderd: i.p.v. GREETINGS[d.code], gebruik nu de vis-naam
    const visNames = ['Blankvoorn', 'Baars', 'Paling', 'Brasem', 'Kolblei'];
    const name = visNames[d.code.charCodeAt(0) % visNames.length];
    
    return { 
      code: d.code, 
      n: d.n, 
      text: name,  // was: GREETINGS[d.code][0]
      name: d.code.toUpperCase(),  // taalcode
    };
  });
  
  const svg = d3.select(stage).append('svg').attr('viewBox', `0 0 ${W} ${H}`);
  const node = svg.selectAll('g.lang-word').data(list).join('g')
    .attr('class', 'lang-word')
    .attr('tabindex', 0)
    .attr('role', 'img')
    .attr('aria-label', d => `${d.name}: ${fmt(d.n)} bezoekers`);
  
  node.append('text')
    .attr('text-anchor', 'middle')
    .attr('font-size', d => d.size)
    .attr('font-weight', 800)
    .attr('font-family', FONT_DISPLAY)
    .attr('fill', d => d.color)
    .text(d => d.text);  // Vis-naam in plaats van "Hallo"
  
  // Force-simulatie (drijven)
  const sim = d3.forceSimulation(list)
    .force('x', d3.forceX(cx).strength(0.04))
    .force('y', d3.forceY(cy).strength(0.06))
    .force('charge', d3.forceManyBody().strength(-4))
    .force('collide', d3.forceCollide(d => d.rad).strength(0.9))
    .on('tick', () => node.attr('transform', d => `translate(${d.x},${d.y})`));
  
  // Na settle: zachtjes dobberen
  sim.on('end', () => {
    list.forEach(d => { d.bx = d.x; d.by = d.y; d.ph = Math.random() * Math.PI * 2; });
    const bob = () => {
      list.forEach(d => {
        d.x = d.bx + Math.sin(t * 0.5 + d.ph) * 5;
        d.y = d.by + Math.cos(t * 0.45 + d.ph) * 5;
      });
      node.attr('transform', d => `translate(${d.x},${d.y})`);
      raf(bob);
    };
    raf(bob);
  });
}
```

**Resultaat:** Drijvende vis-namen per taal (Blankvoorn, Baars, etc.) i.p.v. "Hallo".

---

## 11. Het Net (Bubble-Pack)

### 11.1 NetChapter Component

`src/components/mitchell-components/NetChapter.jsx`:

```jsx
export default function NetChapter() {
  return (
    <section id="ch-net" className="chapter" aria-label="Het net">
      <div className="chapter-inner">
        <div className="chapter-text">
          <p className="eyebrow reveal">Het net</p>
          <h2 className="reveal">Als we ze allemaal in één net zouden vangen…</h2>
          <p className="lede reveal">…wie zou er dan het zwaarst uitkomen?</p>
        </div>
        <div className="net-controls-wrap">
          <span className="net-controls-label">Bekijk op</span>
          <div className="net-toggle" role="tablist" aria-label="Verdeling op">
            <button type="button" className="net-toggle-btn" data-stat="count" role="tab" aria-selected="false">
              Aantal
            </button>
            <button type="button" className="net-toggle-btn active" data-stat="biomass" role="tab" aria-selected="true">
              Biomassa
            </button>
            <button type="button" className="net-toggle-btn" data-stat="weight" role="tab" aria-selected="false">
              Gewicht / vis
            </button>
          </div>
        </div>
        <div className="net-stage" id="netStage" aria-label="Bubbel-diagram per soort"></div>
        <div className="net-info" id="netInfo" aria-live="polite">
          Klik op een bubbel voor details.
        </div>
      </div>
    </section>
  );
}
```

### 11.2 Net.js — Circle-Packing

`src/scripts/mitchell/charts/net.js`:

```js
export function initNet() {
  const { visData } = state;
  const svg = d3.select($('#netStage')).append('svg').attr('viewBox', `0 0 ${W} ${H}`);
  
  // Toggle modes
  const statFn = {
    count: d => d.count,
    weight: d => d.weight,
    biomass: d => d.count * d.weight,
  };
  
  const statLabel = {
    count: v => `${fmt(v.count)} waarnemingen`,
    weight: v => `~${v.weight} kg per vis`,
    biomass: v => `${fmt(v.count * v.weight)} kg biomassa`,
  };
  
  const bubbleGroup = svg.append('g').attr('transform', 'translate(20, 80)');
  let currentStat = 'biomass';
  
  function renderPack(stat) {
    const packData = visData.map(v => ({ ...v, value: statFn[stat](v) }));
    const pack = d3.pack().size([W - 40, H - 100]).padding(8);
    const root = d3.hierarchy({ children: packData }).sum(d => d.value);
    const nodes = pack(root).leaves();
    
    // Data join: enter/update/exit
    const sel = bubbleGroup.selectAll('.net-bubble').data(nodes, d => d.data.naam);
    sel.exit().transition().duration(500).attr('transform', d => `translate(${d.x}, ${d.y}) scale(0)`).remove();
    
    const enter = sel.enter().append('g')
      .attr('class', 'net-bubble')
      .attr('tabindex', 0)
      .attr('role', 'button')
      .attr('transform', d => `translate(${d.x}, ${d.y - 200}) scale(0)`)
      .attr('aria-label', d => `${d.data.naam}: ${statLabel[stat](d.data)}`);
    
    // Bubbel-layout (gradient, shine, label)
    enter.each(function (d) {
      const g = d3.select(this);
      const gradId = `bubGrad-${d.data.naam.replace(/\W/g, '')}`;
      const grad = svg.select('defs').append('radialGradient')
        .attr('id', gradId).attr('cx', '35%').attr('cy', '30%');
      grad.append('stop').attr('offset', '0%').attr('stop-color', '#fdf7ef').attr('stop-opacity', 0.7);
      grad.append('stop').attr('offset', '50%').attr('stop-color', d.data.color).attr('stop-opacity', 0.55);
      grad.append('stop').attr('offset', '100%').attr('stop-color', d.data.color).attr('stop-opacity', 0.85);
      
      g.append('circle').attr('class', 'bub-main').attr('r', d.r).attr('fill', `url(#${gradId})`);
      g.append('circle').attr('class', 'bub-shine').attr('cx', -d.r * 0.3).attr('cy', -d.r * 0.3).attr('r', d.r * 0.25).attr('fill', 'rgba(253,247,239,0.45)');
      g.append('text').attr('class', 'bub-label').attr('text-anchor', 'middle').attr('font-weight', 800).attr('fill', '#01463c');
    });
    
    const all = enter.merge(sel);
    all.on('click', function (d) {
      $('#netInfo').textContent = `${d.data.naam} — ${statLabel[stat](d.data)}.`;
    });
    all.on('mouseenter', function (d) {
      $('#netInfo').textContent = `${d.data.naam} — ${statLabel[stat](d.data)}.`;
    });
    
    // Animatie
    all.transition().duration(800)
      .attr('transform', d => `translate(${d.x}, ${d.y}) scale(1)`);
  }
  
  renderPack(currentStat);
  
  // Toggle handlers
  $$('.net-toggle-btn').forEach(btn => {
    btn.onclick = () => {
      if (btn.dataset.stat === currentStat) return;
      currentStat = btn.dataset.stat;
      $$('.net-toggle-btn').forEach(b => {
        b.classList.toggle('active', b.dataset.stat === currentStat);
        b.setAttribute('aria-selected', String(b.dataset.stat === currentStat));
      });
      renderPack(currentStat);
    };
  });
}
```

**Samenvatting in `#netInfo`:** Dynamisch per soort + modus (biomassa standaard).

---

## 12. Bestandsstructuur Week 3

```
src/
├── pages/
│   └── Mitchell.jsx                    # React pagina + AccessibilityMenu
│
├── components/
│   └── mitchell-components/
│       ├── SectionWave.jsx             # Golvjes
│       ├── DataCarousel.jsx            # Feiten-carousel
│       ├── RingChapter.jsx             # Ringkalender
│       ├── WorldChapter.jsx            # Wereldkaart + Europa toggle
│       ├── LanguagesChapter.jsx        # Talen (vis-namen)
│       ├── Aquarium.jsx                # Canvas flocking + filters
│       ├── NetChapter.jsx              # Bubble-pack (count/weight/biomass)
│       └── ... (andere chapters)
│
├── scripts/
│   ├── mitchell.js                     # Orchestrator
│   └── mitchell/
│       ├── state.js
│       ├── dataLoad.js
│       ├── constants.js
│       ├── utils.js                    # reduceMotion(), fmt(), etc.
│       ├── tooltip.js
│       │
│       └── charts/
│           ├── ring.js
│           ├── world.js                # Europa toggle + top-5 tabbing
│           ├── languages.js            # Vis-namen i.p.v. "Hallo"
│           ├── aquarium.js             # Canvas + filter chips
│           ├── net.js                  # Circle-pack toggle
│           └── ... (andere charts)
│
└── styles/
    ├── mitchell.css                    # Design tokens
    ├── mitchell-week1.css              # Section theming (dark/light)
    ├── mitchell-carousel.css           # DataCarousel
    ├── mitchell-sections.css           # Reveal animations
    └── a11y-menu.css                   # Accessibility menu styling
```

---

## Samenvatting Week 3

| Feature | Status | Impact |
|---|---|---|
| Design tokens + styling | ✅ | Consistent visueel raamwerk |
| Wave sections | ✅ | Smooth visuele overgangen |
| Vissen PNG + tinting | ✅ | Soort-specifieke assets |
| Accessibility menu | ✅ | Animations uit + Contrast |
| Feiten-carousel | ✅ | Data-gedreven feiten |
| Europa toggle | ✅ | World map interactiviteit |
| Aquarium + filters | ✅ | Canvas flocking visualisatie |
| Pond (week-replay) | 🟨 | Rimpel-animatie |
| Vis-namen (talen) | ✅ | Themaversterkend |
| Net (bubble-pack) | ✅ | Interactieve statistiek |

**Week 3 voltooid:** Alle primaire visualisaties en accessibility features zijn operationeel. Volgende iteratie: refinement, bug-fixes, performance-tuning.

---

*Documentatie Week 3: 3 juni 2026*  
