## Korte samenvatting van wat ik heb geleerd bij FreeCodeCamp

* **pop():** Verwijdert een item aan het eind van de array
* **push():** Voegt een item toe aan het eind van de array
* **shift():** Verwijdert een item aan het begin van de array
* **unshift():** Voegt een item toe aan het begin van de array
* **splice():** Voegt meerdere items toe aan een array (kan ook midden in de array zijn)                                                * 
* vb: array.splice(index, howmany, item1, ....., itemX)
* **slice():** Verwijdert meerdere items uit een array (kan ook midden in de array zijn)
* vb: array.slice(start, end)

**spread operator '...' :** hiermee kan je een bijvoorbeeld een array kopieëren.
vb: 
```let thisArray = [true, true, undefined, false, null];
let thatArray = [...thisArray];
// thatArray equals [true, true, undefined, false, null]
// thisArray remains unchanged and thatArray contains the same elements as thisArray
```

Ook kan je arrays combineren met elkaar.
vb:
```let thisArray = ['sage', 'rosemary', 'parsley', 'thyme'];

let thatArray = ['basil', 'cilantro', ...thisArray, 'coriander'];
// thatArray now equals ['basil', 'cilantro', 'sage', 'rosemary', 'parsley', 'thyme', 'coriander']
```

**indexOf():** checken of er een bepaald item in de array zit
vb:
```let fruits = ['apples', 'pears', 'oranges', 'peaches', 'pears'];

fruits.indexOf('dates'); // returns -1
fruits.indexOf('oranges'); // returns 2
fruits.indexOf('pears'); // returns 1, the first index at which the element exists
```

**hasOwnProperty():** Checken of iets een bepaalde 'property' heeft.
vb:
```users.hasOwnProperty('Alan');
'Alan' in users;
// both return true
```

**object.keys():** geeft de keys van een bepaald object terug.
vb:
```let users = {
  Alan: {
    age: 27,
    online: false
  },
  Jeff: {
    age: 32,
    online: true
  },
  Sarah: {
    age: 48,
    online: false
  },
  Ryan: {
    age: 19,
    online: true
  }
};

function getArrayOfUsers(obj) {
  // Only change code below this line
  var keys = Object.keys(obj)
  return keys
  // Only change code above this line
}

console.log(getArrayOfUsers(users));
// [ 'Alan', 'Jeff', 'Sarah', 'Ryan' ]
```

