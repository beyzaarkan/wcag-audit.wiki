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