# WCAG Audit - walibi.nl

# Lighthouse audit

![image](https://user-images.githubusercontent.com/81151231/199201041-9a219bf5-69bd-443d-9a25-7ec9e513d357.png)

## Failed

### Aria

Bij eigenlijk alle regels in het ARIA veld wordt aangegeven dat de ARIA labels die gebruikt zijn voor het carousel menu op de Walibi pagina verkeerde namen zijn gegeven, waardoor screen readers soms de UI verkeerd beschrijft.

### Names and labels

Hier wordt aangegeven dat er foto's zijn op de pagina die geen alt tekst aangewezen hebben gekregen. Dit betekent dat screen readers niet weten wat er op de foto staat en de foto dus niet kunnen beschrijven.

Ook staat hier dat er links zijn op de pagina die geen naam gekregen hebben. Dit betekent ook dat de screen reader niet kan weten waar deze links naar leiden en ze dus niet kan beschrijven.

### Contrast

Bij contrast geeft de lighthouse audit aan dat het contrast ratio van onder anderen de rode 'Koop tickets' knop niet hoog genoeg is volgens de WCAG guidelines.

## Passed

De lighthouse audit geeft aan dat de volgende items wel goed geregeld zijn bij walibi.nl:

* Het body element heeft geen `aria-hidden: true;` property. Als de body dit wel heeft, kan het problemen veroorzaken voor screen readers.
* ARIA roles hebben alle benodigde aria-* attributen. Dit betekent dat alle attributen die een ARIA role beschrijven aan een screenreader goed aangewezen zijn voor de aria roles op de pagina.
* Alle ARIA roles zitten in de juiste parent container. Dit is nodig om hun rollen als assistentie voor screen readers waar te maken.
* Alle ARIA roles hebben juiste values. Dit spreekt voor zich.
* Alle ARIA attributen voor de roles zijn juist geschreven. Dit spreekt ook voor zich.
* Alle knoppen op de pagina hebben een goeie naam. Dit moet, want anders lezen screen readers de knop zonder beschrijving, en dit is heel verwarrend voor mensen die screen readers gebruiken.
* Alle ARIA roles zijn uniek. Als dit niet zo is, dan kunnen screen readers sommige elementen missen.
* Form elementen hebben beschrijvende namen. Dit is nodig voor screen readers om te weten waar een form element voor is.
* Zoom is niet disabled. Mensen met slechter zicht hebben zoom functies nodig om een pagina te kunnen lezen.
* Alle ARIA toggle velden hebben een geldige naam. Dit is nodig voor ARIA velden om hun functie goed uit te voeren.
* De pagina heeft een heading, skip link, of landmark regio. Zo kunnen mensen die een toetsenbord gebruiken om je pagina te navigeren repetitieve content overslaan.
* De pagina heeft een <title> element. Dit is nodig voor screen readers om een algemene beschrijving van de pagina te kunnen geven.
* Alle elementen die een focus kunnen hebben, hebben ieder een uniek id property. Anders kunnen sommige elementen overgeslagen worden door screen readers. 
* Het <html> tag heeft een {lang} attribuut. Als dit niet gedaan wordt, dan nemen screen readers aan dat de pagina geschreven is in de moeder taal van de gebruiker.
* Het <html> element heeft een geldig value voor zijn {lang} attribuut. Dit spreekt voor zich.
* List elementen hebben alleen maar list item elementen. Screen readers hebben een speciale manier van het lezen van lijsten, dus is het belangrijk dat deze goed geïmplementeerd zijn.
* Alle list item elementen zitten in een list element. Zie vorige punt.
* Elementen hebben geen tab-index boven 0. Wanneer dit wel het geval is, kan het frustrerend zijn voor mensen die een screenreader gebruiken om je pagina te navigeren.
* Heading elementen zijn goed ingericht om de structuur van de pagina te tonen voor technologie als screen readers.

# Handmatige tests

## Keyboard test

Grotendeels is de pagina goed te navigeren met de tab toets, en de elementen staan op de hele pagina ook in goede volgorde. Het enige wat wel echt beter kan is dat er op bepaalde plekken van de pagina (namelijk de carousel en footer) er een aantal elementen zijn zonder focus styling.

## Screen reader test

De pagina is grotendeels toegankelijk voor screen readers, maar er zijn een aantal elementen die beter kunnen, zoals het taal-menu, wat niet goed beschreven wordt door de screenreader.

## Interactive elements test

In deze test deed Walibi het eigenlijk erg slecht. Op veel van de input elementen was geen hover effect toegewezen, waardoor het soms lastig te zien was welke elementen wel en niet interactive waren.

## Headings and landmarks test

De headings en de landmarks zijn op de Walibi pagina goed gestructureerd, en de pagina is ook goed te navigeren met een screen reader. Ook is er een tab-knop om te skippen naar een landmark voor de main content, maar op de home pagina schijnt deze knop niets te doen.