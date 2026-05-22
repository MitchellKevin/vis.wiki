# Gesprek 1
18-05-26
---
## Projectsamenvatting

### Gesprekken & Planning

- Normale gesprekken met de coach zijn op maandag.
- Afwijkende data:
  - **26 mei om 11:00** — meeting met de coach
  - **2 juni om 11:00** — meeting met de coach
  - **8 juni om 11:00** — meeting met de coach
- Tussen **maart en juni** is hij actief.
- Nog bespreken:
  - Welk framework gebruikt gaat worden
  - Cyd-gesprek

---

## Projectdoel

Het doel van het project is een interactieve ervaring rondom vissen en een sluisinstallatie.

Wanneer er een vis “voor de deur staat”, moet er op een bel gedrukt kunnen worden zodat de machinist de sluis kan openen.

Daarnaast moet data verzameld en gevisualiseerd worden rondom bezoekers en vissen.

---

## Data & Analyse

### Verzamelde data

De data wordt anoniem verzameld via **Umami**.

### Voorbeelden van opgeslagen informatie
- Locatiegegevens
- Browser
- Operating system
- Laatst gezien

De data kan snel omgezet worden naar JSON.

---

## Belangrijke bestanden

### `event_data.csv`
- Bevat veel uitgebreide informatie
- Minder overzichtelijk

### `website_event.csv`
- Beknoptere dataset
- `language` geeft aan in welke taal de website staat

---

## Overige technische punten

- Data gebruikt Unix Timestamps
- Er zit een limiet (“cap”) op van 3000 records
- Daarna worden gegevens doorgestuurd naar YT

---

## Mogelijke Functionaliteiten

### Data-inzichten
- Hoe vaak bepaalde vissen voorkomen
- Welke tijdstippen het populairst zijn
- Drukte per dag analyseren

---

## Visualisaties

Ideeën:
- Interactieve map
- Een tank/aquarium met drukte-indicatie
- Aantal vissen gebaseerd op drukte van de dag
- Bewegende bubbels of visuele effecten

---

## Doelgroep

- Gericht op **alle leeftijden**

---

## Design & Styling

- In de bestaande huisstijl blijven
- Gebruik van het Google Font:
  - **Bricolage** (variable font)

Belangrijk:
- Foto’s niet allemaal tegelijk tonen, omdat het er veel zijn

---

## Techniek

- Huidige omgeving:
  - WordPress / PHP
- Verdere tech stack maakt niet veel uit

---

## Testen

Nog uitvoeren:
- User tests
- Toegankelijkheidstest (WCAG)

---

## Oplevering

Benodigd:
- Goede README
- `CONTRIBUTIONS.md`
- GitHub-link
- Live link naar het project

---

## Betrokkenen

- Peter
- Paul


# Gesprek 2
22-05-26
---

## Testplan

### Tijdlijn
<img width="450" alt="testplan-gesprek1" src="https://github.com/user-attachments/assets/2e4b9a00-2942-4deb-894d-024109f40907" />


- Welke data zou je liever willen voor deze visualisatie? - gemiddeld per dag/week/maand?
- Is de kleur van de achtergrond oke? is er een extra kleur die we zouden kunnen gebruiken? naast paars/groen/lichtgoud.
- Responsiveness: AM en PM? of zo houden?
