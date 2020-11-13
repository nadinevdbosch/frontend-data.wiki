Om even te oefenen met het opschonen van data ben ik begonnen bij de data van de Survey van datavis.

Ik had de data in een data-array staan die was opgeslagen in de variabele data (deze staat in een los js bestand om het zo schoon te houden)
Ik zorg dat de data hier beschikbaar is door de data in een nieuwe variabele 'surveyAnswers' te zetten. Ook maak ik nog een aantal globale variabelen aan die ik later nodig ga hebben.

```
let surveyAnswers = data;
console.log(surveyAnswers);

let columnName = 'oogKleur';
let listOfAnswers = [];
let oogKleurData;
```