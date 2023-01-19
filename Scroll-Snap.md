Dit project is volledig afhankelijk van Scroll snap. Hier wordt uitgelegd hoe het werkt en hoe het binnen dit project is toegepast.

## Wat is het?
Scroll snap is een manier van coderen die kan bijdragen aan het vertellen van een verhaal.<br>
Je zorgt, op verschillende manieren, dat een gebruiker door een verhaal heen kan scrollen waarbij het scherm op een bepaalde manier in beeld komt. Een manier die jij hebt vast gesteld. Dus je gebruiker scrolt door je project en daarbij heb jij ervoor gezorgd dat deze naar een volgend punt gaat.
Hierbij kun je zelf kiezen hoe strikt dit scrollen snap gebeurt. <br>
In de afbeelding hieronder zie je daar een goed voorbeeld van, wanneer een gebruiker naar het volgende blok scrolt zal het blauwe punt altijd in het midden te zien zijn.
<p align="center">
  <img width="40%" src="https://user-images.githubusercontent.com/94171125/201875065-5d60bee7-6f2e-485e-baa7-0ce30ce3930e.png" />
</p>


## Hoe werkt het?
Je hebt een overflow nodig om scroll snap points te maken <br>
Dit kan door Clipping, Horizontal scroll, Vertical scroll, Block en Inline. <br>
Maar ook kan het zowel horizontaal als vertical.

### De basis
```
/* for the scroll port */
scroll-snap-type: x proximity;
scroll-snap-type: y mandatory;

/* for scroll items */
scroll-snap-align: start || center || end;
```

## Test
Voordat we ons gehele idee hadden uitgewerkt hebben we een test opgezet die ons vertelde of ons idee überhaupt werkt. 

Daarom is er een [codepen](https://codepen.io/Arisr/pen/gOjOJZY?editors=1100) gemaakt waarin een schetsachtig idee is uitgewerkt. Zo konden we kijken wat de mogelijkheden zijn en eventueel toen al wat dingen uittesten voordat we er helemaal ontwerpen voor gingen maken wat achteraf technisch niet haalbaar bleekt te zijn.

## Onze code
De HTML
```
<body>
  <div class="body">

    <div class="page ">
      <div class="hor-slider">

        <div class="page pageHor"></div>
        <div class="page pageHor"></div>
        <div class="page pageHor"></div>

      </div>
    </div>

    <div class="page pageVer"></div>
    <div class="page pageVer"></div>
    <div class="page pageVer"></div>

  </div>
</body>
```
De CSS
```
.body {
  display: flex;
  flex-direction: column;
  flex-wrap: nowrap;
  overflow-x: auto;
  height: 100vh;

  scroll-snap-type: mandatory;
  scroll-snap-points-y: repeat(100vh);
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
}

.page {
  width: 100%;
  height: 100%;
  flex: 0 0 auto;
  scroll-snap-align: center center;
}

.hor-slider {
  display: flex;
  overflow-x: auto;
  height: 100vh;
  scroll-snap-type: x mandatory;
}
```

Kort uitgelegd is de code hierboven nodig om onze site te laten werken. <br>
De `<div>` met de `class="body"` zorgt ervoor dat de scrollsnap mogelijk is op de y-as. De class `.page` zorgt ervoor dat alle pagina's zo groot zijn als het scherm waardoor het lijkt dat je een heel scherm verder scrolt. `.hor-slider` zorgt ervoor dat wanneer deze class aan een div wordt toegevoegd dat daarbinnen naast verticaal ook horizontaal kan worden gescrold.

## Bronnen
Aangezien onze kennis nog niet erg groot was zijn er veel bronnen geraadpleegd en bekeken om te kijken wat de mogelijkheden waren en te begrijpen hoe scroll snap werkt.
* https://oh-snap.netlify.app/#overscroll
* https://www.youtube.com/watch?v=34zcWFLCDIc
* https://codepen.io/calebmisclevitz/pen/MmzmJz 
* https://alvarotrigo.com/blog/css-animations-scroll/
* https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type
* https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelector
* https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView 
