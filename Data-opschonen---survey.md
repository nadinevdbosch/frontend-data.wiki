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

Vervolgens vul ik de array 'listOfAnswers' met alle antwoorden die de studenten hebben gegeven op de vraag over de oogkleur
```
for(answer of surveyAnswers){
    listOfAnswers.push(answer[columnName]);
}
```

Vervolgens ga ik aan de hand van meerdere functies die ik geschreven heb de data opschonen. In de volgende functie worden al deze functies aangeroepen:
```
function cleanData() {

    //rgb omzetten naar hex
    oogKleurData = listOfAnswers.map(entry => rgbToHex(entry.toUpperCase())); 
    
    //Zet alle letters om naar uppercase
    oogKleurData = oogKleurData.map(entry => entry.toUpperCase()); 

    //haal alle spaties eruit
    //BRON: https://stackoverflow.com/questions/5963182/how-to-remove-spaces-from-a-string-using-javascript
    oogKleurData = oogKleurData.map(entry => entry.replace(/\s/g, ''));

    //Haal alle # weg
    oogKleurData = oogKleurData.map(entry => entry.replace('#', ''));

    //Zet alle tekt om naar hex
    oogKleurData = oogKleurData.map(entry => textToHex(entry.toUpperCase())); 

    console.log(oogKleurData)

}
```

Als eerst wil ik alle rgb's omzetten in Hex-codes
```
//converteer alle RGB naar hex
function rgbToHex (rgbValue) {
    if ( rgbValue.includes('RGB') ){
        rgbValue = rgbValue.replace('RGB', '').replace('(', '').replace(')', '').replace('.', ',').replace(' ', '');
        const [R, G, B] = rgbValue.split(',');

        if (R >= 0 && R <= 255 && G >= 0 && G <= 255 && B >= 0 && B <= 255) {
            var hexCode = parseInt(R).toString(16) + parseInt(G).toString(16) + parseInt(B).toString(16);
            console.log(hexCode)

        }

    }else{
        hexCode = rgbValue
    }

    return hexCode;

}
```

vervolgens zet ik alle letters om naar uppercase
```
    oogKleurData = oogKleurData.map(entry => entry.toUpperCase()); 
```

vervolgens haal ik alle spaties eruit
BRON: https://stackoverflow.com/questions/5963182/how-to-remove-spaces-from-a-string-using-javascript
```
    oogKleurData = oogKleurData.map(entry => entry.replace(/\s/g, ''));
```

Vervolgens haal ik overal de hekjes weg
```
//Haal alle # weg
    oogKleurData = oogKleurData.map(entry => entry.replace('#', ''));
```

Vervolgens ga ik de tekst omzetten in hex-codes, dus als iemand bijvoorbeeld blauw heeft geantwoord geef ik daar een hex-code aan mee.
```
function textToHex (text) {
    if ( text.includes('BLAUW') ){
        var hexCode = "AAD8E6";
    } 
    else if (text.includes('BRUIN'))
    {
        var hexCode = "45322E";
    }
    else if (
        text.includes('GROEN') ){
        var hexCode = "008000";
    } else{
        hexCode = text;
    }

    return hexCode

}
```

