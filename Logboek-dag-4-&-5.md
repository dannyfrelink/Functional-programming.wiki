## Donderdag 28-10

Aangezien ik gister er niet helemaal uit kwam met hoe ik mijn code moest verbeteren ([zie logboek woensdag 27-10](https://github.com/dannyfrelink/Functional-programming/wiki/Logboek-dag-1,-2-&-3#woensdag-27-10)), ben ik vandaag hiermee verder gegaan. Het probleem was dat ik mijn code allemaal in één functie wilde toevoegen in plaats van telkens functies te moeten kopiëren en plakken. Ik had al een aantal opties in mijn hoofd hoe ik dit zou kunnen doen, dus ben hier meteen mee aan de slag gegaan. Tot mijn verbazing had ik al snel een manier gevonden om het allemaal in één functie te zetten. Bij deze manier moet nog steeds wel een beetje gekopieerd en geplakt worden, maar minder dan in mijn eerdere code. Ik heb voor de zekerheid nog even feedback gevraagd aan de docenten of dit wel onder functional programming valt, maar geen reactie op ontvangen. Hieronder is mijn verbeterde code te vinden:

```js
let frontEnd;
let geenIdee;


function filterAnswers() {
    frontEnd = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('(front|Front)')
    );
    geenIdee = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('(geen|Geen)')
    );
}

filterAnswers();

function changeAnswers() {
    frontEnd.forEach(answer => 
        answer['Wat wil je worden als je groot bent?'] = 'Front-end Developer'
    );
    geenIdee.forEach(answer => 
        answer['Wat wil je worden als je groot bent?'] = 'Geen idee'
    );
}

changeAnswers();
```

Ik ben mij ervan bewust dat ik ook alles in één functie had kunnen zetten, maar aangezien het één dient om de antwoorden eruit te filteren en het ander voor het aanpassen van de antwoorden, vond ik het zelf overzichtelijker om dit gescheiden te houden. Nu ik de manier gevonden heb, ging ik kijken of er nog meer soortgelijke antwoorden waren die ik beter één benaming kon geven en heb deze toegevoegd aan mijn code. Hieronder is mijn vorige code met deze toevoegingen te vinden.

```js
let frontEnd;
let noIdea;
let happy;
let rich;
let doubleAnswer;

function filterAnswers() {
    frontEnd = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('(front|Front)')
    );
    noIdea = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('(geen|Geen)')
    );
    happy = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('(blij|Gelukkig)')
    );
    rich = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('(rijk|Rijk|Welvarend|Multimiljonair)')
    );
    doubleAnswer = data.filter(answers => 
        answers['Wat wil je worden als je groot bent?'].match('( of| /)')
    );
}

filterAnswers();

function changeAnswers() {
    frontEnd.forEach(answer => 
        answer['Wat wil je worden als je groot bent?'] = 'Front-end Developer'
    );
    noIdea.forEach(answer => 
        answer['Wat wil je worden als je groot bent?'] = 'Geen idee'
    );
    happy.forEach(answer => 
        answer['Wat wil je worden als je groot bent?'] = 'Gelukkig'
    );
    rich.forEach(answer => 
        answer['Wat wil je worden als je groot bent?'] = 'Rijk'
    );
    doubleAnswer[0]['Wat wil je worden als je groot bent?'] = doubleAnswer[0]['Wat wil je worden als je groot bent?'].split(' / ').shift()
    doubleAnswer[1]['Wat wil je worden als je groot bent?'] = doubleAnswer[1]['Wat wil je worden als je groot bent?'].split(' of ').shift()

    // doubleAnswer.forEach(answer =>
    //     answer['Wat wil je worden als je groot bent?'].split(' of ' || ' / ').shift()
    // );
}

changeAnswers();
```

Hierin is ook te zien dat ik heb geprobeerd om mensen die een dubbel antwoord hebben gegeven eruit te filteren en hiervoor het eerste antwoord eruit te pakken. Hiervoor zou ik het liefst de manier gebruiken die ik heb weg gecomment (//), maar deze past helaas het antwoord niet aan. Ook lukt het mij niet om twee opties mee te geven aan _.split()_. Vandaar dat ik het voor nu met doubleAnswer[] heb opgelost. Wie weet vind ik later een andere manier of is er iemand met een oplossing voor mij. Er zijn ook een aantal antwoorden met een lege string. Deze zou ik het liefst ook willen omzetten in _Geen idee_, maar deze krijg ik met _.match()_ helaas ook niet te pakken. Ook hiervoor hoop ik nog een oplossing te vinden.

Aangezien ik nu veel overerving zie gebeuren door telkens te moeten specificeren welke vraag ik wil zoeken en dat ik zowel moet filteren op kleine en grote letter, besloot ik om dit aan te passen. Ik heb alle antwoorden van de vraag in kwestie eruit gefilterd en deze een hoofdletter als beginletter meegegeven. Vervolgens heb ik mijn al bestaande code aangepast, zodat dit werkend is met de nieuwe manier. Hieronder is mijn nieuwe code terug te vinden.

```js
let frontEnd;
let noIdea;
let happy;
let rich;
let successful;
let doubleAnswer;
let other;

const capitalizedAnswers = data.map(answers =>
    lodash.capitalize(answers['Wat wil je worden als je groot bent?'])
);

function filterAnswers() {
    frontEnd = capitalizedAnswers.filter(answers => 
        answers.match('Front')
    );
    noIdea = capitalizedAnswers.filter(answers => 
        answers.match('Geen')
    );
    happy = capitalizedAnswers.filter(answers => 
        answers.match('(Blij|Gelukkig)')
    );
    rich = capitalizedAnswers.filter(answers => 
        answers.match('(Rijk|Welvarend|Multimiljonair)')
    );
    successful = capitalizedAnswers.filter(answers => 
        answers.match('Succesvol')
    );
    doubleAnswer = capitalizedAnswers.filter(answers => 
        answers.match('( of | / )')
    );
    other = capitalizedAnswers.filter(answers => 
        !answers.match('(Front|Geen|Blij|Gelukkig|Rijk|Welvarend|Multimiljonair|Succesvol)')
    );
}

filterAnswers();

function changeAnswers() {
    for(var i = 0; i < frontEnd.length; i++){
        frontEnd[i] = 'Front-end Developer';
    }
    for(var i = 0; i < noIdea.length; i++){
        noIdea[i] = 'Geen idee';
    }
    for(var i = 0; i < happy.length; i++){
        happy[i] = 'Gelukkig';
    }
    for(var i = 0; i < rich.length; i++){
        rich[i] = 'Rijk';
    }

    doubleAnswer[0] = doubleAnswer[0].split(' / ').shift()
    doubleAnswer[1] = doubleAnswer[1].split(' of ').shift()
}

changeAnswers();
```

## Vrijdag 29-10

Helaas was ik vandaag ziek en ben ik dus niet in staat geweest om naar school te komen. Uiteraard heb ik wel geprobeerd om thuis zoveel mogelijk voor elkaar te krijgen, maar ik merkte dat ik vandaag veel vast liep. Ik begon met een simpelere en cleanere manier te vinden van de antwoorden aanpassen. Dit is uiteindelijk gelukt met behulp van de demo code van over chaining van Robert. Hieronder is deze code te vinden:

```js
let cleanData = () => {
    // Filter alleen antwoorden van één vraag
    let dataSet = data.map((data) => {
        return data['Wat wil je worden als je groot bent?'];
    });
    
    // Pas alle antwoorden aan
    return changedData = dataSet.map((data) => {
        if (typeof data === 'string' && data.length > 1) {
            data = data
                .toLowerCase()
                .replace(/[^\w\s]/gi, '')
                .replace('frontend', 'front-end')
                .replace(/code designer|front-ender|webdeveloper  webdesigner/gi, 'front-end developer')
                .replace('lead bij een design agency of zelfstandig ondernemer', 'ondernemer')
                .replace(/geen idee we zien wel hoe het loopt|geen idee/gi, 'geen antwoord')
                .replace(/rijk|multimiljonair/gi, 'welvarend')
                .replace('blij', 'gelukkig')
                .replace('fietsen maken', 'fietsenmaker');
                return data.charAt(0).toUpperCase() + data.slice(1);
        } else {
            return 'Geen antwoord';
        }
    });
};

cleanData();
```

Vervolgens ben ik gaan proberen om de antwoorden op de vragen eruit te gaan filteren door gebruik te maken van een cleanere functie. Hiervoor heb ik verschillende soorten opties geprobeerd en begon ik met een filterfunctie in een andere functie. Zo hoopte ik door die functie aan te roepen en een waarde mee te geven, zo iedere keer de filter te kunnen beïnvloeden (zie hieronder).

```js
const filterData = (match) => {
    changedData.filter(answers => 
        answers.match(match)
    );
}

console.log(filterData('"Front"'));
```

Van Robert kreeg ik de tip om reduce() uit te proberen en dat ben ik dan ook gaan doen. Ik heb verschillende documentatie bekeken, maar om te zeggen dat ik er veel wijzer van werd, dat zeker niet. Uiteindelijk ben ik gewoon wat dingen gaan proberen en was dit uiteindelijk waar ik op uit kwam. Volgens documentatie zou dit dan het aantal mensen die Front-end Developer hadden gekozen, naar voren moeten laten komen, maar dat werkte helaas ook niet.

```js
const test = changedData.reduce((total, data) => {
    total + data.match('Front')
}, 0)
```

Tot slot een manier die wel werkt, maar alles behalve clean code is, is hieronder te zien. Hiervoor heb ik een counter gemaakt die voor iedere value die aan de eisen voldoet er 1 bij optelt. Echter moet ik dan vervolgens voor iedere variable apart nog een aantal stappen toevoegen, waardoor er alsnog veel herhaling plaatsvind.

```js
const counts = {};
changedData.forEach((x) => {
    counts[x] = (counts[x] || 0) + 1;
});

let frontEnd = lodash.pick(counts, ['Front-end developer']);
let happy = lodash.pick(counts, ['Gelukkig']);
let rich = lodash.pick(counts, ['Welvarend']);
let successful = lodash.pick(counts, ['Succesvol'])
let entrepreneur = lodash.pick(counts, ['Ondernemer'])
let noAnswer = lodash.pick(counts, ['Geen antwoord']);
let other = lodash.pick(counts, ['Vader', 'Full time kunnen reizen', 'Astronaut', 'Fietsenmaker', 'Zanger', 'Tattoo artiest', 'Klein']);

frontEnd = Object.values(frontEnd);
happy = Object.values(happy);
rich = Object.values(rich);
successful = Object.values(successful)
entrepreneur = Object.values(entrepreneur)
noAnswer = Object.values(noAnswer);
other = Object.values(other);
```