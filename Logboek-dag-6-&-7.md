## Maandag 01-11

Vandaag is het tijd om met een openbare API aan de slag te gaan en deze op te halen in jouw code editor. Hiervoor ben ik als eerste op zoek gegaan naar een API die mij interesseerde. Ik kwam uit bij een currency exchange rate API waar ik wel een leuk idee bij kon bedenken. Het leek mij leuk om een vergelijking te maken tussen landen wat je voor 1 euro zou krijgen. Hiervoor ben ik verschillende currency API's gaan bekijken en uitproberen in m'n code editor. Uiteindelijk vond ik een API die automatisch alle waardes per valuta geeft bij een waarde van 1 euro. Hieronder is te zien hoe ik deze API heb opgehaald.

```js
import fetch from 'node-fetch';

fetch('https://exchangerate-api.p.rapidapi.com/rapid/latest/EUR', {
	'method': 'GET',
	'headers': {
		'x-rapidapi-host': 'exchangerate-api.p.rapidapi.com',
		'x-rapidapi-key': 'd049923f05mshe1a2ad3cc776bebp102006jsnd2a7bbcc040d'
	}
})
    .then(res => res.json())
    .then(data => {
        console.log(data.rates)
    })
    .catch(err => {
        console.error(err);
    });
```

Vervolgens ben ik gaan nadenken over hoe ik mijn code eventueel zou kunnen opschonen. Ik kwam erachter dat er eigenlijk vrij weinig op te schonen viel aan mijn data. Na een tijdje brainstormen over wat ik zou kunnen doen, kwam ik op het idee om de valuta's per continent in te gaan delen. Hiervoor ben ik een aparte package gaan downloaden met een lijst van alle landen. Het doel gaat dus zijn om per valuta te gaan kijken bij welk continent zij horen. Hieronder is te zien hoe ik daar een begin aan heb gemaakt.

```js
import fetch from 'node-fetch';
import countriesList from 'countries-list'
const countries = Object.values(countriesList.countries); 

// https://rapidapi.com/exchangerateapi/api/exchangerate-api/
fetch('https://exchangerate-api.p.rapidapi.com/rapid/latest/EUR', {
	'method': 'GET',
	'headers': {
		'x-rapidapi-host': 'exchangerate-api.p.rapidapi.com',
		'x-rapidapi-key': 'd049923f05mshe1a2ad3cc776bebp102006jsnd2a7bbcc040d'
	}
})
    .then(res => res.json())
    .then(data => {
        let allCurrencies= [];

        countries.forEach(country => {
            allCurrencies.push(country.currency)
        });

        console.log(allCurrencies);

        const test = Object.keys(data.rates).forEach(key => {
            if(allCurrencies.includes(key)) {
                console.log('test');
            }
        });

        // console.log(test);


    })
    .catch(err => {
        console.error(err);
    });
```

## Dinsdag 02-11

Voor het opsplitsen van mijn valuta in continenten ben ik gaan werken met _switch_. Hiervoor heb ik met _case_ de verschillende continenten opgesplitst en zo de waardes van de currency aan verschillende variabelen meegegeven. Hieronder is te zien hoe ik dat heb gedaan:

```js
countries.forEach(country => {
    const currencies = country.currency.split(',').shift();

    switch(country.continent) {
        case 'SA':
            southAmerika.push(currencies)
            break;
        case 'NA':
            northAmerika.push(currencies)
            break;
        case 'EU':
            europe.push(currencies)
            break;
        case 'AF':
            afrika.push(currencies)
            break;
        case 'AS':
            asia.push(currencies)
            break;
        case 'OC':
            oceania.push(currencies)
            break;
        case 'AN':
            antartica.push(currencies)
            break;
    }
});
```

Nadat ik alle valuta's die bij de continenten hoorde allemaal in aparte arrays had gekregen, kwam ik erachter dat er veel dubbele in de arrays  naar voren kwamen. Dit was voor mijn code niet nodig en ben ik dus een manier gaan zoeken om de dubbelen als één weer te geven. Hiervoor ben ik gebruik gaan maken van Set en hieronder is te zien hoe ik dat heb gedaan.

```js
southAmerika = [...new Set(southAmerika)];
northAmerika = [...new Set(northAmerika)];
europe = [...new Set(europe)];
afrika = [...new Set(afrika)];
asia = [...new Set(asia)];
oceania = [...new Set(oceania)];
antartica = [...new Set(antartica)];
```

Uiteraard vond ik het erg fijn dat ik code had gevonden die voor mij werkte en de gewenste uitkomst weergaf, maar ik vond dat er toch veel herhaling was. Ik ben meerdere oplossingen gaan proberen om ervoor te zorgen dat mijn code verkleind werd. Helaas lukte het mij telkens maar niet om iets aan de praat te krijgen. Uiteindelijk besloot ik om om hulp te vragen en kwam Robert met een geniale oplossing voor mijn probleem. Hieronder is te zien hoe ik per variabele eerst _filter_ op de continenten, vervolgens pak ik daarvan met _map_ alle valuta's die daarbij horen en tot slot haal ik met _reduce_ alle dubbele waardes uit de array.

```js
let europe = countries
    .filter(country => country.continent === 'EU')
    .map(country => country.currency.split(',').shift())
    .reduce((j, k) => j.add(k), new Set())

let southAmerika = countries
    .filter(country => country.continent === 'SA')
    .map(country => country.currency.split(',').shift())
    .reduce((j, k) => j.add(k), new Set())

let northAmerika = countries
    .filter(country => country.continent === 'NA')
    .map(country => country.currency.split(',').shift())
    .reduce((j, k) => j.add(k), new Set())

let africa = countries
    .filter(country => country.continent === 'AF')
    .map(country => country.currency.split(',').shift())
    .reduce((j, k) => j.add(k), new Set())

let asia = countries
    .filter(country => country.continent === 'AS')
    .map(country => country.currency.split(',').shift())
    .reduce((j, k) => j.add(k), new Set())

let oceania = countries
    .filter(country => country.continent === 'OC')
    .map(country => country.currency.split(',').shift())
    .reduce((j, k) => j.add(k), new Set())
```

Verder ben ik vandaag veel bezig geweest met de ietwat saaiere taken (naar mijn mening), namelijk documentatie. Ik ben veel bezig geweest met het indelen van de onderdelen in mijn Wiki, het maken van een toegankelijke sidebar, etc. Ook heb ik gewerkt aan het opschonen van mijn code. Zo heb ik vaak de neiging om code die ik eerder heb geschreven, maar nu niet meer gebruik, toch te laten staan in mijn code editor. Vaak comment ik het weg en staat het vervolgens nog dagen te niksen, voor het geval dat ik het ooit nog wil gebruiken. Vandaag was de dag om hier allemaal afscheid van te nemen. Tot slot ben ik ook begonnen aan het opmaken van mijn README.