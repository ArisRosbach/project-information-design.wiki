## Countries that are involved
Op onze site is er een wereldbol te vinden die in principe werkt als een datavisualisatie. <br>
Maar hier is veel technisch onderzoek aan vooraf gegaan.

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/94171125/213676144-a593d8eb-286d-46ac-9a9d-8dcbea303290.png" />
</p>


## Tooltip
Eerst was de wereld een losse bol met allemaal verschillend gekleurde landen. Het idee was om een tooltip te maken, dan wanneer je er als gebruiker overheen hovert de naam van het land in beeld kwam.

Een tooltip maken bleek niet heel moeilijk. Het lastige was echter dat de hover over een afbeelding moest plaatsvinden. Wanneer er een div werd gemaakt en transparant over een land werd gepositioneerd, zag dit er prima uit op het scherm van de maker. Maar scherm groottes zijn variabel. Dus bij teamgenoten bleek bijvoorbeeld Italië op de plek van Nederland te zitten.

<p align="center">
  <img width="40%" src="https://user-images.githubusercontent.com/94171125/213675767-e5678e77-c0dd-4915-9b01-877c9ac01001.png" />
</p>

### Bronnen
* https://codepen.io/giorgi225/pen/dyjbqgm?editors=1100
* https://www.w3schools.com/css/css_tooltip.asp
* https://stackoverflow.com/questions/32800060/css-place-a-div-always-in-the-same-place

## Buttons
Uiteindelijk is er door ons gebruik gemaakt van Javascript. Met buttons kan gefilterd worden op de landen die op een bepaalde manier betrokken zijn met Mozambique. 

### Onze code
De CSS
```
.page2ver {
  background-image: url(/images/bolAC.png), url(/images/page2ver.png);
  background-size: cover;
  background-repeat: no-repeat;
  background-position: left top;
}

.page2verAC {
  background-image: url(/images/bolAC.png), url(/images/page2ver.png);
}

.page2verTT {
  background-image: url(/images/bolTT.png), url(/images/page2ver.png);
}

.page2verMI {
  background-image: url(/images/bolMI.png), url(/images/page2ver.png);
}

.page2verTN {
  background-image: url(/images/bolTT.png), url(/images/page2ver.png);
}
```

De JavaScript
```
const page2ver = document.getElementById("2ver");

document.querySelectorAll("button.involved").forEach(button => {
  button.addEventListener("click", e => {
    page2ver.className = 'page page2ver';

    if(e.target.id == "TT"){
      page2ver.classList.add("page2verTT");
    } else if (e.target.id == "TN"){
      page2ver.classList.add("page2verTN");
    } else if (e.target.id == "MI"){
      page2ver.classList.add("page2verMI");
    } 
  });
})
```

We maken gebruik van CSS classes met dubbele `background-image` omdat dit project met [Vercel](https://vercel.com/) online staat. Wanneer er dan in de Javascript een `src` wordt aangepast zal deze niet overeenkomen met de urls van vercel. Dit wordt voorkomen met de classes.

In de Javascript wordt eerst voor de `page2ver` pagina de classes terug gezet naar de originele classes. Dit zorgt ervoor dat de buttons meerdere malen aangeklikt kunnen worden. Vervolgens wordt de `id` van de aangeklikte button vergeleken. Wanneer deze met 1 van de if statements overeenkomt wordt de bijbehorende class aan de pagina toegevoegd. <br>
Op deze manier kan de gebruiker filteren op de gemaakte datavisualisatie.

### Bronnen
* https://stackoverflow.com/questions/30299693/js-remove-all-classes-from-element
* https://www.w3schools.com/css/css3_backgrounds.asp
* https://www.w3schools.com/jsref/prop_img_src.asp
