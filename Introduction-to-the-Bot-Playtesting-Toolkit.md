The Bot Playtesting Toolkit is intended to complement human playtesting, by being able to quickly run _many_ game simulations. Once a game simulation is in place, bots can play hundreds or thousands of games, generating quantitative data that human playtesting cannot really do. In this way, bots can be used to tweak numbers or do rough evaluations of the effects of changes to the game, and human playtesting can focus on the more human (and arguably more important) aspects of game design – the experience of the game.

### When might the Bot Playtesting Toolkit be useful?

The Bot Playtesting Toolkit is in general most useful when a game has become relatively stable. Writing the code required for having bots playing your game takes some effort, and re-writing that code when the game goes through big changes is often not an efficient use of time. The toolkit could still be used in early stages of game development, for example to find probabilities or distributions for isolated parts of the game (such as certain combination of cards showing up, or complex probabilities for dice results).

Some examples of what the toolkit is good at:

* Finding probabilities and distribution of events that are difficult to do by hand.
* Check that things don't break when you make changes to the game.
* ...