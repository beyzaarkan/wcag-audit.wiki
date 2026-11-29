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
