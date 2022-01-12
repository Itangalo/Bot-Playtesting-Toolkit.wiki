Players, or other actors within the game, are called _agents_ in the Bot Playtesting Toolkit.

## Creating agents

Agents are normally created in the `buildInitialData` function by populating the `gameStateSeed.agents` array. An example from the simulation of No Thanks:

`gameStateSeed.agents = buildObjectArrayFromRows('noThanks', 'A2:C6');`

This statement reads the following data from the spreadsheet:
![A screen dump of the data A2:C6 in the spreadsheet.](https://user-images.githubusercontent.com/262940/149158745-8450c52a-efc0-461a-9dc8-5cd5cbc831f1.png)

Data put in `gameStateSeed.agents` will automatically be used to create agent objects before each iteration of the game.

Agents can also be created explicitly on the form `let agent = new Agent(agentData);`.

## Accessing agents

Agents are automatically added to gameState.agents. This is an _array_, to easier allow shifting the order of the agents (for example to change turn order).