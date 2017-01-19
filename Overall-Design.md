# Overall Architecture

boardgame is a framework that makes it easy to write boardgames on the web that can be played in realtime, or fall back on notifcations if the other user isn't there.

The server, written in Go, is canonical. It maintains the *game state*, which is modified by *moves* that are proposed by users or other events. The client receives updates when a move has been made and updates the UI.

# Games and States

A game consists of a particular game among 1 or more real players, and possibly some AI players. A *game state* represents the entirety of the semantically relevant state of the game. (Different games will be modeled differently, but anything that _could_ be relevant information for other players will need to be captured in the state). A game state can be serialized as a JSON data object, which fully represents the state.

The game state is comprised entirely of 1 or more *UserStates*. Each UserState represents the semantically complete information representing that user's state. The first user (#0) is a special user called GameMaster, whose state represents key information that does not make sense to encode in any single user's game state. For example, the state of the card draw and discard decks make sense to encode here. Which player ID is the current player is also often encoded here.

The other UserStates are all the same type of object, with the same properties and fields as one another. They are in slots 1 and above.

#Hidden information

The server can see the full canonical state representing the current game--it must. However, there is often information that a given user may see that others may not. For example, if a user has cards in their hand, that player can see precisely which cards they have, and in which order they are arranged, but other players can only see how many cards that player holds in their hand.

boardgame makes sure that not only is that hidden information never rendered in a visible way to the user, but also the state objects that are loaded clientside and modified never leak that information.

Different UserState properties can be configured with different policies:

* Public - every user may see this information. For stacks, the precise identity and order of each card is visible to all users.
* (Stack) Order: The number of items and the ordering of those items is visible, but now what they are. Instead of revealing the actual card, a stable identifier is revealed, so we can keep track of, for example, when the user reorders the (hidden) cards in his hand.
* (Stack) Count: For a list item, reveal only the number of items in the Stack, not the order of them. This is useful, for example, for a shuffled draw stack, where even the order of the items after they are shuffled should not be visible.
* Private : no information is revealed. (TODO: can I think of a case we'd actually need this?)

boardgame takes care that whenever it generates a JSON representation of the gamestate, it first generates it and then obscures properties based on their policy before transmitting them to a specific client.

#Moves

_TODO: talk about how moves must maintain the visibility policies_

# Components

# Client-side architecture

_TODO: talk about animations with pregnant pauses_ 
_TODO: use React?_

#Go implementation patterns