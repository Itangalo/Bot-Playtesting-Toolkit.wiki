The Bot Playtesting Toolkit provides a number of functions that may come handy when creating a model for a game. They are described in code as well as here.

## Utility functions for handling arrays

### sortByProperty()

`sortByProperty(objArray, property, ascending = true)`

Example usage: `sortByProperty(gameState.agents, 'hitPoints')`

This function sorts an array of objects by a given property. The array is changed in place and the array is also returned. The default is to sort _ascending_, and only numerical sorting is applied.

### sortBySubProperty()

`sortBySubProperty(objArray, property, subProperty, ascending = true)`

Example usage: `sortByProperty(gameState.agents, 'cards', 'length', false)`

This function sorts an array of objects based on a given sub property. The array is changed in place and the array is also returned. The default is to sort _ascending_, and only numerical sorting is applied.

### shuffle()

`shuffle(array)`

This function randomizes the order of elements in an array. The array is changed in place and the array is also returned.

### pickFromArray()

`pickFromArray(objectArray, property, value)`

Example usage: `pickFromArray(gameState.decks.myDeck.discardPile, 'title', 'Library of Leng')`

Returns the first object matching property:value in an array of objects, or `false` if no match is found. Note that the array is not modified – the object is _not_ removed.

### pickAllFromArray()

`pickAllFromArray(objectArray, property, value)`

Example usage: pickAllFromArray(gameState.availableQuests, 'startingPlace', 'Village')

Returns an array of all objects matching property:value in an array of objects, defaulting to an empty array if none are found. Note that the array is not modified – the objects are _not_ removed.

### getFrequency()

`getFrequency(array, value)`

Returns how many times 'value' occurs in 'array'. The array should be an array of plain values, no objects.

### getFrequencies()

`getFrequencies(array)`

Returns an object with the frequencies of values in an array. `getFrequencies([4, 5, 4, 'banana'])` returns `{4: 2, 5: 1, banana: 1}`.

### buildArrayWithProperty()

`buildArrayWithProperty(objectArray, property)`

Example usage: buildArrayWithProperty(gameState.agents, 'gold')

Takes an array of objects and returns an array with all values for the selected property.

## Utility functions for statistics

...

## Other utility functions

...