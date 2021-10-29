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