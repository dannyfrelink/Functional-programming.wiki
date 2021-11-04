## Woensdag 03-11

De afgelopen 2 dagen ben ik veel bezig geweest met het filteren van mijn NPM package 'countries-list' om de currencies van de landen allemaal op te kunnen splitsen per continent. Dit was uiteindelijk gelukt, zoals te lezen is bij [dag 7](https://github.com/dannyfrelink/Functional-programming/wiki/Logboek-dag-6-&-7#dinsdag-02-11). Vandaag is het dus eindelijk tijd om de data uit mijn API te gaan verdelen over de verschillende continenten. Ik had al wat dingen in mijn hoofd hoe ik dit eventueel voor elkaar zou kunnen krijgen, dus ik kan meteen aan de slag.

Mijn eerste gedachte is om een manier te verzinnen hoe ik kan kijken of de key van mijn dataset gelijk is aan de waarde in mijn variabelen (opgesplitst per continent). Hiervoor ga ik een _forEach()_ loop gebruiken om te kunnen controleren of een individuele key gelijk is aan 1 van de waardes in mijn variabelen.

```js
Object.keys(data.rates).forEach(key => {
    console.log(key);
});
```

Om te kunnen kijken of de _key_ gelijk is aan een waarde in mijn variabelen ga ik op zoek naar een manier om in een object te kunnen zoeken. Ik vind redelijk snel de optie _hasOwnProperty()_, maar omdat ik er een _Set Object_ van heb gemaakt, werkt dit niet zoals ik wil. Na kort verder zoeken vind ik de optie _has()_ en ook deze probeer ik uit. Dit keer met groter succes. Ik hou een array over met hierin alleen de valuta's die bij `europe` horen.

```js
Object.keys(data.rates).forEach(key => {    
    if(europe.has(key)) {
        console.log(key)
    }
});
```

Vervolgens kwam de vraag: hoe krijg ik het voor elkaar om in een Object.keys().forEach() ook de values mee te kunnen geven. Hiervoor heb ik verschillende dingen uitgeprobeerd (zoals _Object.entries()_, etc.), maar ik kreeg het niet voor elkaar om alleen de values van de gefilterde keys naar voren te krijgen. Uiteindelijk zie ik veel mensen `object[key]` gebruiken en ik begin me af te vragen waarom je dat zou doen in plaats van gewoon `key`. Ik besluit te kijken wat deze waarde terug geeft en kom erachter dat dit de waardes van de aangesloten keys teruggeeft. Met wat oude kennis besluit ik om de twee aan elkaar te plakken in een string door _backticks_ te gebruiken. Dit werkt met _forEach()_ niet zoals ik wil en ik besluit om _map()_ te gebruiken.

```js
europe = Object.keys(data.rates).map(key => {
    if(europe.has(key)) {
        return `${key}: ${data.rates[key]}`
    }
});
```

_Map()_ geeft mij een array terug waarin de waardes die eruit gefilterd heb allemaal zichtbaar zijn, maar de waardes die ik niet wilde zien, zijn vervangen door _undefined_. Aangezien ik deze values uit mijn array wil hebben, ga ik kijken naar een oplossing hiervoor. Ik vind al gauw een oplossing door met _filter()_ de ongewenste values eruit te filteren. Zo blijft er een array over met alle waardes die ik wil hebben.

```js
europe = europe.filter(entry => {
    return entry !== undefined;
});
```

## Donderdag 04-11

Het doel voor vandaag is om een manier te vinden om een functie te kunnen schrijven voor de code van gister, zodat ik mijn code niet voor ieder continent telkens hoef te herhalen. Hiervoor dacht ik allereerst dat het gewoon een kwestie is van 'zet er een functie omheen'. Echter is dit alleen, niet de oplossing. 

```js
// Sorteer API per continent
const filterContinents = continent => {
    Object.keys(data.rates).map(key => {
        if(continent.has(key) && key !== 'EUR') {
            return `${key}: ${data.rates[key]}`;
        }
    });
}

// Undefined uit array verwijderen
const removeUndefined = continent => {
    continent.filter(entry => {
        return entry !== undefined;
    });
}
```

Ik ben eindeloos op zoek gegaan naar hoe ik het zou kunnen doen, maar nergens staat een oplossing voor mijn probleem. Ik heb van alles geprobeerd om aan te passen, maar niks werkte. Het gekke is, is dat wanneer ik een `console.log()` binnen de functie plaats, ik het gewenste resultaat krijg. Wanneer ik deze buiten de functie plaats, krijg ik _undefined_ als resultaat. Na lang kijken naar wat er mis kon zijn, bedacht ik mij ineens dat ik wel de waarde uit de filter return, maar de filter zelf niet uit de functie return. Alsof het woord _return_ magisch is, doet het opeens eindelijk wat ik wil.

```js
// Sorteer API per continent
const filterContinents = continent => {
    return Object.keys(data.rates).map(key => {
        if(continent.has(key) && key !== 'EUR') {
            return `${key}: ${data.rates[key]}`;
        }
    });
}

// Undefined uit array verwijderen
const removeUndefined = continent => {
    return continent.filter(entry => {
        return entry !== undefined;
    });
}
```

Aangezien ik vanaf het begin gewoon ben gaan werken aan mijn code binnen mijn _then()_ en dat niet de bedoeling was, ging ik ook aan de slag om dit aan te passen. Voor het aanmaken van mijn variabelen die afhankelijk waren van mijn NPM package was dit geen probleem en deze kon ik er gewoon buiten zetten. Voor mijn functie waarin ik de data uit de API gebruik is dat niet een kwestie van alleen verplaatsen. Dit heb ik op de volgende manier opgelost:

#### Binnen de _then()_:
```js
europe = filterContinents(data, europe);
europe = removeUndefined(europe);

southAmerika = filterContinents(data, southAmerika);
southAmerika = removeUndefined(southAmerika);

northAmerika = filterContinents(data, northAmerika);
northAmerika = removeUndefined(northAmerika);

africa = filterContinents(data, africa);
africa = removeUndefined(africa);

asia = filterContinents(data, asia);
asia = removeUndefined(asia);

oceania = filterContinents(data, oceania);
oceania = removeUndefined(oceania);
```

#### Buiten de _then()_:
```js
// Sorteer API per continent
const filterContinents = (data, continent) => {
    return Object.keys(data.rates).map(key => {
        if(continent.has(key) && key !== 'EUR') {
            return `${key}: ${data.rates[key]}`;
        }
    });
}
```

Ik besluit om ook alvast een berekening te gaan maken van het gemiddelde van de bedragen per continent. Hiervoor ben ik wederom de functie buiten en het aanroepen binnen de _then()_ gaan schrijven. Voor de functie wil ik dit keer alleen de value meegeven (`data.rates[key]`). Vervolgens moet ik wederom de _undefined_ values eruit filteren met de eerder geschreven functie. Tot slot moet ik het gemiddelde berekenen door met _reduce()_ een simpele functie te schrijven. Ook kies ik ervoor om het bedrag af te ronden door _Math.round()_ te gebruiken. Ik zal hieronder het voorbeeld laten zien voor 1 continent om herhaling te vermijden.

#### Binnen de _then()_:
```js
let valuesEurope = getCurrencyValues(data, europeanCurrencies);
valuesEurope = removeUndefined(valuesEurope);
let averageEurope = Math.round(valuesEurope.reduce((a,b) => a + b, 0) / valuesEurope.length)
```

#### Buiten de _then()_:
```js
// Ophalen alle waardes per continent
const getCurrencyValues = (data, continent) => {
    return Object.keys(data.rates).map(key => {
        if(continent.has(key) && key !== 'EUR') {
            return data.rates[key]
        }
    });
}
```

Tot slot ben ik nog aan het kijken wat ik allemaal kan opschonen en besluit ik een stuk overerving in mijn code aan te gaan pakken. Aangezien ik 6 continenten gebruik, waarvoor telkens dezelfde code gebruikt wordt, bestaat mijn code vaak uit herhaling. Dit stukje herhaling was alleen te vermijden door ook hiervoor een functie te schrijven. Aangezien deze code geen gebruik maakt van de data uit mijn API, hoef ik hiervoor niks toe te voegen binnen de _then()_.

```js
// Sorteer alle currencies per continent
const sortCurrencies = continent => {
    return countries
        .filter(country => country.continent === continent)
        .map(country => country.currency.split(',').shift())
        .reduce((j, k) => j.add(k), new Set())
}

const europeanCurrencies = sortCurrencies('EU');
const southAmericanCurrencies = sortCurrencies('SA');
const northAmericanCurrencies = sortCurrencies('NA');
const africanCurrencies = sortCurrencies('AF');
const asianCurrencies = sortCurrencies('AS');
const oceanianCurrencies = sortCurrencies('OC');
```