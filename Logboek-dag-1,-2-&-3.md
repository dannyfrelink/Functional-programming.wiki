## Maandag 25-10

Wij beginnen deze dat met een uitleg over wat het vak inhoud. Wat wordt de planning en wat wordt van van ons verwacht. Vervolgens krijgen wij een vragenlijst om in te vullen, waar onze eigen dataset van gemaakt zal worden. Wanneer de dataset tot onze beschikking was, besloot ik om deze in mijn code editor toe te voegen om te kunnen opschonen. Ik koos ervoor om alle antwoorden die bij 1 vraag horen handmatig onder elkaar te zetten in een array, zodat ik deze later makkelijk kan gebruiken.

## Dinsdag 26-10

Vandaag werd tijdens de korte uitleg toegelicht dat het nog niet de bedoeling was om al op te schonen en dit zeker niet handmatig te doen. Het is juist de bedoeling dat wij dit door middel van functions gaan doen. Aangezien niet alle data hoeft worden opgeschoond, ben ik gaan kijken naar vragen die ik wellicht zou willen gebruiken voor mijn opschoning. Ik wilde vragen vinden waar meerdere soorten opschoning voor nodig was, zodat ik hier meer mee kan oefenen. Ik besloot uiteindelijk om te gaan voor de vraag: <i>Wat wil je worden als je groot bent?</i>, aangezien ik hier ook aan het werk kan met het aanpassen van verschillende antwoorden.

Dit is ook de dag dat ik een beginnetje heb gemaakt met het schrijven van mijn functions. Ik ben gaan proberen om eerst alle antwoorden van één vraag op te halen en deze er dus tussenuit te filteren. Vervolgens ben ik ook gaan proberen om ervoor te zorgen dat ik deze antwoorden allemaal een hoofdletter als beginletter kan meegeven. Hieronder is mijn (werkende) code hiervoor terug te vinden:

```js
const data = require('./data.json');
const lodash = require('lodash');

const futureJob = 'Wat wil je worden als je groot bent?';

// Antwoorden van vraag ophalen
const answersFutureJob = data.map(answers =>
    answers[futureJob]
);

// Eerste letter van woord hoofdletter geven
const capitalizeJob = data.map(word => 
    lodash.capitalize(word[futureJob])
);
```

## Woensdag 27-10

Deze dag begint met een korte uitleg over functional programming, met hierbij een kort verduidelijkend filmpje. Hierin viel mij al gauw op dat de code die ik hiervoor heb geschreven, niet onder functional programming valt. Vandaag is het dus de bedoeling om ervoor te zorgen dat ik mijn code verbeter en uiteraard ook verder werk aan andere functions. Het omzetten van mijn code naar pure functions was lastiger dan ik had verwacht. Zo was mijn eerste poging (zie hieronder) dan ook geen succes.

```js
function getAnswers(question) {
    data.map(answers =>
        answers[question]
    );
}
```

Nadat ik hulp had gevraagd aan mijn supportgroepje en later ook aan Suus kreeg ik een aantal artikelen die mij hierbij zouden kunnen helpen. Om eerlijk te zijn, vond ik het maar lastig om precies te kunnen vinden wat nou daadwerkelijk het probleem was. Tot ik met het geniale plan kwam om gewoon eens _return_ aan mijn code toe te voegen en poef, opeens werkte het. Hieronder is dus mijn opschoning van de code van dinsdag te vinden.

```js
// Lowercase antwoorden van vraag ophalen
function getLowercaseAnswers(question) {
    return data.map(answers =>
        answers[question].toLowerCase()
    );
}

console.log(getLowercaseAnswers('Wat wil je worden als je groot bent?'));

// Eerste letter van woord hoofdletter geven
function capitalizeAnswers(question) {
    return data.map(answers =>
        lodash.capitalize(answers[question])
    );
}
```

Zoals ik eerder al aangaf, zijn er bij deze vraag veel antwoorden die hetzelfde zijn, maar anders gespeld worden. Voor het opschonen, is het dus de bedoeling om ervoor te zorgen dat deze allemaal gelijk getrokken worden. Hiervoor ben ik gaan proberen om eerst de antwoorden die onderdeel zijn van één soort antwoord allemaal te filteren. Na een tijdje geprobeerd te hebben, vond ik uiteindelijk een manier om de verschillende antwoorden in één variabele te selecteren. Vervolgens was het de bedoeling om voor iedere (forEach) vraag het antwoord aan te passen naar een antwoord naar keuze. Ook dit ging niet meteen soepel, maar met wat hulp van Vincent is het, zoals hieronder te zien is, uiteindelijk gelukt.

```js
const changeAnswers = data.filter(answers => 
    answers['Wat wil je worden als je groot bent?'].match('(front|Front)')
);

changeAnswers.forEach(answer => 
    answer['Wat wil je worden als je groot bent?'] = 'Front-end Developer'
);
```

Echter was dit alleen de oplossing als je maar één soort antwoord hoeft aan te passen. Wanneer ik dus alle _geen idee_'s gelijk wil trekken, zou ik het hele stukje code weer opnieuw moeten schrijven. Ik heb verschillende manieren geprobeerd om dit te vereenvoudigen, maar dat is mij helaas nog niet gelukt. Ik ga hier donderdag verder mee aan de slag!