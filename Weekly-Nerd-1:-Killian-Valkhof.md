# Weekly nerd 1: Kilian Valkhof

- 20 jaar websites aan het maken
- part of electron govermace team
- maker of polypane (for developers)

##thema: probeer zo min mogelijk JS te gebruiken.

the rule of least power:
kies the programmeertaal dei het moinst kan maar net genoeg kan voor wat jij wil.

Met JS kun je ook te grootte bestanden sturen, denk aan icon sets frameworks. wachten op dowlads duurt lang en kan falen als je bijvoorbeeld onder een tunnel rijdt. CSS en HTML zijn in dat opzicht sneller.

in de afgelopen jaren zijn developers meer aan het luisteren naar gebruikers.

Als je iets geleerd heb om te bouwen hoef je het niet opnieuw te leren in een browser (browser specific), die functie blijft namelijk bestaan.
neemt niet weg dat er ondertussen wel andere methodes zijn die je sneller kunnne helpen met het bouwen van iets nieuws.

## input types

### custom toggles/switches
- checkbox vervangen met een switch: kan gebouwd wordenmet een NPM package of react, want dat is makkelijk. Maar niet altijd de beste manier. Andere manier is HTML & CSS: belangrijk!: appearance: none, zorgt ervoor dat er de "standard" checkbox te custom mizen valt. met een pseudo-element kun je dan een switch maken zoals een ::before

```css
input{
appearance: none;
position: relative;
etc..
}

input:before{
content: "";
position: absolute;
etc..;
}
```
veel gebruikte css voor input is
- :checked
- :focus

nieuwe methode is input:focus-visible geldt als je geen interactie hebt met je muis maar spatie bijvoorbeeld. met outline kun je aangevebn waar je bent bijvoorbeeld.

met safari kun je nu ook dit doen
```html
<input typ="checkbox" switch />
```
een nieuw methode om ipv een checkbox een switch te krijgen, zal dus niet voor chrome werken.
- input::thumb: het rondje 
- input::track: de achtegrond

### datalist element
een soort zoekveld en optie lijst in 1 voor een input veld.
```html
<input list="id-hier"/>
<datalist id="id-hier">
<option></option
<option></option
<option></option
</datalist
```

### Colorpickers
```html
<input type="color"/>
```

fun-fact
Alle browser kiezen een aantal actiegebieden dat ze met bepaalde punten bezig gaan, meestal om de 3 jaar.

## in-page transitions
JQuery was een framework hoe je gemakkelijk elementen kon vinden en er dan wat mee doen. nadeel is dat het vele JS regels nodig heeft. daartegenover staat CSS met: scroll-behaviour: smooth; 1 regel en de browser kan dit dus ook veel sneller.

In JS kan dit ook: 
```JS
window.scrollTo({
top: 1000;
behaviuor: smooth;})
```

Wat als mensen niet tegen dit scrollen kunnen?
hiervoor hebben ze met CSS een @media en prefers-reduces-motion: no-preference dan op html elemnet behaviour: smooth.

CSS regel voor afstand van top naar gescrollde element is:
scroll-margin-top: 100px;

stopt dus 100px voordat de bovenkant is bereikt, handig als je daar een header bijvoorbeeld hebt.

en :target pseudo-class kan aangeven of je ook naar het juiste element kijkt met outline en transition. 

voor elementen die even moeten blijven staan kun je position sticky gebruiken. deze blijven staan als ie aan de top staat als je op dat onderdeel bent gescrollt. en met top: 50% kun je hem halverwege vastzetten bijvoorbeeld. de parent moet dus een relative krijgen en het elemnt dat sticky moet blijven geef je sticky.

## carousels/sliders
Met CSS kun je scroll-snap gebruiken. scroll-snap-type: x mandatory op parent element & op child-elementen scroll-snap-align: start 

## accordions
accordions laten niet in 1 keer allemaalt tekst zien. met Details en summary kun je dit mooier oplossen.

<details open>
<summary>dit is in eerste instanbtie zichtbaar</summary>
<p> dit nog niet totdat je klikt op de summary </p>
</details

summary::marker kun je ook gebruiken met icons: content: 'icon hier';
[open]summary::marker{ content: 'icon hier'} voor als de accordion open gaat kun je de icon veranderen.

De <dialog> methiode heeft wel JS nodig, en is ook vrij nieuw met HTML. is een nieuwe manier voor Alert bijvoorbeeld. Nadeel aan alert is dat JS niet meer draait totdat je op ja of nee hebt geklikt. Dialog verhelpt dit aan laat JS nog wel draaien. hoe doe je dit:

<dialog>
<form methode="dialog">
h1> title van box</h1>
<button>close</button>
</form>
<?dialog

<button onclick="$$('dialog').showmodal()">show the dialog</button
Zorgt ervoor dat dit de aller bovenste layer wordt ook wel de "Top-layer", z-index zal dus ook niks doen dan.

je kunt dus ook door middel van dialog:backdrop een achtergrond maken met CSS: backdrop:filter: blur(4px) en background: #fff;
Buiten the dialog klikken zorgt er niet voor dat ie weggaat daar heb je nog wel JS voor nodig.

## Container Queries
zijn soort van media-queries maar dan niet op hoe breed of hoog je window is maar op element niveau.


