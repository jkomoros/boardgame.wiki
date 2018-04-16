An exploration, kicked off from whlle thinking through issue #550.

For games with a board component, you have spaces that player's tokens can be in.

The simplest set-up is when only a single component is ever legal at a given time. The way to model that is a single Stack on GameState.

If multiple players' components can be in a single space at the same time, then instead you have multiple stacks, one for each player state, for that type of component. (If a space allows more than 1, but has other criteria for when more are allowed; e.g. "never more than 2", then that logic has to be represented in the Move's legal method). Conceptually the first case laid out (only a single component ever in a space) can actually be modeled as each player having a Spaces stack, and then the MoveToken move simply referring to move a token into a space index that is occupied in any player's stack. But obviously modelling it that way is silly and unnecessary overhead--this is just to say that they're theoretically equivalent semantically.

*TODO* What about games where multiple of a single player's components can all be in the same space?



*TODO* think through 2-d regions