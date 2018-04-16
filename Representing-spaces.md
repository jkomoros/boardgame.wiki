An exploration, kicked off from whlle thinking through issue #550.

For games with a board component, you have spaces that player's tokens can be in.

The simplest set-up is when only a single component is ever legal at a given time. The way to model that is a single Stack on GameState.

If multiple players' components can be in a single space at the same time, then instead you have multiple stacks, one for each player state, for that type of component. (If a space allows more than 1, but has other criteria for when more are allowed; e.g. "never more than 2", then that logic has to be represented in the Move's legal method). Conceptually the first case laid out (only a single component ever in a space) can actually be modeled as each player having a Spaces stack, and then the MoveToken move simply referring to move a token into a space index that is occupied in any player's stack. But obviously modelling it that way is silly and unnecessary overhead--this is just to say that they're theoretically equivalent semantically.

Note that this set-up only works for cases where a single component per player exists that goes into the board. If the same player has multiple components that are all possibly going in those slots, then you conceptually need a separate stack for each component in general. (Note that the "ownership" of a given component is implied likely in an enum, of something like TokenColor.) If you have a single stack per component, then it's also possible to represent as a DynamicValues on the token that is the index of space it exists within, but obviously that doesn't make it easy to check to see if a given space is "occupied".

Another way to think about board spaces is as piles of stacks. In the Pass game, there's n+1 piles of tokens, where n is number of players. Each of those piles is a growable stack. Conceptually you could imagine a board to be represented as a SizedStack where each stack is actually a GrowableStack (possibly with a max).

Perhaps that implies that a Spaces is a special type of Stack with GrowableStacks inside. 

2-D regions are an orthogonal thing to think through with all of this. As long as there's a finite number of spaces, then they can be represented as a SizedStack, where there's some implied mapping function from some dimensional space down into the single dimension. That mapping function can be encapsulated, especially for 2D boards, with a RangedEnum, which happens to capture the number of dimensions. This is convenient, ecause RangedEnums work with Graphs well, and also because they can convert to and from that function. This implies the solution to issue #602 where stacks can have an Enum associated with them to get that mapping function.