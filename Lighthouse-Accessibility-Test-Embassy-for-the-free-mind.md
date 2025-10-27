Dit is mijn Embassy website en mijn accessibility is 81 procent
<img width="500" height="261" alt="image" src="https://github.com/user-attachments/assets/295a0809-66c9-410c-a0b8-2f393ccdf45d" />

Dit zijn al mijn problemen met mijn website 
<img width="500" height="326" alt="image" src="https://github.com/user-attachments/assets/2b37b3d9-7a10-407f-95a9-55631cdd59d0" />

<img width="487" height="329" alt="image" src="https://github.com/user-attachments/assets/e3a1f587-a328-4eef-8cfe-c0c7bd59c03d" />
<img width="518" height="244" alt="image" src="https://github.com/user-attachments/assets/b6c846a1-ac08-4d87-8fb9-5efee6c5c9fe" />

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

