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