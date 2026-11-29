Voor deze WCAG-audit heb ik de homepage van [Paradiso](https://www.paradiso.nl/) gekozen. Ik bezoek regelmatig concerten en gebruik deze website om het programma te bekijken.

Ik wil onderzoeken hoe toegankelijk de website is voor mensen met een beperking, omdat de website veel gebruikmaakt van afbeeldingen, interactieve elementen en verschillende kleuren.

## Lighthouse Accessibility Test

De website heeft een score van 84/100 behaald.

<img width="526" height="218" alt="Scherm­afbeelding 2026-11-29 om 22 24 42" src="https://github.com/user-attachments/assets/bda95152-e512-4374-abd1-ad89b59f9b29" />

## Names and Labels

### Knoppen zonder toegankelijke naam

Uit de Lighthouse-test blijkt dat de menuknop geen toegankelijke naam heeft. Hoewel er visueel 'Menu' staat, kunnen gebruikers die een screenreader gebruiken mogelijk niet achterhalen waarvoor deze knop dient.

<img width="714" height="330" alt="Scherm­afbeelding 2026-11-29 om 22 26 09" src="https://github.com/user-attachments/assets/2dd0d3e7-0cdc-498c-9a01-587cbbf72254" />

**Mogelijke oplossing:**

Door een aria-label toe te voegen aan de knop kan de functie duidelijk worden gemaakt voor screenreadergebruikers.

```html
<button aria-label="Menu openen">
  Menu
</button>
```

#### Ontbrekende alt-attributen

Uit de Lighthouse-test blijkt dat drie afbeeldingen geen alt-attribuut hebben. Hierdoor kunnen gebruikers die een screenreader gebruiken belangrijke informatie uit afbeeldingen missen.

<img width="712" height="499" alt="Scherm­afbeelding 2026-11-29 om 22 30 35" src="https://github.com/user-attachments/assets/9cbf1d55-590e-44db-b05b-bf29c5affe01" />

**Mogelijke oplossing:**

Informatieve afbeeldingen moeten een korte, beschrijvende alt-tekst krijgen die duidelijk maakt wat er op de afbeelding te zien is.

```html
<img src="artiest.jpg" alt="Portret van de artiest">
```

Wanneer een afbeelding alleen decoratief is of de informatie al in de tekst ernaast staat, kan een leeg alt-attribuut worden gebruikt.

```html
<img src="artiest.jpg" alt="">
```

Hierdoor kan de screenreader de decoratieve afbeelding overslaan.

### Onvoldoende kleurcontrast

Uit de Lighthouse-test blijkt dat verschillende teksten op de homepage onvoldoende contrast hebben met de rode achtergrond. Dit geldt onder andere voor de menuknop, 'Mijn Paradiso' en de tekst onder het logo.

Hierdoor kunnen mensen met een visuele beperking moeite hebben met het lezen van deze teksten.

<img width="723" height="751" alt="Scherm­afbeelding 2026-11-29 om 22 37 06" src="https://github.com/user-attachments/assets/9a00bbde-acdb-41dd-961a-2c36fc10e124" />
<img width="716" height="79" alt="Scherm­afbeelding 2026-11-29 om 22 38 17" src="https://github.com/user-attachments/assets/9a73444f-59d0-434d-937e-b336de637b6a" />

**Oplossing:**
De achtergrondkleur kan in CSS donkerder worden gemaakt en de lichtroze tekst kan worden vervangen door wit. Voor normale tekst moet de contrastverhouding minimaal 4.5:1 zijn volgens de WCAG-richtlijnen.

```css
body {
    background-color: #b52a20;
    color: #ffffff;
}
```

Dit is een voorbeeld van een mogelijke kleurencombinatie. Na de aanpassing moet het contrast opnieuw worden getest.

### Onjuiste volgorde van headings

Uit de Lighthouse-test blijkt dat de headings niet in een logische volgorde staan. De tekst '58 jaar concerten, clubnachten en cultuur' is bijvoorbeeld een `h3`.

Wanneer headingniveaus worden overgeslagen, kan het voor gebruikers van een screenreader moeilijker zijn om de structuur van de website te begrijpen.

<img width="717" height="328" alt="Scherm­afbeelding 2026-11-29 om 22 41 08" src="https://github.com/user-attachments/assets/359e8cc0-f966-4050-acfa-0ceb1fffd29d" />

**Oplossing:**
De headings moeten in een logische volgorde worden geplaatst, zonder niveaus over te slaan. Omdat de tekst onder het logo eerder een beschrijving dan een kop is, kan hiervoor ook een `p`-element worden gebruikt.

```html
<p>58 jaar concerten, clubnachten en <a href="...">cultuur</a></p>
```

De oorspronkelijke vormgeving kan met CSS behouden blijven.

### Positieve uitkomsten (Passed audits)

Naast de gevonden problemen zijn er ook 21 controles die de website heeft doorstaan. De volgende positieve uitkomsten vielen mij op:

- **ARIA-attributen:** De gecontroleerde ARIA-attributen hebben geldige waarden en passen bij de rollen van de elementen.
- **Inzoomen:** De website blokkeert het inzoomen niet. Dit is prettig voor mensen die moeite hebben met het lezen van kleine teksten.
- **Herkenbare links:** Links zijn niet alleen herkenbaar aan hun kleur, maar bijvoorbeeld ook aan een onderstreping.
- **Touch targets:** De gecontroleerde klikbare elementen zijn groot genoeg en hebben voldoende ruimte tussen elkaar.
- **Main landmark:** De website bevat een main landmark, waardoor gebruikers van een screenreader gemakkelijker naar de hoofdinhoud kunnen navigeren.

<img width="724" height="751" alt="Scherm­afbeelding 2026-11-29 om 22 44 30" src="https://github.com/user-attachments/assets/f303b819-80c1-4b2b-bd80-99623285e463" />
<img width="723" height="291" alt="Scherm­afbeelding 2026-11-29 om 22 45 25" src="https://github.com/user-attachments/assets/5e32eb55-11dc-4849-be04-f961984a983f" />

### Toetsenbordnavigatie en focus

Ik heb met de Tab-toets door de website genavigeerd. De geteste interactieve elementen zijn bereikbaar met het toetsenbord en hebben een zichtbare blauwe focus-indicator. De focusvolgorde is bij de geteste onderdelen logisch.

Bij het starten van de toetsenbordnavigatie verschijnt geen skiplink. Een skiplink zou gebruikers helpen om de navigatie over te slaan en direct naar de hoofdinhoud te gaan.

<img width="122" height="67" alt="Scherm­afbeelding 2026-11-29 om 22 51 46" src="https://github.com/user-attachments/assets/10d9169b-abea-41e1-a736-caede1b22460" />

<img width="250" alt="Zichtbare focus-indicator rondom de concertkaart van Mattiel" src="https://github.com/user-attachments/assets/f0136200-900b-4e25-8fa9-c4e7d1677133" />

<img width="620" height="95" alt="Scherm­afbeelding 2026-11-29 om 22 54 52" src="https://github.com/user-attachments/assets/f43b13d4-050f-49b8-9cee-91f756c25f23" />

<img width="1470" height="324" alt="Scherm­afbeelding 2026-11-29 om 22 53 45" src="https://github.com/user-attachments/assets/bfb1f649-eb62-41f6-9ad9-de0c0e79ab65" />

### Menu bedienen met het toetsenbord

Ik heb getest of het menu zonder muis bediend kan worden.

- Het menu opent met Enter.
- Met Tab en Shift + Tab kan ik door het menu navigeren.
- De focus-indicator is zichtbaar bij de geteste menulinks.
- Het menu kan gesloten worden door op Enter te drukken bij de knop 'Sluiten'.

<img width="1470" height="956" alt="Scherm­afbeelding 2026-11-29 om 23 04 00" src="https://github.com/user-attachments/assets/e8431494-d277-4ac4-a452-cbdbdaf8ffab" />
<img width="1470" height="956" alt="Scherm­afbeelding 2026-11-29 om 23 04 34" src="https://github.com/user-attachments/assets/f320782e-59ae-41f0-a55e-3e667100b073" />


**Verbeterpunt:** Het menu sluit niet met de Escape-toets. Het toevoegen van deze functionaliteit zou de bediening met het toetsenbord gebruiksvriendelijker maken.

### Zoekfunctie bedienen met het toetsenbord

- De zoekfunctie opent met Enter.
- Het zoekveld krijgt automatisch focus, waardoor ik direct kan typen.
- De zoekresultaten zijn bereikbaar met Tab.
- De focus-indicator is zichtbaar bij de zoekresultaten.
- Een zoekresultaat kan geopend worden met Enter.

De geteste zoekfunctionaliteit is zonder muis te bedienen.

<img width="1470" height="956" alt="Scherm­afbeelding 2026-11-29 om 23 11 07" src="https://github.com/user-attachments/assets/e6e479aa-871f-4270-a7aa-d8e8fbb429b9" />
<img width="1470" height="956" alt="Scherm­afbeelding 2026-11-29 om 23 10 15" src="https://github.com/user-attachments/assets/e737b39c-8c99-4f6f-bf6d-e8983b02b30e" />

### Tekst vergroten tot 200% (WCAG 1.4.4)

Ik heb de website in Chrome vergroot tot 200% om te controleren of de inhoud leesbaar en toegankelijk blijft.

**Bevindingen:**
- De titels ‘Paradiso’ en ‘Programma’ worden afgekapt. Ook bij horizontaal scrollen zijn beide titels niet volledig zichtbaar, waardoor een deel van de tekst verloren gaat.
- De navigatie past zich aan de beschikbare schermruimte aan.
- Het programmaoverzicht past zich goed aan. De datums, artiestennamen, beschrijvingen en tijden blijven leesbaar zonder elkaar te overlappen.

**Verbeterpunt:**
De grote titels responsive maken, zodat deze ook bij 200% zoom volledig zichtbaar blijven.

<img width="2047" height="1331" alt="download (6)" src="https://github.com/user-attachments/assets/0228bc20-933f-47ab-86bb-011cc296ea5f" />
<img width="2047" height="1331" alt="download (7)" src="https://github.com/user-attachments/assets/b50c1611-f1be-4c7f-b939-2b00509680f7" />
<img width="2047" height="1331" alt="download (8)" src="https://github.com/user-attachments/assets/a82ec4ae-f926-4a42-ab68-8f9b388aa5e7" />

## Screenreadertest (VoiceOver)

Ik heb de website van Paradiso getest met VoiceOver op mijn MacBook. Hierbij heb ik gecontroleerd of de informatie op de website goed wordt voorgelezen.

**Bevindingen:**
- De navigatielinks worden correct voorgelezen, inclusief het kopniveau.
- Bij de concertkaarten worden de artiestennaam, locatie en aanvangstijd voorgelezen. Ook wordt vermeld wanneer een concert is uitverkocht.
- In het programmaoverzicht worden de artiestennaam, omschrijving en aanvangstijd voorgelezen.

<img width="1470" height="956" alt="Scherm­afbeelding 2026-11-29 om 23 24 40" src="https://github.com/user-attachments/assets/ae869595-d941-4e62-b0d3-26c47333a2d4" />
<img width="1470" height="956" alt="Scherm­afbeelding 2026-11-29 om 23 25 08" src="https://github.com/user-attachments/assets/d5d28dd2-2831-4433-be50-b2ceb5c23b2b" />

**Conclusie:**
De geteste onderdelen zijn goed te begrijpen met een screenreader. Belangrijke informatie over concerten is ook beschikbaar voor bezoekers die de website niet kunnen zien.

## Eindconclusie

Uit mijn WCAG-audit blijkt dat de website van Paradiso op verschillende onderdelen goed toegankelijk is, maar dat er ook verbeterpunten zijn.

De toetsenbordnavigatie werkt goed bij de geteste onderdelen, de focus is zichtbaar en belangrijke informatie wordt correct voorgelezen door VoiceOver.

Toch zijn er verbeterpunten op het gebied van kleurcontrast, de volgorde van headings en het vergroten van de website. Bij het inzoomen worden bijvoorbeeld de titels ‘Paradiso’ en ‘Programma’ gedeeltelijk afgesneden.

Door deze verbeterpunten aan te pakken, kan Paradiso de website toegankelijker maken voor bezoekers met verschillende beperkingen.

Door zowel Lighthouse als handmatige tests te gebruiken, heb ik een beter beeld gekregen van de toegankelijkheid van de website. Deze tests geven inzicht in de toegankelijkheid, maar garanderen niet dat de volledige website aan alle WCAG-richtlijnen voldoet.