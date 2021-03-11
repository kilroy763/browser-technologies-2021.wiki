# Woensdag 10-3
Op de Woensdag heb ik samen met mijn clubje, c1 (Jordy, Lars, Guus en ik) gekeken naar progressive enhancement.
We hebben naar een goed metafoor om PE uit te leggen, hiervoor hebben wij het bouwen van een huis gebruikt. 
Hierna hebben we aan de hand van illustraties van een gebouwd huis PE uitgelegd.
De site is hieronder te zien
https://web-technologies.netlify.app/

# Donderdag 11-3
Op de donderdag ben ik aan de slag gegaan met het breken van het web. Ik heb 2 functies uitgekozen die ik zal onderzoeken en ga kijken wat er gebeurt als je de functies uit zet. De functies die ik gekozen heb zijn:
* Het javascript volledig uitzetten
* Muis/trackpad werkt niet
Dit ga ik testen op de Formule 1 website. Ik wil hierdoor kijken of een groot bedrijf zoals Liberty Media (Formule 1) hun website wel goed in elkaar heeft zitten voor verschillende user cases. Dit is wel mijn verwachting in ieder geval.

## Javascript volledig uitzetten
### Wat voor problemen kan het uitzetten van JavaScript veroorzaken?
Ik ga kijken wat er gebeurt als de javascript uit wordt gezet op een website. Ik verwacht dat zonder javascript de belangrijkste content van de website nog te zien is. Zoals in het onderzoek van Progressive Enhancement te zien is, verwacht ik dat de core functionaliteit ten alle tijden beschikbaar is. Dit met CSS mooier wordt gemaakt een aangenamer en met JavaScript gebruiksvriendelijker.

### Hoe kun je dit testen?
Om dit te testen gebruik ik een google chrome extensie, genaamd Web Developer. Hiermee kan je zowel JavaScript uitzetten als CSS maar ook specifieke elementen uitzetten op een website of blokkeren.

### Hoe reageert de Formule 1 website zonder JavaScript
Op de website van de Formule 1 valt het direct op als de Javascript niet geladen wordt. Ten eerste zie je geen afbeeldingen meer, alle afbeeldingen van de artikelen vallen weg maar de titels van de artikelen blijven. Ten tweede valt alle informatie voor de dropdown menu´s weg. Zo zie je bij "Latest" zowel geen text als afbeeldingen meer staan. Het kopje "Drivers" is wel nog gevuld en de informatie over de courreurs is ook nogsteeds aanwezig, alleen zijn hun afbeeldingen low res ipv high res. Ook valt op dat de "Sign in" en "Subscribe" buttons direct wegvallen. Onderop de pagina valt ook direct de driver standings en dergelijke info weg. Tot slot is in de footer nu het logo van de formule 1 op ware grote.

![image formula 1 javascript on off](https://github.com/kilroy763/browser-technologies-2021/blob/master/docs/img/jsaanuit.jpg?raw=true)

### Hoe is dit te fixen?
Een manier om dit op te lossen is door de server niet client side te laten renderen maar server side. Hierdoor zullen alle elementen te zien zijn, ookal valt JavaScript weg.

## Muis/trackpad werkt niet
### Wat voor problemen kan het gebruiken van een toetsenbord veroorzaken?
Naar mijn verwachtingen kan het gebruiken van een toetsenbord niet veel problemen veroorzaken. Door de meeste website's kan je wel met TAB door de website heen navigeren, mits de elementen goed gebruikt worden en niet ingeladen via javascript. Ik verwacht dat een groot bedrijf zoals Formule 1 dit wel goed voor elkaar heeft.

### Hoe kun je dit testen?
Om dit te testen gebruik ik alleen mijn toetsenbord. Ik reload de pagina met CTRL + R. Hierna ga ik op de "verse" webpagina met mijn toetsenbord aan de slag. Zo navigeer ik met TAB en gebruik ik waar nodig de pijltjestoetsen of ENTER.

### Hoe reageert de Formule 1 website op het gebruik van een toetsenbord?
De website van de Formule 1 is bruikbaar zonder muis of trackpad. Je kan met het gebruik van TAB op je toetsenbord vrij oke door de website heen. Het enige wat mij direct opviel is dat de eerst "route" vrij raar is. Als je de website laad en op TAB drukt begin je in de rode navigatie balk. Ben je hierdoorheen dan ga je niet naar beneden maar naar boven. Je gaat dan naar het embleem van de FIA. Hierna ga je niet normaal naar rechts, nee je gaat direct door naar de "Sign in" en "Subscribe" knop. Hierdoor sla je heel wat elementen over. Die komen uit eindelijk wel aan bod  als je langs de 2 buttons bent geweest. Dan ga je namenlijk terug naar die elementen. Als je hierdoorheen bent gegaan heb je alsnog de optie voor F1, F2, F3 gemist. Die komen dan tot slot nog. Hierna ga je wel van boven naar beneden door de website heen. Het wordt alleen lastig zodra je alle elementen van alle races door moet. Dit duurt erg lang.
![Tabroute ](https://github.com/kilroy763/browser-technologies-2021/blob/master/docs/img/tabroute.jpg?raw=true)

Verders maakt de website gebruik van de hovers. Zodra je met TAB door de website heen navigeert, worden de hovers in werking gezet. Waar geen hover state is, wordt er door chrome een zwarte lijn om de elementen geplaatst.
![Tab Highlights](https://github.com/kilroy763/browser-technologies-2021/blob/master/docs/img/highlighttabs.jpg?raw=true)

### Hoe is dit te fixen?
Om bijvoorbeeld de navigatie beter door te lopen met een toetsenbord moet er gekeken worden naar het symantisch incorrecte HTML bestand. Door inspecteer element heb ik gezien dat bijvoorbeeld de rode navigatie balk bovenin de code voorkomt en hierna pas de bovenste balk van de navigatie. Als dit wordt omgedraaid is direct de TAB route verholpen.