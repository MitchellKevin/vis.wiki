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




---

## Samenvatting
 
De sessie opende met twee overkoepelende aandachtspunten die als leidraad gelden voor het verdere proces: alles moet op één scherm passen, en de presentatie vraagt nog voorbereiding.
 
### Ontwerp Nienke
 
Het geheel oogt nog onduidelijk en de huisstijl komt niet goed tot zijn recht. De kijker weet niet waar hij naar kijkt, mede doordat elementen niet gecentreerd zijn en context ontbreekt. Het advies is om meer varianten uit te tekenen en inspiratie te zoeken bij bestaande datavisualisaties, zoals het blog van de Smashing Conference. Verder wordt aangeraden om tijden altijd met een uuraanduiding én context te voorzien, en te overwegen wit te gebruiken in plaats van blauw als achtergrond. Een enkele regel volstaat voor de weergave; een verticale lay-out voor mobiel is mooi meegenomen als er tijd voor is.
 
### Ontwerp Joost
 
Het ontwerp heeft het karakter van een dashboard, wat meteen de uitdaging voor mobiel blootlegt. De lijnen werden als interessant en cool ervaren, maar het lijnengewicht werkt mogelijk niet optimaal en vraagt om een alternatief. De suggestie is om te denken vanuit een platte kaart en een aantal sterke elementen uit het Utrecht-met-lijnen-concept over te nemen. OS- en browserdata werd als minder relevant voor de gemiddelde gebruiker beschouwd. Ter inspiratie werd de GitHub Globe-animatie aangehaald als voorbeeld van een sterk geografisch-visueel concept.
 
### Ontwerp Julius
 
Het ontwerp bevat een creatief idee, maar wordt in de praktijk als onbruikbaar ingeschat voor dit project. Het idee rondom vissen werd wel als interessant gezien, en de styling — vooral het font — werd positief ontvangen. De visseninformatie zou echter beter tot zijn recht komen in combinatie met de beschikbare data. Mochten vissen alsnog een rol spelen, dan zou animatie via bijvoorbeeld Lottie goed in de smaak vallen.
 
Specifiek over het radarconcept kwam veel detailfeedback. De radar wordt als gimmick gewaardeerd, maar suggereert nu betekenis die er niet is: de positie van de visser lijkt ergens op gebaseerd, terwijl die random is. Het concept werkt pas echt als die positie wél iets representeert. Nadi opperde om het op de Utrechtse grachten te projecteren, zodat het visueel én inhoudelijk verankerd wordt. Verder zijn de radarlijnen slecht zichtbaar en ligt de paling over de data heen — die moeten visueel uit elkaar getrokken worden. Qua data is het grote verschil tussen punten een probleem; kleinere waarden lijken daardoor onbedoeld irrelevant. Een exponentiële schaal kan dat oplossen. De peaks zijn juist interessant om uit te lichten. Per dag is waarschijnlijk te fijnmazig — per week of maand werkt rustiger; maand is nu logisch, maar laat in de documentatie ook een jaaroverzicht zien (alleen actieve maanden). Per vis een grafiek is denkbaar, eventueel met de regel: hoe dichter bij het midden, hoe meer data. Een fotoslideshow bij hover zou een leuke uitbreiding zijn. Op desktop is het midden nu wat smal — daar is ruimte om breder te gaan. Het font moet in de huisstijl staan, en de naam "bel" moet eraf.
 
### Vierde ontwerp
 
*(nog geen specifieke feedback genoteerd)*
 
### Extra feedback
 
Het ontwerp behoeft nog een stylesheet — er moet een echte style guide komen, zodat er meer in dezelfde stijl wordt samengewerkt. Inhoudelijk staat er al veel, maar deliverables en planning vragen nog aandacht. Meer iteraties laten zien is belangrijk: minimaal 30, "meer is meer". Eén website waar alles op staat is prima. Het uitgangspunt is dat meer uitwerking beter is, zeker met vier dagen beschikbaar.
 
### Openstaande vragen
 
- Wat willen we opleveren?
- Welke technieken gebruiken we? (bij voorkeur een framework)
- Wat is onze planning?
- Wat is de scope?

### Opbouw presentatie volgende gesprek
 
1. Introductie
2. Debrief
3. Proces – schetsen, ideeën en wat er tot nu toe is gedaan
4. Vooruitblik – wat gaan we nog doen en wat is de planning
Houd de presentatie kort en strak. Ze zijn kritisch op design, dus maak er een doorlopend, logisch verhaal van in plaats van een opsomming van losse stappen.