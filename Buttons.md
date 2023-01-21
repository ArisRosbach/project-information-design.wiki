## Navigatie
Als gebruiker kun je op 2 manieren door de website navigeren. Met je muis/trackpad, maar ook met de navigatiebuttons die op elke pagina te vinden zijn. <br>
In de eerste versie zag de javaScript daarvoor er als volgt uit:
<p align="center">
  <img height="400px" src="https://user-images.githubusercontent.com/94171125/213869194-60d2327b-1d6f-476b-bb66-943e458e8b03.JPG" />
  <img height="400px" src="https://user-images.githubusercontent.com/94171125/213869196-5d507a8d-8cfb-4b63-9ad1-d9a8cd702fc8.JPG" />
</p>

Zoals te zien is, is er ontzettend veel herhaling. Dit zorgt voor een onnodig lang bestand. Na hulp te hebben gevraagd is dit opgelost.

### Onze Code
```
// Buttons nav
document.querySelectorAll("button.nav").forEach(button => {
  button.addEventListener("click", e => {
    let page = document.querySelector("."+e.target.parentElement.value);
    page.scrollIntoView({ behavior: 'smooth', block: 'center' });
  });
})
```

Het werkt als volgt. <br>
Alle buttons hebben in de HTML een value meegekregen. Als voorbeeld nemen we die van de intro pagina. <br>
```
<button value="page1ver" class="nav">
    <img src="/images/buttonDown.png" alt="Down" class="button">
</button>
```

In de JavaScript worden eerst alle buttons geselecteerd die de `class="nav"` hebben. Vervolgens wordt er een constante gemaakt genaamd `page`. Hierin wordt de value van de button opgehaald. Aangezien de buttons afbeeldingen zijn, moet de `parentElement` aangroepen worden. Dit zijn de buttons namelijk. <br>
Daarna wordt er gezegd dat deze pagina in beeld moet komen. In dit geval is dat `page1ver`. Op deze manier zorgt de `value` ervoor dat de juiste pagina in beeld komt.

## Kaart
Naast navigatie buttons hebben we ook een kaartje die in beeld komt. Ook dit is een button. 

Net als bij de navigatie buttons waren er eerst allerlei constantes gemaakt en steeds hetzelfde stukje code herhaald om ze in beeld en uit beeld te laten komen.
<p align="center">
  <img width="40%" src="https://user-images.githubusercontent.com/94171125/213869661-8c718145-6dd2-4112-93b3-ed17677992fe.JPG" />
</p>

Ook dit is weer met en functie opgelost.

### Onze Code
De CSS
```
.map {
  cursor: pointer;
  position: absolute;
  right: -15.3em;
  top: 2em;
  transition: 0.5s;
}

.mapClicked {
  right: -0.5em;
  transition: 0.5s;
}
```

De JavaScript
```
// Buttons maps
document.querySelectorAll("button.maps").forEach(button => {
  button.addEventListener("click", e => {
    let map = document.getElementById(e.target.id);
    map.classList.toggle("mapClicked");
  });
})
```

In de JavaScript worden nu eerst alle buttons met de `class="map"` geselecteerd. vervolgens wordt de kaart gedefineerd. Elke kaart is een andere afbeelding dus heeft ook een eigen `id` gekregen. Vervolgens wordt aan de map met het overeenkomende id een `class` toegevoegd met de naam `mapClicked`. In de CSS is te zien dat dit ervoor zorgt dat met een `transition` de positie wordt veranderd.

## Bronnen
* https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList/toggle
* https://developer.mozilla.org/en-US/docs/Web/API/Element/id
* https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView
* https://codepen.io/gregrickaby/pen/abqRMvR
