## Functional Programming

In mijn optiek is functional programming het schrijven van functions op een zodanige manier dat je deze later makkelijk kan hergebruiken. Op deze manier wordt de code gemakkelijker te lezen en betrouwbaarder. Bij functional programming wordt vaak gebruik gemaakt van Higher order functions, wat inhoudt dat functions genest in andere functions zijn. 

Functional programming bestaat voornamelijk uit _pure functions_. Dit zijn functions die een input neemt en een output retourneert zonder ooit de status van een variabele te veranderen. In andere woorden, een functie die dezelfde waarde meekrijgt, zal altijd hetzelfde resultaat weergeven, ongeacht de voorafgaande procedure.

#### Pure function:
```js
Function Pure(a,b) {
    return a+b;
}
```

#### Impure function:
```js
int z;
function notPure(){
    z = z+10;
}
```

## Hoisting

Het JavaScript begrip _Hoisting_ is het standaard gedrag van JavaScript om alle declaraties van variabelen naar de bovenkant van de huidige scope te plaatsen (huidige script of huidige functie). Doordat dit gebeurt, kan een variabele (aangeroepen met var) aangeroepen worden, nadat deze al eerder een waarde heeft gekregen. Hieronder zijn twee voorbeelden te zien die hetzelfde werken, maar anders opgesteld zijn.

**Voorbeeld 1:**
```js
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

**Voorbeeld 2:**
```js
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element
```

### Let & Const

Declaraties van variabelen die aangeroepen worden met _let_ of _const_ worden ook naar boven verplaatst, maar krijgen geen waarde. Deze variabelen kunnen pas gebruikt worden als deze ervoor worden aangemaakt. Onderstaand zijn twee voorbeelden te zien van wanneer het niet werkt, waarbij bij de _let_ een ReferenceError en bij de _const_ een syntax error plaatsvindt.

**Voorbeeld let:**
```js
carName = "Volvo";
let carName;
```

**Voorbeeld const:**
```js
carName = "Volvo";
const carName;
```

### Waardes geen Hoisting

Wanneer er een variabele is aangemaakt onder aan het bestand en hieraan een bepaalde waarde wordt gegeven, wordt door Hoisting de variabele naar boven verplaatst. Echter wordt de waarde van deze variabele niet ook naar boven verplaatst en krijgt deze variabele dus geen waarde met zich mee. De twee voorbeelden hieronder zijn in werking hetzelfde. Wanneer op de wijze van voorbeeld 1 geschreven wordt, wordt het door JavaScript als voorbeeld 2 gelezen.

**Voorbeeld 1:**
```js
var x = 5; // Initialize x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

var y = 7; // Initialize y
```

**Voorbeeld 2:**
```js
var x = 5; // Initialize x
var y;     // Declare y

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

y = 7;    // Assign 7 to y
```

## Scope

In JavaScript wordt er vaak gesproken over de term _Scope_. Binnen deze term zijn er twee verschillende vormen, namelijk de _Local Scope_ en de _Global Scope_. Het onderscheidt tussen de twee is de locatie waar de variabele genesteld is.

### Local Scope

Bij de Local Scope wordt de variabele die bij de functie hoort genesteld binnen de functie. Doordat het binnen de functie verwerkt is, kan deze variabele ook alleen maar binnen deze functie aangeroepen worden. Dit betekent dus dat de variabele local is in de functie. Hieronder is een voorbeeld te zien van een Local Scope:

```js
// code here can NOT use carName

function myFunction() {
  var carName = "Volvo";

  // code here CAN use carName

}
```

### Global Scope

Wanneer een variabele buiten de functie wordt aangemaakt, wordt er gesproken van een _Global Scope_. Doordat de variabele buiten de functie is aangemaakt, is het mogelijk om deze variabele in het gehele JavaScript bestand te gebruiken, wat het dus global maakt. Hieronder is een voorbeeld te zien van een Global Scope:

```js
var carName = "Volvo";

// code here can use carName

function myFunction() {

  // code here can also use carName

}
```

### Automatische Global Scope

Wanneer er een variabele binnen een functie wordt aangemaakt, maar er geen var, const of let aan mee wordt gegeven. Wordt er vanuit gegaan dat deze variabele global is. In dit geval wordt deze variabele dus automatisch toegevoegd aan de Global Scope. Hieronder is een voorbeeld te zien van een Automatische Global Scope, waarbij _carName_ dus automatisch een Global Scope is geworden:

```js
myFunction();

// code here can use carName

function myFunction() {
  carName = "Volvo";
}
```

#### Bronnen
* Wat is functioneel programmeren?. (z.d.). Netinbag. Geraadpleegd op 27 oktober 2021, van https://www.netinbag.com/nl/internet/what-is-functional-programming.html
* What is Functional Programming? Tutorial with Example. (October 7, 2021). M. Martin. Geraadpleegd op 27 oktober 2021, van https://www.guru99.com/functional-programming-tutorial.html
* JavaScript Hoisting. (z.d.). W3schools. Geraadpleegd op 2 november 2021, van https://www.w3schools.com/js/js_hoisting.asp
* Scope: JavaScript Scope. (z.d.). W3schools. Geraadpleegd op 2 november 2021, van https://www.w3schools.com/js/js_scope.asp#:%7E:text=JavaScript%20has%20function%20scope%3A%20Each,visible)%20from%20outside%20the%20function.