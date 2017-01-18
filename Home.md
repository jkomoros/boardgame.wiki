A server written in Go that works on heroku,using a generic SQL datastore.

The model mutation logic is written in Go, and compiled to JS with gopher-js. Client-side, items are custom elements (so creation of new one goes through a parametized constructor), and then they're moved around as logical items based on mutators. Additional logic to put the custom elements in the right containers is necessary to write.

The server is canonical. There is a queue of moves to apply, which are mutations to game state. Each move has a IsLegal that must return true, and an Apply/Undo that does (or undoes) the gamestate. (That might be hard to do given that models aren't in memory). 

Moves are proposed clientside and go into waiting state. Different custom elements might be different things based on this--how likely it is to fail, etc. 

When a move is made, the model increments the version count, and clients download the moves necessary to apply to their model state.

The canonical model state is transformed when transfered to the client based on certain rules of who can see what (maybe  you can see all of your own cards, but only the count of anothers, or not even that). 

We have to reason about game states when multiple people can make moves in a round, and we leave that round when a certain thing is true (time passes, or a move is made where now the Round says it's done). We also need to reason about time to animate--is dealing a set of three cards one action, or multiple actions? How do you get everything to wait while they animate?
