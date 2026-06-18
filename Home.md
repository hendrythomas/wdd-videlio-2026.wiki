# Design Rationale — Herdesign Videlio Website

*Minor Web Design & Development*
*Eva Stam, Ocean Gonen, Romy Groen, Thomas Hendry*

---

## Inhoudsopgave

- [[Briefing Videlio](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#briefing-videlio)](#briefing-videlio)
- [[Debriefing](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#debriefing)](#debriefing)
- [[De probleemdefinitie](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#de-probleemdefinitie)](#de-probleemdefinitie)
- [[Uitleg code](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#uitleg-code)](#uitleg-code)
  - [[Eerste impressie](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#eerste-impressie)](#eerste-impressie)
  - [[Ons trots](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#ons-trots)](#ons-trots)
- [[Onze leerdoelen](https://claude.ai/chat/9dd29161-9ff6-4dc1-936d-899784c04141#onze-leerdoelen)](#onze-leerdoelen)

---

## Briefing Videlio

**Contactgegevens:**
- Roger Ravelli: roger@videlio.nl
- Peter Meuleman: peter@videlio.nl

### Vragen tijdens briefing

**Communicatie:**
- Wat voor documentatie wordt er verwacht?
- Zijn er voorkeuren voor de tussentijdse communicatie?
- Hoe laat en waar spreken we iedere vrijdag af?
- Wat voor structuur hebben de iteraties? (testen, nieuwe wensen, etc.)

**Eisen:**
- Kun je de doelgroep/gebruiker zo concreet mogelijk omschrijven?
- Wat zijn de specifieke doelen van de website?
- Wat zijn de prioriteiten in functie?
- Wat zijn de prioriteiten in ontwerp?
- Wat is het Minimum Viable Product?
- Wanneer is het product volgens jullie af?
- Welke content moet op de voorgrond staan? Waar staat jullie focus op?
- Wat wordt er wekelijks verwacht qua oplevering?
- Zijn er assets die we mogen/moeten gebruiken?
- Wat zijn de grootste verbeteringen voor deze opdracht vergeleken met de huidige website?
- Hoeveel workshops verwachten jullie?
- Wat bedoelen jullie precies met community? Wat willen jullie hiermee bereiken?

**Ontwikkeling:**
- Zijn er al ideeën voor de nieuwe website?
- Zijn er al bestaande projecten of voorbeelden?
- Zijn er voorkeuren of afspraken voor programma's en code?
- Hoe gaan we user tests doen? Worden we van testpersonen voorzien? Week 2 en/of 4.
- Hoe wordt de content van de website nu geüpdatet? Moeten wij hier iets voor doen?

**Toegankelijkheid:**
- Hoe zien jullie het voor je als een website animaties heeft?
- Tijdens de presentatie over de opdracht ging het over een parallelle website die speciaal is voor slechtzienden. Hoe zit dat precies?

---

## Debriefing

### Opdracht

Onze taak is om een nieuwe website te maken voor Videlio. De website moet duidelijk maken waar Videlio voor staat: eigen regie, verbeeldingskracht, zelfredzaamheid, community, toegankelijkheid, kwetsbaarheid én stevigheid.

Een beetje rebels mag. We bewegen niet netjes binnen de lijntjes van de zorgindustrie. We organiseren geen zorg. We zorgen wél voor elkaar.

De website moet niet vooral uitleggen. Hij moet uitnodigen, prikkelen en activeren. Bezoekers moeten snel hun route vinden:

- **Visually Impaired Persons (VIPs)** die zoeken naar herkenning, richting, inspiratie en/of activiteiten.
- Mensen die niet alleen iets willen halen, maar ook willen bijdragen.
- Ontwerpers, studenten en makers die willen bouwen aan slimme hulpmiddelen.
- Ondernemers en partners die toegankelijkheid serieus willen nemen.
- Organisaties die niet nóg een praatgroep zoeken, maar praktijkkracht.

Om VIPs tegemoet te komen willen we een verkorte versie van de website maken waarbij zij sneller kunnen navigeren. Verder zou een koppeling met een CMS een goede toevoeging zijn, zodat Videlio zelf content kan aanpassen na de overdracht.

### Prioriteiten

1. Een uitnodigende en activerende website maken voor potentiële leden van de Videlio gemeenschap.
2. Zorgen dat de website toegankelijk is voor VIPs en dat zij zo snel mogelijk kunnen navigeren.
3. Zorgen dat de website snel te navigeren is voor andere belanghebbenden.
4. Toevoegen van een koppeling met een CMS.

### Succescriteria

- De website is snel te navigeren door mensen met een visuele beperking.
- Het is duidelijk voor VIPs dat Videlio een gemeenschap is voor mensen met een visuele beperking.
- Alle functionaliteiten op de website werken naar behoren.
- Een blind of slechtziende persoon weet altijd waar op de website hij zich bevindt.
- De opdrachtgever is tevreden met de website.

### Planning

- **Deadline:** 15 juni
- **Taakverdeling:**
  - Romy: workshop pagina
  - Thomas: home pagina
  - Ocean: over ons pagina
  - Eva: projecten pagina

### Wijze van samenwerking

We werken maandag t/m donderdag op school. Op vrijdag werken we 's ochtends thuis en gaan we 's middags rond 13:30 naar Utrecht bij Roger. Iedere schooldag houden we een stand-up en elke maandag een sprint-planning waarin we de feedback vanuit de vorige iteratie verwerken.

Communicatie met opdrachtgevers via **Signal**. Intern gebruik van **GitHub, Figma, Trello en Teams**.

### Ontwerp

De website is ontworpen voor de volgende gebruikers:

**Slechtzienden (VIPs)** — 80% van de gebruikers
- Videlio biedt een netwerk voor VIPs. Ze moeten gelijk een duidelijke indruk van de gemeenschap krijgen.
- VIPs moeten zich makkelijk kunnen inschrijven/contact op kunnen nemen.

**Bedrijven**
- Bedrijven moeten makkelijk contact op kunnen nemen.
- Bedrijven moeten een professionele indruk krijgen van de website.

---

## De probleemdefinitie

### Probleem

Videlio is een stichting die een gemeenschap wil maken voor Visually Impaired Persons (VIPs). Op dit moment is het bereik van Videlio kleiner dan zij willen. Met een nieuwe website willen ze dit bereik uitbreiden en een grotere gemeenschap ontwikkelen.

De huidige website schiet tekort doordat:
- De website niet uitnodigend genoeg is voor nieuwe leden.
- Het doel van de stichting op het eerste gezicht niet duidelijk is.
- Extra informatie moeilijk te vinden is, verstopt achter nieuwe pagina's.
- Bepaalde links niet werken.
- Sommige VIPs behoefte hebben aan een samenvattende versie van de website.

### Doel van de website

Videlio wil dat hun website mensen activeert om mee te doen aan de gemeenschap. Bezoekers moeten snel hun route kunnen vinden. Omdat 80% van de doelgroep uit mensen met een visuele beperking bestaat, staat snelheid en toegankelijkheid voor deze groep centraal.

### Oplossing

Door de problemen op de huidige website te verbeteren hebben wij een volledig vernieuwde website voor Videlio ontworpen en gemaakt.

**Duidelijke boodschap:** Direct op de eerste pagina brengen we met een korte, krachtige tekst over wat Videlio doet — een gemeenschap voor, door en met mensen met een visuele beperking.

**Verbeterde navigatiestructuur:** Belangrijke informatie is makkelijker te vinden en er zijn geen dode links.

**Toegankelijkheid voor VIPs:** We hebben uitgebreid getest en oplossingen gebouwd rondom contrast, een toegankelijkheidsknop, een lees-voor-knop, geanimeerde tab-navigatie en volledige toetsenbordnavigatie.

**Gevoel van erbij horen:** Via de slogan "samen anders zien" en teksten als "voor, door en met VIPs" wordt duidelijk dat iedereen welkom is om mee te doen én bij te dragen.

**CMS-koppeling:** De website is gekoppeld aan een CMS zodat het bestuur zelfstandig content kan aanpassen, toevoegen of verwijderen zonder technische kennis.

---

## Uitleg code

We begonnen in **VSCodium** met aparte HTML-, CSS- en JavaScript-bestanden, waarmee we snel prototypes konden maken en ideeën konden testen.

Na twee weken stapten we over naar **Astro** in combinatie met **WordPress als headless CMS**. Dit maakte het ontwikkelen makkelijker door het gebruik van componenten en server-side data-ophaling. Omdat Daan (verantwoordelijke voor de website) bekend is met WordPress maar niet met programmeren, hopen we dat hij het CMS goed kan gebruiken.

Uiteindelijk kunnen zij via **tags** artikelen schrijven die in de juiste categorie terechtkomen. De opdrachtgever kan ook podcastafleveringen, links naar radio-uitzendingen en evenementen zoals workshops toevoegen en uitlichten.

### Eerste impressie

De homepage is het startpunt van de website én de 'Doe mee'-pagina. We wilden de indruk geven dat Videlio een gemeenschap is waar je werkelijk aan mee kunt doen — zo laagdrempelig mogelijk, zodat meer mensen gaan bijdragen.

Op de homepage staat direct een uitgelichte workshop of bijeenkomst, zodat mensen zich meteen kunnen aanmelden. Terugkerende gebruikers zien gelijk wat er nieuw is en kunnen blijven participeren.

### Ons trots

Tijdens dit project zijn we achter verschillende dingen gekomen rondom toegankelijkheid op het web — door te testen met testpersonen en door nieuwe oplossingen te bedenken.

### 1. Geanimeerde tab-index

Wanneer gebruikers met de Tab-toets door de website navigeren, beweegt de focus-indicator mee naar het volgende geselecteerde element. Vooral Peter (mede-opdrachtgever) verliest zijn muis vaak uit het oog, maar kan nu makkelijker de tab volgen.

De focus is gebouwd in CSS met **anchor positioning**. Wanneer een element focus krijgt, krijgt het een `anchor-name`, waardoor de indicator altijd naar het gefocuste element beweegt.

```css
/* Element met focus heeft tijdelijk --focus-anchor */
button:focus-visible, a:focus-visible {
    anchor-name: --focus-anchor;
    --focus-color: var(--highlight-color);
    outline: none;
}

/* Beweegt indicator naar volgend element met tab */
.focus-indicator {
    position: fixed;
    position-anchor: --focus-anchor;
    z-index: 1000;

    left: calc(anchor(left) - 0.5em);
    top: calc(anchor(top) - 0.5em);
    right: calc(anchor(right) - 0.5em);
    bottom: calc(anchor(bottom) - 0.5em);

    border: 3px solid var(--focus-color, var(--highlight-color));
    border-radius: 10px;
    pointer-events: none;

    transition: .5s;
}
```

### 2. 'Lees voor'-knop

Veel slechtzienden vinden lezen vermoeiend. Mensen die op latere leeftijd slechtziend of blind zijn geworden, zijn vaak niet handig met screenreaders of gebruiken hun restvisus om te navigeren. Een lees-voor-knop helpt bij dit probleem.

De knop is geïmplementeerd via de **Speech Synthesis Interface**, onderdeel van de Web Speech API.

### 3. Zoekbalk in dialoogvenster

Tijdens een gebruikerstest in week drie met de externe testpersoon Ihab (ervaren screenreader-gebruiker) bleek dat hij een zoekbalk miste. We hebben deze geïmplementeerd zodat gebruikers snel naar de gewenste plek op de website kunnen navigeren.

Initieel stond de zoekbalk niet in een dialoogvenster, waardoor het onduidelijk was dat hij iets deed. Na aanpassing werkt het duidelijker. Voor de zoekfunctie over de hele website gebruikten we de library **Pagefind**. Een complicatie met dynamische podcast-pagina's werd opgelost door statische paden toe te voegen aan elk podcast-id.

### 4. Progressive disclosure

Het oorspronkelijke idee was twee aparte websiteversies: één visueel aantrekkelijk voor zienden, één functioneel en kort voor slechtzienden. Lange teksten zijn problematisch voor screenreaders — het duurt gewoon even voordat alles is voorgelezen.

Onze oplossing: **progressive disclosure**. Lange teksten worden opgedeeld in kleinere stukken. Via een knop kan de gebruiker meer informatie ontsluiten. Technisch werkt dit via geneste `<details>`-elementen, waarbij steeds meer informatie beschikbaar komt zodra iemand op de toggle drukt.

### 5. Toegankelijkheidspaneel

We voegden een toegankelijkheidspaneel toe waarmee gebruikers een contrastthema kunnen aanzetten of de tekstgrootte kunnen aanpassen. Dit werkt door CSS-waarden te injecteren met JavaScript.

### 6. Overige keuzes

- **Geen contactformulier:** Formulieren brengen onzekerheid bij gebruikers. In plaats daarvan hebben we **mailto-links** toegevoegd, zodat iedereen zijn eigen vertrouwde mailapp kan gebruiken.
- **Geen Google Maps iframe:** Dit is niet toegankelijk via toetsenbordnavigatie. We plaatsten in plaats daarvan een link naar Google Maps én het adres in tekstvorm op de pagina.

---

## Onze leerdoelen

De afgelopen 5 weken hebben wij een volledig vernieuwde website voor Videlio ontworpen en gebouwd — een stichting voor en door mensen met een visuele beperking. De bestaande website miste overzicht, had veel dode links en communiceerde onvoldoende wat Videlio wil bereiken.

### Romy

1. Beter worden in het overdragen van kennis en het pitchen van ideeën.
2. Beter worden in het ontwerpen van een website — thema aanhouden en goede flow creëren.
3. Beter worden in samenwerken, met name in het leiden van een groep.

### Eva

1. Meer durven vragen aan medestudenten — direct stellen, niet afvragen of het een domme vraag is.
2. Oefenen met eenvoudige JavaScript binnen het project.
3. Experimenteren met nieuwe CSS-mogelijkheden in plaats van altijd JavaScript te gebruiken.

### Ocean

1. Technische keuzes beter kunnen presenteren aan niet-technici, zonder jargon.
2. Eerder feedback ophalen en itereren — minimaal twee tussentijdse feedbackmomenten inplannen.
3. Web performance beter begrijpen en optimaliseren.

### Thomas

1. CSS-animaties gepast leren toepassen op content.
2. Een unieke layout kunnen maken die aansluit bij de identiteit van de organisatie.
3. Een website maken die getest is op mobiel via een echte gebruikerstest.