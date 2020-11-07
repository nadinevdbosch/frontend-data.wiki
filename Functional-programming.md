Functioneel programmeren is een programmeerparadigma , wat betekent dat het een manier is om na te denken over softwareconstructie op basis van enkele fundamentele, bepalende principes.
Bij functional programming ligt de belangrijkste focus op “Wat moet je op lossen?” en niet op “Hoe los je het op?”.
Functionele code is doorgaans beknopter, makkelijker te debuggen en beter te lezen.

## Pure functions
dezelfde invoer, retourneert altijd dezelfde uitvoer

## Function composition
Function composition is het proces waarbij twee of meer functies worden gecombineerd om een nieuwe functie te produceren of een berekening uit te voeren. De compositie f . g(de punt betekent "samengesteld met") is bijvoorbeeld gelijk aan f(g(x))JavaScript.

## Immutability
Een onveranderlijk object is een object dat niet kan worden gewijzigd nadat het is gemaakt.
Het is belangrijk dat je in Javascript onverandelijkheid niet verwart met 'const'. Const creëert een variabele die niet opnieuw kan worden toegewezen na het maken, maar const creëert geen onveranderlijke objecten.
Onveranderlijke objecten kunnen helemaal niet worden gewijzigd. Je kunt een waarde echt onveranderlijk maken door het object te bevriezen. JavaScript heeft een methode die een object 1 niveau diep bevriest:

```
const a = Object.freeze({
	  foo: 'Hello',
	  bar: 'world',
	  baz: '!'
	});
	

	a.foo = 'Goodbye';
	// Error: Cannot assign to read only property 'foo' of object Object
```

