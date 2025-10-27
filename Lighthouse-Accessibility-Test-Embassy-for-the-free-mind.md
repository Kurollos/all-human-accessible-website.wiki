Dit is mijn Embassy website en mijn accessibility is 81 procent
<img width="500" height="261" alt="image" src="https://github.com/user-attachments/assets/295a0809-66c9-410c-a0b8-2f393ccdf45d" />

Dit zijn al mijn problemen
<img width="500" height="326" alt="image" src="https://github.com/user-attachments/assets/2b37b3d9-7a10-407f-95a9-55631cdd59d0" />

1. Background and foreground colors do not have a sufficient contrast ratio
Betekenis:
De tekstkleur foreground en de achtergrondkleur background van mijn instagram en youtube button hebben te weinig contrast. Dat betekent dat de tekst moeilijk leesbaar is voor mensen met een visuele beperking of op een scherm met slechte helderheid.
Oplossing = Gebruik kleuren met meer contrast. Je kunt dit testen met een contrast checker bijv. WebAIM Contrast Checker.

2. Form elements do not have associated labels
Betekenis:
Formuliervelden (zoals <input> of <select>) hebben geen beschrijvende label. Een screenreader weet dan niet wat de gebruiker moet invullen.
Oplossing = Gebruik een <label> met een for-attribuut dat verwijst naar het id van het formulierelement.

3. Links do not have a discernible name
Betekenis:
Een link (bijv. <a>) heeft geen tekst of beschrijving, dus screenreaders weten niet waar de link heen gaat.
Oplossing = Zorg dat elke link duidelijke tekst of een aria-label heeft.

4. Lists do not contain only <li> elements and script supporting elements (<script> and <template>).
Betekenis:
Een lijst (<ul> of <ol>) bevat iets anders dan <li>-elementen. Dat mag niet volgens HTML-regels.
Oplossing = Zorg dat in een lijst alleen <li>-elementen (en eventueel <script> of <template>) staan

<img width="496" height="331" alt="image" src="https://github.com/user-attachments/assets/25aad8f3-79e4-4f44-bc88-bc5d6458650d" />

<img width="500" height="299" alt="image" src="https://github.com/user-attachments/assets/46421c2d-6020-4506-9f87-5b97bfe24540" />

**Dit zijn alle goede onderdelen.**
* De ARIA-attributen passen bij het type element.
*  De hele pagina is niet onzichtbaar voor screenreaders.
*  De waarden van ARIA-attributen kloppen.
*  Knoppen hebben tekst of een label dat uitlegbaar is.
*  Afbeeldingen hebben een alt-tekst.
*  De gebruiker kan inzoomen — goed voor toegankelijkheid.
*  De ARIA-code is correct toegepast.
*  De pagina heeft een titel.
*  De taal van de pagina is aangegeven.
*  Lijststructuur is correct.
*  Knoppen en links zijn groot genoeg voor touchscreens.
*  Koppen (h1, h2, h3) volgen logisch op elkaar.
*  Alt-teksten herhalen geen visuele informatie onnodig.

