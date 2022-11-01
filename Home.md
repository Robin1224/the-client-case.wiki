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