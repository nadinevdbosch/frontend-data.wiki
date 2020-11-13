Ik heb een tutorial gevolgd van Curran, waarin hij laat zien hoe je een barchart maakt met behulp van D3.

Ik heb gewerkt in Vizhub, wat ik erg fijn vond. 
link naar code: https://vizhub.com/nadinevdbosch/c488e18c51404be8bc0d5fbce6727dba?edit=files&file=index.js

Bij het voorbeeld van Curran werd er gebruik gemaakt van een csv bestand, met daarin alle landen en het aantal inwoners.
Eerst wordt het csv bestand ingeladen. Deze returnt een promise, wanneer de data is geladen wordt de functie na .then uitgevoerd (callback)


```
csv('data.csv').then(data => {
  data.forEach(d => {
    // + operator zorgt ervoor dat de string wordt geconverteerd naar een number
    d.population = +d.population * 1000;
  });
  render(data);
  console.log(data);
});
```

Hier wordt de groep geselecteerd die ik heb aangemaakt. vervolgens worden alle 'rectangles' geselecteerd. Op het begin zijn deze er nog niet. Maar met .enter() wordt voor elk datapunt een rectangle aangemaakt.
```
g.selectAll('rect').data(data) // Hier zijn nog 0 rectangles
  	.enter().append('rect') // Hier maakt hij voor elk datapunt een rectangle aan
};
```
Dit is de uiteindelijke barchart geworden:
![barchart](https://github.com/nadinevdbosch/frontend-data/blob/main/images/barchart-curran.png)