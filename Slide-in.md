## Slide-in
Om ons project wat meer te laten leven leek het ons leuk om wat effecten toe te voegen. <br>
Het idee was dat wanneer je bij het hoofdstuk "How much is Mozambique losing?" komt, het land er vanaf de zijkant invliegt.

Na wat rondzoeken op het internet en heel wat moeilijke JavaScript codes tegen te komen, bleek het dat het ook mogelijk is met CSS. <br>
We hebben er dus uiteindelijk voor gekozen om gebruik te maken van een hover over de gehele pagina.

## Onze code
Om de slide op onze site te laten werken is eigenlijk niet veel nodig. 

De HTML
```
<div class="page pageVer">
     <div class="wrapper">
        <img src="/images/mozambique.png" alt="Mozambique" id="slide">

        <section>
          <h1>How much is Mozambique losing?</h1>
        </section>
     </div>
</div>
```
De CSS
```
.wrapper {
  position: relative;
  overflow: hidden;
  width: 100%;
  height: 100%;
}

#slide {
  position: absolute;
  left: -100%;
  height: 100%;
  transition: 1s ease-out 5s;
}

.wrapper:hover #slide {
  transition: 1s;
  left: 0;
}
```

Door de HTML juist in te delen kun er met de CSS worden aangegeven dat wanneer er over de wrapper wordt gehovert, er een transitie moet gebeuren. Ook geven we aan de dat transitie van links moet komen. <br>
Met `ease-out` geven we aan dat de afbeelding niet meteen moet verdwijnen wanneer een gebruiker niet meer op de wrapper zit met zijn/haar muis. Dit geeft je als lezer wat meer rust stel dat gebeurd. Wel blijft op deze manier de animatie niet verloren wanneer je er eenmaal een keer langs bent geweest. Kom je als gebruiker later weer terug dan zal de animatie weer gebeuren.

## Bronnen
* https://alvarotrigo.com/blog/css-animations-scroll/
* https://codepen.io/Digitango/pen/eRRZaP?editors=1100
* https://www.w3schools.com/jquery/jquery_slide.asp
* http://jsfiddle.net/2vLjU/1/
* https://css-irl.info/css-only-slide-up-caption-hover-effect