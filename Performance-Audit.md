# Performance audit: [De Koffie Salon](https://dekoffiesalon.nl/)

## mobile lighthouse test
![image](https://github.com/user-attachments/assets/38ec973b-a81d-4a51-9af5-ab941fd16afa)
![image](https://github.com/user-attachments/assets/f828cce6-998c-46ff-9d20-95023454ec3a)

### Dit zijn de problemen die uit de test zijn gekomen

### Failed audit(rood)
***Serve images in next-gen formats - Potential savings of 630 KiB***<br>
De afbeeldingen op deze website gebruiken JPG en PNG formaten. Dit zijn verouderde formaten, tegenwoordig zijn er modernere alternatieven zoals WebP of AVIF. Deze nieuwe formaten compressen afbeeldingen efficiënter, terwijl de kwaliteit hetzelfde blijft. Volgens Lighthouse kan met deze formaten ongeveer 630 KiB aan data worden bespaard.<br>
[Meer over moderne img formats](https://developer.chrome.com/docs/lighthouse/performance/uses-webp-images/?utm_source=lighthouse&utm_medium=devtools)

***Efficiently encode images - Potential savings of 493 KiB***<br>
Sommige afbeeldingen op deze site zijn groter dan nodig omdat ze niet goed gecomprimeerd zijn. Lighthouse geeft aan dat er 493 KiB aan data bespaard kan worden door de afbeeldingen efficiënter op te slaan. Dit kun je doen met [Squoosh](https://squoosh.app/), een website waar je afbeeldingen kunt uploaden en compressen naar verschillende formaten om de bestandsgrootte te verkleinen.<br>
[Meer over encode images](https://developer.chrome.com/docs/lighthouse/performance/uses-optimized-images/?utm_source=lighthouse&utm_medium=devtools)

***Eliminate render-blocking resources - Potential savings of 1,170 ms***<br>
Render-blocking resources zijn CSS- en JavaScript-bestanden die de browser eerst moet downloaden en verwerken voordat de pagina correct kan worden weergegeven. Een oplossing hiervoor is het gebruik van de defer of async attributen in HTML voor JavaScript. Dit zorgt ervoor dat het script pas wordt uitgevoerd nadat de pagina is geladen, waardoor het renderen niet wordt geblokkeerd. Voor CSS kun je de rel="preload" tag gebruiken, waarmee de browser de CSS in de achtergrond laadt voordat deze nodig is, dit vermindert de laadtijd van de pagina.<br>
[Meer over render-blocking resources](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools)

***Largest Contentful Paint(LCP) element - 3,010 ms***<br>
Largest Contentful Paint is het grootste element dat tijdens het laden van een pagina wordt weergegeven, meestal een image of een video. Op deze website duurde het 3.010 milliseconden om dit element volledig te laden.<br>
LCP bestaat uit vier onderdelen:<br>
Time to First Byte (TTFB): De tijd vanaf het moment dat de gebruiker de pagina aanvraagt tot het moment waarop de browser de eerste byte van het HTML-document ontvangt.<br>
Load delay: De tijd tussen het ontvangen van de eerste byte en het moment waarop de browser begint met het laden van de LCP-bron (zoals een afbeelding).<br>
Load time: De tijd die nodig is om de LCP resource (bijv. afbeelding of video) daadwerkelijk te laden.<br>
Render delay: De tijd tussen het laden van de resource en het moment waarop het element volledig zichtbaar is op het scherm.<br>
Het is mogelijk om LCP te optimaliseren door elk van deze stappen aan te pakken, maar een eenvoudige manier is om eerst de images en videos te compressen. Dit verkleint de bestandsgrootte waardoor het grootste element sneller kan inladen. Als de LCP na een compressie nog steeds te langzaam is, kun je optimalisaties in de LCP overwegen.<br>
[Meer over Largest Contentful Paint](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint/?utm_source=lighthouse&utm_medium=devtools)
[LCP optimaliseren](https://web.dev/articles/optimize-lcp)

***Reduce unused JavaScript - Potential savings of 23 KiB***<br>
Er is JavaScript code die niet wordt gebruikt op de website. Dit vergroot de laadtijd, omdat de browser onnodige scripts moet downloaden. Een oplossing hiervoor is om ongebruikte code te verwijderen.

***Reduce unused CSS - Potential savings of 10 KiB***<br>
Het CSS bestand bevat code die niet wordt gebruikt, waardoor het groter is dan nodig. Een oplossing hiervoor is om door je CSS te gaan en overbodige regels te verwijderen.<br>



### verbeterings punten (geel)

***Preload Largest Contentful Paint image***<br>
om het LCP element sneller in te laden kun je images op deze manier schrijven in HTML:<br>
'<' link rel="preload" as="image" href="/images/grote-img.jpg" width="50px" heighth="50px" '>'<br>
Met preload begint de browser de afbeelding te downloaden terwijl de pagina nog ingeladen wordt. Hierdoor wordt de afbeelding sneller weergegeven.<br>
Het is belangrijk om de hoogte en breedte in HTML op te geven, anders springt de content van je pagina zodra de inhoud geladen is.

***Image elements do not have explicit width and height***<br>
Dit betekent dat er niet is aangegeven hoe hoog en breed de imagfes moeten zijn. Hierdoor moet de browser deze afmetingen zelf berekenen terwijl de pagina wordt ingeladen, wat de laadtijd kan vertragen. Om dit te voorkomen, kun je altijd de height en width aan images aangeven CSS.

***Minify CSS - Potential savings of 5 KiB***<br>
Dit betekent dat er overbodige CSS is geschreven.<br>
Bijvoorbeeld: als twee elementen dezelfde achtergrondkleur hebben, kun je dat efficiënter opschrijven.<br>
In plaats van dit:<br>
```CSS
h1 {
  background-color: #000000;<br>
}
h2 {
  background-color: #000000;<br>
}
```

kan je de slectors in 1 regel plaatsen:<br>
```CSS
h1, h2 {
  background-color: #000000;
}
```

Door beter gebruik te maken van CSS selectors kun je het aantal regels in je CSS bestand verminderen. Dit zorgt ervoor dat de browser de CSS sneller kan downloaden.<br>
[Minify CSS](https://developer.chrome.com/docs/lighthouse/performance/unminified-css/?utm_source=lighthouse&utm_medium=devtools)

***Serve static assets with an efficient cache policy - 12 resources found***<br>
Er zijn afbeeldingen en SVG bestanden op de pagina die niet gecachet worden. Dit zorgt ervoor dat de pagina bij een volgend bezoek weer dezelfde laadtijd heeft, omdat de browser de bestanden opnieuw moet downloaden.<br>
Een oplossing hiervoor is het instellen van Cache-Control in je server.js bestand. Hiermee kun je aangeven dat de bestanden, zoals afbeeldingen en SVG's, voor bijvoorbeeld 1 jaar gecachet moeten worden, zodat ze niet elke keer opnieuw gedownload hoeven te worden.<br>
[Serve static assets with an efficient cache policy](https://developer.chrome.com/docs/lighthouse/performance/uses-long-cache-ttl/?utm_source=lighthouse&utm_medium=devtools)

***Ensure text remains visible during webfont load***<br>
Deze pagina maakt gebruik van custom fonts, en het kan zijn dat de tekst tijdelijk doorzichtig of onzichtbaar is. Dit komt doordat het fallback-font (het standaard font) eerst wordt ingeladen, en pas daarna wordt het custom font geladen.<br>
Dit betekent dat de tekst mogelijk doorzichtig is totdat het custom font volledig geladen is.<br>
Om dit te voorkomen, kun je de volgende regel toevoegen in je @font-face in CSS:<br>
font-display: swap;<br>
Deze instelling zorgt ervoor dat de tekst direct zichtbaar is met het fallback-font, en zodra het custom font is geladen, wordt de tekst omgezet naar het custom font zonder onderbrekingen.<br>
[Ensure text remains visible during webfont load](https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=devtools)



### grijs

***Avoid large layout shifts - 2 layout shifts found***<br>
Tijdens het laden van de website zijn er twee momenten waarop de layout plotseling veranderd. Dit gebeurt wanneer grote elementen pas later worden ingeladen zonder dat er vooraf ruimte voor is.<br>
Je kunt dit oplossen door deze elementen vooraf een vaste breedte en hoogte te geven. Zo blijft de layout hetzelfde tijdens het laden.<br>
[Optimize Cumulative Layout Shift](https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools)

***Avoid chaining critical requests - 6 chains found***<br>
Er zijn op de pagina afhankelijke netwerkverzoeken die belangrijk zijn voor het weergeven van de content. Hoe langer deze chains zijn en hoe groter de bestanden die daarin voorkomen, hoe trager de pagina wordt geladen.<br>
Een oplossing is om het aantal bestanden te beperken door zoveel mogelijk CSS en JavaScript samen te voegen in één bestand. Zo hoeft de browser minder aparte bestanden te downloaden.<br>
[Avoid chaining critical requests](https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains/?utm_source=lighthouse&utm_medium=devtools)

***Minimize third-party usage Third-party code blocked the main thread for 0 ms***<br>
Dit betekent dat er op deze website content wordt ingeladen van een andere website. In dit geval afbeeldingen van Instagram. Deze foto's kunnen soms de laadtijd vertragen, maar in dit geval hebben ze geen merkbare vertraging veroorzaakt.<br>
[Load Third-Party JavaScript](https://web.dev/articles/optimizing-content-efficiency-loading-third-party-javascript?utm_source=lighthouse&utm_medium=devtools)

***Avoid long main-thread tasks 1 long task found***<br>
Dit betekent dat er een stuk code was waarmee de browser te lang bezig was tijdens het laden van de pagina, meestal is dit JavaScript.<br>
Een oplossing hiervoor is om je code op te splitsen in kleinere functies, zodat elke taak minder tijd kost.
[Optimize long tasks](https://web.dev/articles/optimize-long-tasks?utm_source=lighthouse&utm_medium=devtools)

### passed audit (groen)

Properly size images<br>
Defer offscreen images<br>
Minify JavaScript<br>
Enable text compression<br>
Preconnect to required origins<br>
Initial server response time was short Root document took 10 ms<br>
Avoid multiple page redirects<br>
Use HTTP/2<br>
Use video formats for animated content<br>
Remove duplicate modules in JavaScript bundles<br>
Avoid serving legacy JavaScript to modern browsers<br>
Avoids enormous network payloads Total size was 898 KiB<br>
Avoids an excessive DOM size 179 elements<br>
JavaScript execution time 0.2 s<br>
Minimizes main-thread work 0.9 s<br>
Largest Contentful Paint image was not lazily loaded<br>
Uses passive listeners to improve scrolling performance<br>
Avoids document.write()<br>
Has a <meta name="viewport"> tag with width or initial-scale<br>
Page didn't prevent back/forward cache restoration<br>



## desktoplighthouse test
![image](https://github.com/user-attachments/assets/f2171b1b-cd7e-48c0-90d8-874d2ed72011)
![image](https://github.com/user-attachments/assets/1d3aaaff-d3ab-4463-9bed-af56d05bd98b)

### Failed audit(rood)
Serve images in next-gen formats Potential savings of 1,006 KiB<br>
Efficiently encode images Potential savings of 493 KiB<br>
Eliminate render-blocking resources Potential savings of 220 ms<br>
Reduce unused JavaScript – 23 KiB<br>
Reduce unused CSS – 10 KiB<br>

### verbeterings punten (geel)
Preload Largest Contentful Paint image<br>
Image elements do not have explicit width and height<br>
Minify CSS Potential savings of 5 KiB<br>
Serve static assets with an efficient cache policy 17 resources found<br>
Ensure text remains visible during webfont load<br>
Does not use passive listeners to improve scrolling performance<br>
Properly size images Potential savings of 514 KiB<br>
Reduce unused CSS Potential savings of 10 KiB<br>
Reduce unused JavaScript Potential savings of 136 KiB<br>

### grijs
Avoid large layout shifts 1 layout shift found<br>
Avoid non-composited animations 7 animated elements found<br>
Avoid chaining critical requests 7 chains found<br>
Minimize third-party usage Third-party code blocked the main thread for 0 ms<br>
Largest Contentful Paint element 1,000 ms<br>

passed audit (groen)
Defer offscreen images<br>
Minify JavaScript<br>
Enable text compression<br>
Preconnect to required origins<br>
initial server response time was short Root document took 10 ms<br>
Avoid multiple page redirects<br>
Use HTTP/2<br>
Use video formats for animated content<br>
Remove duplicate modules in JavaScript bundles<br>
Avoid serving legacy JavaScript to modern browsers<br>
Avoids enormous network payloads Total size was 1,866 KiB<br>
Avoids an excessive DOM size 347 elements<br>
JavaScript execution time 0.1 s<br>
Minimizes main-thread work 0.6 s<br>
Largest Contentful Paint image was not lazily loaded<br>
Avoids document.write()<br>
Has a <meta name="viewport"> tag with width or initial-scale<br>
Page didn't prevent back/forward cache restoration<br>


### verschillen tussen mobile en desktop lighthouse test
- De desktop versie is Largest Contentful Paint (LCP) element niet onder failed audits
- punten die alleen op desktop voorkomen:
     - Does not use passive listeners to improve scrolling performance
     - Avoid non-composited animations 7 animated elements


## PageSpeed Insights
![image](https://github.com/user-attachments/assets/b2de8b2f-cd18-4088-8fb2-f27008503f82)
![image](https://github.com/user-attachments/assets/16890436-dcc1-4f14-8cca-37e22b8d9296)
![image](https://github.com/user-attachments/assets/d42b00fa-ffe6-4a09-8a02-b402ed0fccea)


![image](https://github.com/user-attachments/assets/a2e9ccdd-a93f-40cb-bde5-13142e3a9791)
![image](https://github.com/user-attachments/assets/9a978bc3-f3a7-43ff-8209-4c96b8a2c2e4)

![image](https://github.com/user-attachments/assets/1ad4fe7d-bca5-4cac-b119-68ff92a39a99)
![image](https://github.com/user-attachments/assets/14d79ca8-776a-4c0c-8f59-13a95aa7a44a)

De website is niet vaak genoeg bezocht door gebruikers, waardoor PageSpeed Insights weinig of geen data heeft kunnen verzamelen. De punten onderaan komen overeen met die van Lighthouse.


## WebPageTest
![image](https://github.com/user-attachments/assets/ba4b9429-49b0-4890-841a-d339e8db5d70)
[webpagetest](https://www.webpagetest.org/result/250414_AiDcKQ_B4B/1/details/#waterfall_view_step1)

In de screenshot zie je dat de afbeeldingen op de pagina JPG bestanden zijn. De grootste afbeeldingen duren tot wel 1200 ms om te laden.
De foto's op de website kunnen omgezet worden naar WebP bestanden om de laad tijd te verminderen.

Er worden nu vier CSS bestanden geladen, waarvan één alleen fonts bevat. De browser moet nu vier keer een CSS bestand ophalen.

Er zijn ook meerdere JavaScript bestanden, die ingeladen worden. om de performance te verbeteren kan het in 1 bestand geplaatst worden en ook code die niet gebruikt wordt eruit te halen.

## Verbeteringen

De website gebruikt momenteel vier aparte CSS-bestanden. Dit kan efficiënter worden ingericht door het terug te brengen naar twee bestanden: één voor de huisstijl en één voor de overige styling.
![Screenshot 2025-04-16 091906](https://github.com/user-attachments/assets/f413ef88-523a-4898-94a1-98c39957048a)

Er is daarnaast erg veel CSS geschreven voor deze website. Een voorbeeld:
bijvoorbeeld
```CSS
  .menu {
    padding-top: 20px;
    padding-bottom: 20px;
  }

```
marges en padding worden vaak op deze uitgebreide manier geschreven. Door dit te herschrijven naar een 1 regel notatie:
```CSS
  .menu {
    padding: 20px 0 20px 0;
  }
```

wordt het CSS bestand kleiner, wat de laadtijd van de website verminderd. Daarnaast bevat het bestand veel comments, wat de bestandsgrootte verder vergroot en dus ook invloed heeft op de laadtijd.

Verder wordt er veel JavaScript geladen op de site. Gezien de huidige werking van de website lijkt dit overbodig. De site kan ook zonder JavaScript worden opgebouwd, wat de prestaties en laadtijd verbetert.



## conclusie
de website heeft goede score op performance. Dit komt doordat het een kleine website is.
als we naar de code kijken dan kunnen we wel verbeteringen maken in CSS, JavaScript en bestands formaten.
voor nu is dit geen probleem, maar als de website gaat uitbreiden dan zal de performance omlaag gaan.







